链接脚本与内存布局
================================================================

.. meta::
   :summary: 用 MEMORY、SECTIONS 和 AT> 区分 Flash 镜像与 RAM 运行位置。
   :group: 链接与镜像

前四章只生成了可重定位对象。从本章起，用同一个空目录构建一个最小 ARM ELF。这里的 Flash/RAM 是教学模型，容量和地址不是任何开发板的配置承诺，示例不得直接烧录。

先画出两份地址
----------------------------------------------------------------

VMA 是运行时地址，LMA 是装载地址。在本实验中，``.text`` 两者都在 Flash；``.data`` 的初始值存于 Flash，但变量运行时在 RAM；``.bss`` 有 RAM 空间，镜像不存放用来清零的字节。不是所有 ELF 的 VMA 和 LMA 都不同。

建立布局
----------------------------------------------------------------

文件 ``layout.ld``：

.. code-block:: text

   ENTRY(Reset_Handler)
   MEMORY
   {
     FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 32K
     RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 8K
   }
   SECTIONS
   {
     __stack_top = ORIGIN(RAM) + LENGTH(RAM);
     .vectors ORIGIN(FLASH) : { KEEP(*(.vectors)) } > FLASH
     .text : { *(.text*) *(.rodata*) } > FLASH
     .data : ALIGN(4)
     {
       . = ALIGN(4);
       __data_start = .;
       *(.data*)
       . = ALIGN(4);
       __data_end = .;
     } > RAM AT> FLASH
     __data_load = LOADADDR(.data);
     .bss (NOLOAD) : ALIGN(4)
     {
       . = ALIGN(4);
       __bss_start = .;
       *(.bss*) *(COMMON)
       . = ALIGN(4);
       __bss_end = .;
     } > RAM
     ASSERT(((__data_load | __data_start | __data_end) & 3) == 0,
            "data copy addresses must be word-aligned")
     ASSERT(((__bss_start | __bss_end) & 3) == 0, "bss zero range must be word-aligned")
     ASSERT(__data_load >= ORIGIN(FLASH) &&
            __data_load + SIZEOF(.data) <= ORIGIN(FLASH) + LENGTH(FLASH),
            "data load range is outside FLASH")
     ASSERT(__data_start >= ORIGIN(RAM) && __data_end <= ORIGIN(RAM) + LENGTH(RAM) &&
            __bss_start >= __data_end && __bss_end <= ORIGIN(RAM) + LENGTH(RAM),
            "data or bss range is outside RAM or overlaps")
     ASSERT((__stack_top & 7) == 0, "initial stack pointer must be 8-byte aligned")
     ASSERT(__bss_end + 512 <= __stack_top, "less than 512 bytes left for stack")
   }

 ``MEMORY`` 给区域地址和容量，``SECTIONS`` 把输入段归到输出段；``AT> FLASH`` 单独选择装载区域。用 ``LOADADDR`` 取得初值所在地址。``KEEP`` 与 ``--gc-sections`` 配合保留向量表。显式输出节对齐配合 ``ASSERT``，检查装载区与运行区的边界、字复制/清零对齐以及静态栈余量；并不监测运行时栈。

运行节与调试节
----------------------------------------------------------------

用下一章的两个源文件生成 ``build/demo.elf`` 后，在同一目录执行：

.. code-block:: bash

   arm-none-eabi-objdump -h -j .data -j .bss build/demo.elf
   arm-none-eabi-readelf -SW build/demo.elf |
       grep -E '[[:space:]](\.data|\.bss|\.debug_info)[[:space:]]'

``.data`` 的 VMA 应是 ``0x20000000``、LMA 在教学 Flash 区，且有 ``CONTENTS``。
``.bss`` 的类型为 ``NOBITS``，没有 ``CONTENTS``；不要用它的 LMA 栏推导镜像
字节。``.debug_info`` 占 ELF 文件空间，但没有分配标志 ``A``，本例导出的烧录镜像
不收这节。这就是 ELF 文件变大而镜像不一定变大的一个例子。
