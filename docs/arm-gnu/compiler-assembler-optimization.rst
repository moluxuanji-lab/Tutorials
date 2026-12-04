编译、汇编与优化
====================================================================

.. meta::
   :group: 构建基础
   :summary: 用同一段 C 分别生成预处理文件、汇编和两个 Cortex-M4 目标文件，按函数大小和反汇编比较 -O0 与 -O2。

GCC 可以分别输出预处理结果、汇编和目标文件。本例保持源码不变，只调整优化级别，对照函数的大小和指令。目标文件的字节数不代表实板执行速度。

从同一份源码留下三种产物
----------------------------------------

在新的空目录写入 ``layout.c``。取低三位后结果在 0～7 之间，最终宽度在 1～36 之间，例子不依赖有符号溢出或板上外设。

.. code-block:: c

   /* layout.c */
   unsigned column_width(unsigned id)
   {
       unsigned slot = id & 7u;
       unsigned width = slot * 5u;
       return width + 1u;
   }

用 Bash 执行下面一段。每种优化都重新预处理：真实工程的条件编译有时会读取由编译选项决定的预定义宏，不能一概共用同一份 ``.i``。

.. code-block:: bash

   mkdir -p build
   cc_m4() {
       arm-none-eabi-gcc -std=c11 -mcpu=cortex-m4 -mthumb -ffreestanding \
           -Wall -Wextra -Wpedantic -Werror "$@"
   }
   for opt in 0 2; do
       cc_m4 -O"$opt" -E layout.c -o build/layout-O"$opt".i
       cc_m4 -O"$opt" -S build/layout-O"$opt".i -o build/layout-O"$opt".s
       arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb \
           -c build/layout-O"$opt".s -o build/layout-O"$opt".o
   done

- ``-E`` 停在预处理，得到的 ``.i`` 仍可读作展开后的 C。
- ``-S`` 停在生成汇编，得到的 ``.s`` 还不是机器码。这里的小写 ``.s`` 作为汇编输入，不再经过 C 预处理。
- 对 ``.s`` 用 ``-c``，让 GCC 驱动调用汇编器并停在 ``.o``。给汇编步骤保留同样的目标 CPU 和 Thumb 选项。本章没有链接。

从符号大小读到具体指令
----------------------------------------

.. code-block:: bash

   for opt in 0 2; do
       echo "=== -O$opt ==="
       arm-none-eabi-nm -S --radix=d --defined-only build/layout-O"$opt".o
       arm-none-eabi-objdump -d --disassemble=column_width build/layout-O"$opt".o
   done

``nm -S --radix=d`` 的前两列是符号值和大小，这里按十进制显示；选中行尾为 ``column_width`` 的行，第二列才是函数占用的字节数。``objdump`` 展示汇编器已经编码的目标指令。对照两个版本，先看是否把临时量来回存入栈，再看乘五究竟需要哪些指令，而不只比较整份反汇编的行数。

在本章记录的 GCC 14.2.1 / GNU Binutils 2.44 组合上，函数在 ``-O0`` 时占 **40 字节**，在 ``-O2`` 时占 **12 字节**。优化版没有显式的栈访问：反汇编中的 ``add.w r0, r0, r0, lsl #2`` 把低三位产生的值与它左移两位的结果相加，也就是乘五。编译器版本、ABI、源码和优化参数都可能改变这个结果，验收不要求不同版本逐字节相同。

优化结果的适用范围
----------------------------------------

- 函数符号大小不是整个 ``.o`` 文件长度，更不是最终固件 Flash 或最坏栈用量。对象还有节头、符号表等元数据，最终链接还会引入其他内容。
- “指令更少” 不等于已经证明更快；没有运行或计时就不要给出延时、周期或节能结论。``-Wall -Wextra -Wpedantic -Werror`` 是这节课的编译纪律，不是功能正确性的证明。
- 同一个 C 局部变量没有出现在反汇编里，并不意味着计算被漏掉。看优化版如何从输入寄存器得到返回值，再用测试覆盖边界。

体积优化对比
----------------------------------------

接着用本章的 ``cc_m4`` 函数生成 ``-Os`` 产物，并和 ``-O2`` 对照：

.. code-block:: bash

   cc_m4 -Os -E layout.c -o build/layout-Os.i
   cc_m4 -Os -S build/layout-Os.i -o build/layout-Os.s
   arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb \
       -c build/layout-Os.s -o build/layout-Os.o
   for opt in O2 Os; do
       printf '\n-%s\n' "$opt"
       arm-none-eabi-nm -S --radix=d --defined-only "build/layout-$opt.o"
       arm-none-eabi-objdump -d --disassemble=column_width "build/layout-$opt.o"
   done

在本章工具链上，两份函数都是 12 字节，且都用 ``add.w`` 配合移位计算乘五。
记录实际符号大小和指令；仅凭大小相同不能判断指令相同，也不能得出测速结论。
