综合验收：从空目录交付一份可追溯镜像
================================================================

.. meta::
   :summary: 重放最小工程，用正反用例记录构建、布局与产物证据。
   :group: 验证与交付

把第 5 章的 layout.ld、第 6 章的 startup.S 和 app.c、第 8 章的 Makefile 复制到一份新空目录，文件名保持一致。下面只验收 Linux 命令行产生的结果，不宣称启动通过或可投产。

本章将学习：

* 在空目录重建实验工程，检查布局、大小、复位向量和产物哈希。
* 有意缩小 RAM 触发链接失败，再修复并重跑同一套检查。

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

在新的练习目录把 ``layout.ld`` 的 RAM 区长度从 ``8K`` 改为 ``512`` 字节。运行 ``make all``，预期链接以 ``less than 512 bytes left for stack`` 失败；把 RAM 恢复到 ``8K`` 后再构建，应恢复通过。不要把失败构建留下的旧 BIN 当本次成果。

最后给出准确结论
----------------------------------------------------------------

通过是指工具链生成并复核了示例 ELF/map/BIN。真实移植还需芯片/板卡的内存表、完整向量和时钟初始化，再验证启动、外设、容错及实板行为。没有这些证据就不要把交叉构建通过写成板级验证通过。

官方参考
----------------------------------------------------------------

* `GNU ld：ASSERT 等脚本命令 <https://sourceware.org/binutils/docs/ld/Miscellaneous-Commands.html>`_
* `Arm CMSIS-Core：设备启动 <https://arm-software.github.io/CMSIS_6/latest/Core/startup_c_pg.html>`_

