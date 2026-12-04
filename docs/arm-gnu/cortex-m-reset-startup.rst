Cortex-M 从复位到 C：向量、数据复制与清零
================================================================

.. meta::
   :summary: 用十几条核心指令和两个静态变量观察教学启动流程，验证 ELF 中的证据。
   :group: 链接与镜像

链接器能安排地址，但不会替处理器复制变量初值。教学版复位例程把 Flash 中的初值复制到 RAM、清零 BSS，再进入 C。完整设备启动还需要适配真实向量表、时钟、目标芯片及所用语言运行库。

本章将学习：

* 从向量表中的两个字读出初始栈指针和复位入口。
* 在反汇编中核对复制初值、清零和调用 C 函数的顺序。

最小的两个源文件
----------------------------------------------------------------

接着在第 5 章的同一个空目录中添加：

文件 ``startup.S``：

.. code-block:: asm

   .syntax unified
   .cpu cortex-m4
   .thumb

   .section .vectors,"a",%progbits
   .word __stack_top
   .word Reset_Handler

   .section .text.Reset_Handler,"ax",%progbits
   .global Reset_Handler
   .type Reset_Handler,%function
   .thumb_func
   Reset_Handler:
       ldr r0, =__data_load
       ldr r1, =__data_start
       ldr r2, =__data_end
   1:  cmp r1, r2
       bhs 2f
       ldr r3, [r0], #4
       str r3, [r1], #4
       b 1b
   2:  ldr r1, =__bss_start
       ldr r2, =__bss_end
       movs r3, #0
   3:  cmp r1, r2
       bhs 4f
       str r3, [r1], #4
       b 3b
   4:  bl demo_main
   5:  b 5b
   .size Reset_Handler, .-Reset_Handler

文件 ``app.c``：

.. code-block:: c

   #include <stdint.h>

   volatile uint32_t seed = UINT32_C(17);
   volatile uint32_t result;

   void demo_main(void)
   {
       result = seed + UINT32_C(25);
   }



实际生成第一个 ELF
----------------------------------------------------------------

.. code-block:: bash

   mkdir -p build
   arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb -g -c startup.S -o build/startup.o
   arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb -g -Og -Wall -Wextra -Werror -ffreestanding -fno-unwind-tables -fno-asynchronous-unwind-tables -ffunction-sections -fdata-sections -c app.c -o build/app.o
   arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb -nostdlib -T layout.ld -Wl,--gc-sections,--build-id=none,-Map=build/demo.map,--print-memory-usage build/startup.o build/app.o -o build/demo.elf
   arm-none-eabi-objdump -s -j .vectors build/demo.elf
   arm-none-eabi-objdump -d build/demo.elf

这套版本输出 ``00200020 09000008``：按小端各解成一个 32 位字，是初始 MSP ``0x20002000`` 和 reset 向量 ``0x08000009``。后者低位为 1 表示 Thumb 状态，指令地址为 ``0x08000008``。GNU ld 的 ``ENTRY`` 设置 ELF 入口；这不是把裸机复位向量写入镜像的方式。

别把静态证据当实板结果
----------------------------------------------------------------

这份启动例程约定复制源地址、复制目的区间的首尾，以及清零区间的首尾均按四字节对齐。脚本用显式输出节对齐和链接断言同时约束这些地址；这样不依赖于全局对象碰巧是四字节类型。本实验只布置了 MSP 和 Reset 两格，未实现异常或中断处理，也未调用 CMSIS 模板常用的 SystemInit/库启动入口。反汇编可看到两段循环和 ``bl demo_main``；不证明板上结果变成 42。没有上板，也没跑仿真。

官方参考
----------------------------------------------------------------

* `Arm CMSIS-Core：启动文件 <https://arm-software.github.io/CMSIS_6/latest/Core/startup_c_pg.html>`_
* `GNU ld：ELF Entry Point <https://sourceware.org/binutils/docs/ld/Entry-Point.html>`_

