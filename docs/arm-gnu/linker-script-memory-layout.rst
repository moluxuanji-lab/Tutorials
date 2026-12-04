链接脚本：把代码和数据放到正确地址
================================================================

.. meta::
   :summary: 用 MEMORY、SECTIONS 和 AT> 区分 Flash 镜像与 RAM 运行位置。
   :group: 链接与镜像

前四章只生成了可重定位对象。从本章起，用同一个空目录构建一个最小 ARM ELF。这里的 Flash/RAM 是教学模型，容量和地址不是任何开发板的配置承诺，示例不得直接烧录。

本章将学习：

* 用 MEMORY 和 SECTIONS 描述一个教学用内存布局。
* 区分运行地址 VMA、装载地址 LMA 和静态栈余量。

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

验收与练习
----------------------------------------------------------------

写完下一章的两个源文件并完成其第一次链接后，在同一目录执行：

.. code-block:: bash

   arm-none-eabi-objdump -h build/demo.elf

确认 ``.data`` 的 VMA 是 ``0x20000000``，LMA 在 Flash；观察 ``.bss`` 没有 ``CONTENTS`` 标志。不用 ``.bss`` 的 LMA 栏推导镜像字节。练习：解释为什么仅扩大 ELF 文件占用，不一定增加烧录负担。

官方参考
----------------------------------------------------------------

* `GNU ld：MEMORY <https://sourceware.org/binutils/docs/ld/MEMORY.html>`_
* `GNU ld：Output Section LMA <https://sourceware.org/binutils/docs/ld/Output-Section-LMA.html>`_
* `GNU ld：KEEP <https://sourceware.org/binutils/docs/ld/Input-Section-Keep.html>`_

