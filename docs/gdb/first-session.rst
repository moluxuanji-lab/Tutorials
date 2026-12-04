第一次用 GDB：停在函数入口，再读出运行结果
====================================================================

.. meta::
   :group: 入门
   :summary: 用一个完整的 C11 批次程序走完编译、启动、单步、打印和退出，知道每一步在哪个终端执行。

程序打印 ``accepted=3 total=15``。如果你想知道这两个数字从哪些输入来，日志只能告诉你最后发生了什么；调试器还能让你停在计算前后，直接看参数、变量和执行位置。

本章将学习：

* 用带符号的 C 程序建立第一个 GDB 会话。
* 从函数停点读取参数，再继续运行到输出。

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

练习与来源
----------------------------------------

把 ``readings`` 中的 1 改成 4，重新编译，再调试一次。说明变化发生在哪一步，验证预期是接受 4 条、总和 19。这个练习的起点是同一源码、同一目录的新二进制，不要把未重编的运行结果归因于 GDB。

- 入门延伸：`菜鸟教程：Linux gdb 命令 <https://www.runoob.com/linux/linux-comm-gdb.html>`_；本课程的程序和步骤为独立示例。
- 官方依据：`GNU GDB：Starting your Program <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Starting.html>`_、`GNU GDB：Mode Options <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Mode-Options.html>`_、`GNU GDB 下载与当前稳定版 <https://www.sourceware.org/gdb/download/>`_。
