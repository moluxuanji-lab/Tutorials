GDB 基本使用
====================================================================

.. meta::
   :group: 入门
   :summary: 用一个完整的 C11 批次程序走完编译、启动、单步、打印和退出，知道每一步在哪个终端执行。

GDB 可以暂停程序，查看执行位置、函数参数和变量，再让程序继续执行。本章用一个 C 程序练习这些操作，并核对最后的输出 ``accepted=3 total=15``。

正文的命令面向 Linux。已用 Debian 13、GCC 14.2.0、GDB 16.3 实测 C 示例、静态符号和分离调试文件；另外用 Windows MinGW GCC 15.1、GDB 16.2 验证了相同例子的本机运行、断点、单步、观察点、调用栈和批处理。Linux 云端禁止进程追踪，不把 Windows 结果当作 Linux 结果；第 7 章的源码路径映射已在 Debian 实测。

把版本和配置记下来
----------------------------------------

以下以 Bash 为例。在一个新目录创建 ``batch.c``，后面各章复用它。先确认终端里的编译器和调试器：

.. code-block:: bash

   gcc --version
   gdb --version

GNU 的 ``current`` 手册跟随开发版，不是你机器上的版本号。2026 年 12 月 4 日查阅时，官方稳定版为 18.1，当前网上手册标为 19.0.50 开发快照；本文以 16.3 为示例基准。若命令或显示有区别，先在自己版本里用 ``help 命令`` 核对。

准备一个可重复的程序
----------------------------------------

.. code-block:: c

   /* batch.c */
   #include <stdio.h>

   typedef struct {
       unsigned accepted;
       unsigned total;
   } Batch;

   static int should_keep(unsigned value)
   {
       return value >= 3u;
   }

   static void add_reading(Batch *batch, unsigned value)
   {
       if (should_keep(value)) {
           ++batch->accepted;
           batch->total += value;
       }
   }

   static Batch process_batch(void)
   {
       const unsigned readings[] = {2u, 3u, 7u, 1u, 5u};
       Batch result = {0u, 0u};
       for (size_t i = 0; i < sizeof readings / sizeof readings[0]; ++i) {
           add_reading(&result, readings[i]);
       }
       return result;
   }

   int main(void)
   {
       const Batch result = process_batch();
       printf("accepted=%u total=%u\n", result.accepted, result.total);
       return 0;
   }

编译与第一次直接运行：

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -g -O0 batch.c -o batch
   ./batch

``-g`` 写入调试信息；``-O0`` 单独关掉大部分优化，方便第一轮观察。你应看到 ``accepted=3 total=15``。没有这条基线输出，后面很难判断是调试方式还是程序本身有问题。

在正确的位置看值
----------------------------------------

先在 Bash 输入下面一行，看到 ``(gdb)`` 后，再输入第二段。``-nx`` 不读取任何 GDB 初始化文件；此处另关自动装载和在线查找调试信息，以便在不借助外部脚本和服务的情况下复现。

.. code-block:: bash

   gdb -q -nx -iex 'set auto-load off' -iex 'set debuginfod enabled off' ./batch

.. code-block:: gdb

   set disable-randomization off
   start
   next
   print result
   continue
   quit

``start`` 从头运行并临时停在 ``main``，这时首行的局部结构体还未初始化。``next`` 执行初始化（包含整个函数调用），到下一源码行；这时再读 ``result``，预期可看到 ``{accepted = 3, total = 15}``。继续后程序打印并正常退出，最后退出调试器。保留操作系统默认的地址随机化不影响本例；不要把绝对地址或 PID 当作验收项。Windows 上可将自己编译的产物命名为 ``batch.exe``；Windows 验证用 ``-x`` 读取 GDB 命令文件，不照搬面向 Linux 的启动选项。

替换输入后的调试
----------------------------------------

把 ``readings`` 里的 1 改成 4。用不同的文件名保留原版，后续各章仍用原版 ``batch``：

.. code-block:: bash

   sed 's/7u, 1u, 5u/7u, 4u, 5u/' batch.c > batch-exercise.c
   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -g -O0 batch-exercise.c -o batch-exercise
   ./batch-exercise
   gdb -q -nx -iex 'set auto-load off' -iex 'set debuginfod enabled off' ./batch-exercise

.. code-block:: gdb

   set disable-randomization off
   start
   next
   print result
   continue
   quit

程序输出 ``accepted=4 total=19``。``next`` 执行完初始化后，``result``
就已经是 ``{accepted = 4, total = 19}``；多出来的一条来自 4 通过了筛选条件，
不是打印时才算出来的。
