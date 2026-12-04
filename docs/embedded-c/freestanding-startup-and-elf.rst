独立执行环境、启动与 ELF
========================================================================

.. meta::
   :summary: 从一个不运行的 ELF 核对入口、初始化数据和零初始化数据，理解常见 MCU 启动路径。
   :group: 目标端

电脑上的 ``main`` 启动前，宿主环境已经做了准备。在裸机上也不能假定复位时 RAM 已经有 C 对象所需的初值。独立（freestanding）实现由自身规定程序入口的名称和类型；C11 仍要求具有静态存储期的对象在程序启动前完成初始化。它没有规定芯片复位入口、段名或拷贝步骤。

把语言要求和芯片启动区分开
----------------------------------------------------------------

许多带 Flash 与 RAM 的 MCU 把程序代码、常量和初始化值的镜像留在 Flash。复位后，平台启动代码准备栈，在进入应用前按链接器描述准备运行区，例如把 ``.data`` 的初值复制到 RAM、把 ``.bss`` 清零。零初始化的对象不一定由某段承载；段的用法和启动顺序以目标平台和链接脚本为准。普通 MCU 工程通常已有厂商或 RTOS 的启动文件，不应拿下例去替换。

区分两个地址：VMA 是运行时地址，LMA 是加载时或初值镜像所在的地址。同一个 ``.data`` 段可以有两个不同地址。映射文件和 ELF 提供证据；它们不会替你完成真实设备的初始化。

实验：只检查 ELF，不执行
----------------------------------------------------------------

使用 GNU GCC 和 binutils 在 x86-64 Linux 上生成示意 ELF。脚本里的 ROM/RAM 地址是虚构的练习参数，不对应设备地址。这个 ELF 没有启动代码、向量表或操作系统启动约定，**不要运行，也不要烧录**。

保存为 ``image.c``：

.. code-block:: c

   #include <stdint.h>

   const char board_name[] = "demo";
   uint32_t reference_mv = 3300u;    /* initialized data */
   volatile uint32_t sample_count;  /* zero-initialized by the C environment */

   void image_entry(void)
   {
       sample_count = reference_mv;
       for (;;) { }
   }

保存为 ``image.ld``：

.. code-block:: text

   ENTRY(image_entry)
   MEMORY
   {
       ROM (rx) : ORIGIN = 0x10000, LENGTH = 4K
       RAM (rw) : ORIGIN = 0x20000, LENGTH = 4K
   }
   SECTIONS
   {
       .text   : { *(.text .text.*) }     > ROM
       .rodata : { *(.rodata .rodata.*) } > ROM
       .data   : { *(.data .data.*) }     > RAM AT > ROM
       .bss (NOLOAD) : { *(.bss .bss.*) *(COMMON) } > RAM
   }

复现与验收
----------------------------------------------------------------

在两个文件所在的目录执行以下命令。这里的 GCC ``-ffreestanding`` 只选择独立环境的语言假设，不生成通用的芯片启动代码，也不代表所有 GCC 生成物都不会引用运行时或库函数。

.. code-block:: bash

   (
      set -eu
      export LC_ALL=C
      gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -ffreestanding \
          -fno-pie -fno-stack-protector -fno-asynchronous-unwind-tables \
          -c image.c -o image.o
      ld --build-id=none -T image.ld -Map=image.map -o image.elf image.o
      readelf -hW image.elf | grep -Eq 'Entry point address:[[:space:]]+0x10000$'
      printf 'ELF entry in demo ROM\n'
      objdump -h image.elf | awk '
          $2 == ".data" {
              found = 1
              split_ok = ($4 != $5)
          }
          END { exit !(found && split_ok) }'
      printf '.data has distinct VMA and LMA\n'
      readelf -SW image.elf | grep -Eq '\.bss[[:space:]]+NOBITS'
      printf '.bss has no bytes in the ELF file\n'
   )

下列输出已在 x86-64 Linux、GCC 14.2.0 上逐字核对：

.. code-block:: text

   ELF entry in demo ROM
   .data has distinct VMA and LMA
   .bss has no bytes in the ELF file

要看证据细节，可执行 ``objdump -h image.elf`` 并比较 VMA/LMA 两列，或查看 ``image.map`` 中实际选中的输入段。

适用范围
----------------------------------------------------------------

- 这里验证的是宿主工具生成的 ELF 和符号布局；真实启动、链接需求、栈、时钟、向量表都需针对目标另验。

对照加载地址与运行地址
----------------------------------------------------------------

仅在实验脚本中去掉 ``.data`` 的 ``AT > ROM`` 后重新链接，确认 VMA/LMA 检查失败；恢复后应通过。ELF 入口与芯片的硬件复位向量不是一个概念，检查这三项也不等于验证启动成功。

在 ``image.c`` 和 ``image.ld`` 所在目录运行下面的脚本。它从原脚本生成副本，只删副本中 ``.data`` 的 ``AT > ROM``。两个构建分别检查 VMA/LMA 是否不同；不执行产出的 ELF，也不烧录。

.. code-block:: bash

   (
       set -eu
       export LC_ALL=C
       gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -ffreestanding \
           -fno-pie -fno-stack-protector -fno-asynchronous-unwind-tables \
           -c image.c -o image_compare.o
       sed '/^[[:space:]]*\.data[[:space:]]/s/ AT > ROM//' image.ld > image_without_at.ld
       ld --build-id=none -T image.ld -o image_split.elf image_compare.o
       ld --build-id=none -T image_without_at.ld -o image_flat.elf image_compare.o

       check_layout() {
           objdump -h "$1" | awk -v expected="$2" -v file="$1" '
               $2 == ".data" {
                   found = 1
                   actual = ($4 == $5 ? "equal" : "different")
                   print file ": VMA/LMA " actual
               }
               END { exit !(found && actual == expected) }'
       }
       check_layout image_split.elf different
       check_layout image_flat.elf equal
   )

验收输出：

.. code-block:: text

   image_split.elf: VMA/LMA different
   image_flat.elf: VMA/LMA equal
