编译并运行第一个 C 程序
========================

.. meta::
   :summary: 用宿主 GCC 运行 C11 示例，再区分独立环境编译与交叉编译。
   :group: 入门

一个 C 文件要经过编译和链接，才能变成电脑能运行的程序。本章用一行输出串起这个过程。

.. note::

   本章在电脑上编译运行，不连接开发板。先确认 ``gcc --version`` 能正常执行。Windows 示例使用能生成 Windows 程序的 GCC（如 MinGW-w64），不是面向单片机的 ``arm-none-eabi-gcc``。

第一个程序
----------

将下面的代码保存为 ``first_program.c``：

.. code-block:: c

   #include <stdio.h>

   int main(void)
   {
       const int supply_mv = 3300;
       printf("Supply: %d mV\n", supply_mv);
       return 0;
   }

``<stdio.h>`` 提供 ``printf`` 的声明；``%d`` 对应这里的 ``int``。
``3300`` 是演示常量，不是测量值。正常结束时程序返回 ``0``。

Linux 在源文件所在目录执行：

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic first_program.c -o first_program
   ./first_program

Windows 上用 PowerShell：

.. code-block:: powershell

   gcc -std=c11 -Wall -Wextra -Wpedantic first_program.c -o first_program.exe
   .\first_program.exe

``-std=c11`` 选择 C11 方言，警告选项帮助发现问题，不替代测试。
``-o`` 指定输出文件。若编译失败，先查第一条错误，不要误运行旧文件。

Linux 实测输出：

.. code-block:: text

   Supply: 3300 mV

两种 C 执行环境
--------------

C11 区分宿主环境（hosted）与独立环境（freestanding）。在宿主环境，
C 运行时按标准约定调用 ``main``，标准库提供本章用到的 ``printf``。
独立环境的入口名称、类型和终止效果由实现定义；不要假定有 ``main``、
终端或完整标准库。这不代表「没有标准头文件」：C11 最低集合包括
``<stddef.h>``、``<stdint.h>`` 等，完整清单见 N1570 第 4 节。

使用 ``-ffreestanding`` 不会把当前 GCC 变成 Arm 交叉编译器。
将下列纯算术函数保存为 ``ticks.c``：

.. code-block:: c

   unsigned ticks_from_ms(unsigned ms)
   {
       return ms / 10u;
   }

在 Linux 中执行：

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -ffreestanding -c ticks.c -o ticks.o
   readelf -h ticks.o

本次使用 x86-64 GCC，生成的仍是 x86-64 可重定位目标文件
（``Type: REL``）。``-c`` 跳过链接，所以没有生成可执行程序。
要面向 MCU，还需目标工具链、适合的 CPU／ABI 参数，以及正确的
启动代码与链接脚本；仅在电脑上编译成功不代表能在板子上运行。

练习与验收
----------

#. 把 ``supply_mv`` 改为 ``5000``，编译后确认输出 ``Supply: 5000 mV``。
#. 查看 ``ticks.o`` 的 ``Type`` 与 ``Machine``，解释为何此处未生成可执行文件，
   以及为何 ``-ffreestanding`` 没有改变目标架构。

改值和检查目标文件
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

把下面的程序另存为 ``first_practice.c``；``ticks.c`` 沿用上面的代码。先运行宿主程序，再检查重新生成的目标文件。

.. code-block:: c

   #include <stdio.h>

   int main(void)
   {
       const int supply_mv = 5000;
       printf("Supply: %d mV\n", supply_mv);
       return 0;
   }

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror first_practice.c -o first_practice &&
   ./first_practice &&
   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -ffreestanding -c ticks.c -o ticks.o &&
   LC_ALL=C readelf -h ticks.o | awk '/Type:|Machine:/ { sub(/^[[:space:]]+/, ""); print }'

预期输出：

.. code-block:: text

   Supply: 5000 mV
   Type:                              REL (Relocatable file)
   Machine:                           Advanced Micro Devices X86-64

这里的 ``-c`` 停在编译和汇编之后，没有链接；``REL`` 表示可重定位目标文件。``-ffreestanding`` 改变编译器对执行环境的假设，不改变所用工具链的目标。``Machine`` 这一行是在 x86-64 Linux 上的观测值。

验证范围：Debian x86-64 / GCC 14.2.0 上，首例与改值练习均实际编译运行；
独立环境示例已编译并检查目标文件。未验证 Windows、ARM 或实板。
