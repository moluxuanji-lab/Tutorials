从 C 源码生成 Cortex-M 目标文件
===============================

.. meta::
   :summary: 首个 ARM ELF 目标文件：用工具链和文件属性分别验证目标设置。
   :group: 入门

本章从一个不依赖外设、不链接标准库的函数开始。你的电脑是宿主机（host），
Cortex-M 是生成代码的目标（target）。先确认终端里的编译器和目标三元组，
再查看产物。这个实验不需要开发板，也不会生成可以直接烧写的固件。

本章将学习：

* 用 arm-none-eabi-gcc 从 C 生成 Cortex-M 目标文件。
* 用 ELF 头、架构属性、符号和反汇编区分「识别目标」与「能运行固件」。

确认工具链
----------

从 Arm 官方安装指南选择匹配操作系统及宿主处理器的 Arm GNU Toolchain，
此处选择面向嵌入式 32 位 Arm 的 ``arm-none-eabi`` 工具链，而非面向 Arm Linux
应用的工具链。Linux 也可使用发行版提供的 ``gcc-arm-none-eabi`` 及
``binutils-arm-none-eabi``。新开终端，先执行：

.. code-block:: bash

   arm-none-eabi-gcc --version
   arm-none-eabi-gcc -dumpmachine
   arm-none-eabi-readelf --version

``-dumpmachine`` 应返回 ``arm-none-eabi``。如果报告了宿主三元组，先检查
实际找到的编译器，不要继续用该命令当作交叉编译证据。

生成并检查对象
--------------

保存为 ``quantize.c``：

.. code-block:: c

   unsigned quantize(unsigned counts)
   {
       return counts >> 2u;
   }

在源码目录执行：

.. code-block:: bash

   arm-none-eabi-gcc -std=c11 -Wall -Wextra -Wpedantic -Werror \
     -ffreestanding -mcpu=cortex-m4 -mthumb -c quantize.c -o quantize.o
   arm-none-eabi-readelf -h quantize.o
   arm-none-eabi-readelf -A quantize.o
   arm-none-eabi-nm quantize.o
   arm-none-eabi-objdump -dr quantize.o

PowerShell 里不要复制 Bash 的行末反斜杠。把编译命令写在同一行，其余检查命令
可逐行执行（Windows 路径未实测）：

.. code-block:: powershell

   arm-none-eabi-gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -ffreestanding -mcpu=cortex-m4 -mthumb -c quantize.c -o quantize.o

``-mcpu=cortex-m4`` 选择编译器的 CPU 目标；``-mthumb`` 选择生成 Thumb 状态
下运行的代码；``-c`` 把流程停在对象文件，不进行链接。``-ffreestanding``
告诉 GCC 按独立 C 环境处理，并不自动改变架构、把代码变成裸机固件，或决定
是否有操作系统。这一步只验证构建阶段，不验证运行阶段。

如何读结果
----------

* ``readelf -h``：本次看到 ``Type: REL`` 和 ``Machine: ARM``，说明这是 ARM
  可重定位对象，还不是已链接的可执行文件。
* ``readelf -A``：本例看到 ``Tag_CPU_arch: v7E-M`` 和 ``Tag_THUMB_ISA_use: Thumb-2``。
  这些属性与选定的编译目标一致，但 ARMv7E-M 不唯一对应 Cortex-M4，也不能从
  Thumb-2 属性推断每一条实际指令是否用了 32 位编码。Cortex-M4 是本次命令中
  主动选择的目标，不能仅靠上述 ELF 字段反推唯一的 CPU。
* ``nm``：本例看到代码符号 ``T quantize``，没有未定义符号。``objdump -dr``
  查看反汇编及可显示的重定位；没有重定位条目也可能是正常结果。

练习与验收
----------

保留原对象，另生成一份优化版本：

.. code-block:: bash

   arm-none-eabi-gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -O2 \
     -ffreestanding -mcpu=cortex-m4 -mthumb -c quantize.c -o quantize-o2.o
   arm-none-eabi-objdump -dr quantize-o2.o

本次优化对象的函数中看到 ``lsrs`` 和 ``bx lr``，这不是验收必须出现的指令。
编译器版本和选项可改变具体输出。验收时记录工具链版本、两份对象的架构与文件
类型，并解释「选对目标并生成对象」与「代码可在板上运行」之间还差什么。

验证范围：Debian x86-64 / GNU Arm GCC 14.2.1 / Binutils 2.44，已实际生成并
检查默认及 ``-O2`` 目标对象。未验证 Windows、链接、执行或实板烧录。

参考资料
--------

* `Arm GNU Toolchain 安装指南 <https://learn.arm.com/install-guides/gcc/arm-gnu/>`_
* `GCC ARM 选项 <https://gcc.gnu.org/onlinedocs/gcc/ARM-Options.html>`_
* `GCC C 方言与独立环境选项 <https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html>`_
* `GCC 编译阶段与输出 <https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html>`_
* `GNU readelf <https://sourceware.org/binutils/docs/binutils/readelf.html>`_、`GNU nm <https://sourceware.org/binutils/docs/binutils/nm.html>`_、`GNU objdump <https://sourceware.org/binutils/docs/binutils/objdump.html>`_
