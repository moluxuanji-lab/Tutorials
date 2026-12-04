综合练习：构建与检查固件镜像
================================================================

.. meta::
   :summary: 重放最小工程，用正反用例记录构建、布局与产物证据。
   :group: 验证与交付

把第 5 章的 layout.ld、第 6 章的 startup.S 和 app.c、第 8 章的 Makefile 复制到一份新空目录，文件名保持一致。下面只验收 Linux 命令行产生的结果，不宣称启动通过或可投产。

把检查写下来
----------------------------------------------------------------

文件 ``check.py``：

.. code-block:: python

   from pathlib import Path
   import struct
   import subprocess

   def tool(name, *args):
       return subprocess.check_output(['arm-none-eabi-' + name, *args], text=True)

   def require(condition, reason):
       if not condition:
           raise SystemExit(reason)

   elf = 'build/demo.elf'
   sections = {}
   for line in tool('objdump', '-h', elf).splitlines():
       fields = line.split()
       if len(fields) >= 7 and fields[0].isdigit():
           sections[fields[1]] = tuple(int(v, 16) for v in fields[2:5])
   symbols = {}
   for line in tool('nm', '--defined-only', elf).splitlines():
       value, _, name = line.split()
       symbols[name] = int(value, 16)
   image = Path('build/demo.bin').read_bytes()
   size, flash, _ = sections['.vectors']
   require(size == 8 and flash == 0x08000000, 'unexpected vector table')
   require(8 <= len(image) <= 1024, 'image outside 1 KiB demo budget')
   sp, handler = struct.unpack_from('<II', image)
   require(sp == symbols['__stack_top'] == 0x20002000, 'bad initial MSP')
   require(handler & 1 and handler & ~1 == symbols['Reset_Handler'] & ~1,
           'bad Thumb reset vector')
   size, vma, lma = sections['.data']
   offset = lma - flash
   require(size >= 4 and vma == 0x20000000 and
           8 <= offset <= len(image) - size, 'bad data layout')
   seed_offset = offset + symbols['seed'] - vma
   require(offset <= seed_offset <= offset + size - 4, 'bad seed offset')
   require(struct.unpack_from('<I', image, seed_offset)[0] == 17, 'wrong seed image')
   require(sections['.bss'][0] >= 4, 'missing BSS')
   require(not tool('nm', '-u', elf).strip(), 'unresolved symbols')
   print(f'PASS: {len(image)} byte image, vector/MSP, data load and symbol checks')

示例校验器面向本课程的专用脚本布局、GNU 工具输出和小端镜像，不能当作任意 ELF 的通用验收器。它拒绝超过 1 KiB 的镜像，这是练习预算，不是芯片的物理上限。

运行并保留证据
----------------------------------------------------------------

.. code-block:: bash

   arm-none-eabi-gcc --version | head -n 1
   arm-none-eabi-objdump --version | head -n 1
   make --version | head -n 1
   make -j4 all
   python3 check.py
   sha256sum build/demo.elf build/demo.map build/demo.bin

本例输出 ``PASS: 96 byte image, vector/MSP, data load and symbol checks``。发布记录至少保留工具版本、输入版本、布局摘要和产物哈希。

制造一次编译成功但链接失败
----------------------------------------------------------------

在新副本中将教学 RAM 缩到 512 字节，仍保留 512 字节的栈余量要求：

.. code-block:: bash

   (
     set -eu
     work=$(mktemp -d ./link-failure.XXXXXX)
     cp startup.S app.c Makefile "$work/"
     sed 's/LENGTH = 8K/LENGTH = 512/' layout.ld > "$work/layout.ld"
     if make -C "$work" -j4 all >"$work/link.log" 2>&1; then
         echo '错误：RAM 不足时链接竟成功了' >&2
         exit 1
     fi
     test -s "$work/build/startup.o"
     test -s "$work/build/app.o"
     grep -F 'less than 512 bytes left for stack' "$work/link.log"
     test ! -e "$work/build/demo.bin"

     cp layout.ld "$work/layout.ld"
     make -C "$work" -j4 all
     (cd "$work" && python3 ../check.py)
   )

两个对象都已经生成，但链接断言失败且没有 BIN。复原脚本后，最后一行应重新报告
``PASS``。独立目录避免将以前留下的 BIN 误作失败构建的结果。

最后给出准确结论
----------------------------------------------------------------

通过是指工具链生成并复核了示例 ELF/map/BIN。真实移植还需芯片/板卡的内存表、完整向量和时钟初始化，再验证启动、外设、容错及实板行为。没有这些证据就不要把交叉构建通过写成板级验证通过。
