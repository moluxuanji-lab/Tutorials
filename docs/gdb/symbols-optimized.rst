GDB 调试符号与编译优化
====================================================================

.. meta::
   :group: 工程实践
   :summary: 比较同一程序的不同构建和分离的调试文件，区分没有源码行、变量被优化和二进制不匹配。

“打印变量失败”不是一个单一问题：可能没有调试信息，可能关注的值在这个位置没有可用表示，也可能调试器打开的根本不是运行的那份二进制。Arm GNU 课程检查构建产物；本章只关心 GDB 最终能够看到什么。

比较同一源码的调试构建
----------------------------------------

用第一章的 ``batch.c``，保留原有 ``batch``。以下另建两个不同名字的产物，避免用错。

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -g -O0 batch.c -o batch-O0
   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -g -O2 batch.c -o batch-O2
   ./batch-O0
   ./batch-O2
   gdb -q -nx -batch -iex 'set auto-load off' -iex 'set debuginfod enabled off' \
       -ex 'info line main' -ex 'disassemble main' ./batch-O0
   gdb -q -nx -batch -iex 'set auto-load off' -iex 'set debuginfod enabled off' \
       -ex 'info line main' -ex 'disassemble main' ./batch-O2

两个版本都应打印 ``accepted=3 total=15``。两者都有 ``-g``，在本次环境也都有 ``main`` 的源码行；但反汇编不同：验证版的 ``-O0`` 对 ``process_batch`` 有独立调用，``-O2`` 则把这段小计算合在 ``main`` 中。内联、重排、消除临时值都可能令源码单步或变量显示与直觉不一致，不是说 ``-g`` 自动关掉优化。平时可以先尝试 GCC 的 ``-Og -g``，交付构建所见要回到交付时的精确产物。

只剥调试信息，保留可运行程序
----------------------------------------

这组命令使用宿主机 GNU Binutils。在空实验目录操作，不修改第一章的程序或项目交付物。

.. code-block:: bash

   objcopy --only-keep-debug batch-O0 batch.debug
   strip --strip-debug -o batch-noline batch-O0
   gdb -q -nx -batch -iex 'set auto-load off' -iex 'set debuginfod enabled off' \
       -ex 'info line main' ./batch-noline
   objcopy --add-gnu-debuglink=batch.debug batch-noline
   gdb -q -nx -batch -iex 'set auto-load off' -iex 'set debuginfod enabled off' \
       -ex 'info line main' ./batch-noline
   ./batch-noline

第一回查询没有 ``main`` 的行号，仍可能看见函数名；这不是“完全没有任何符号”。加入 debuglink 后，GDB 在本例从同一目录的 ``batch.debug`` 读回调试信息，源码行恢复；可执行文件照常运行。调试文件必须取自同一次构建；文件同名不能证明匹配。

函数符号与行号的对比
----------------------------------------

沿用本章刚生成的 ``batch-O0`` 和 ``batch.debug``。另做一份副本，在加载调试文件的
前后分别检查同一个 ``main``：

.. code-block:: bash

   (
     set -eu
     export LC_ALL=C
     inspect_main() {
         gdb -q -nx -batch -iex 'set auto-load off' -iex 'set debuginfod enabled off' \
             -ex 'info address main' -ex 'info line main' "$1"
     }
     strip --strip-debug -o batch-practice-noline batch-O0
     inspect_main ./batch-O0
     inspect_main ./batch-practice-noline
     ./batch-practice-noline
     objcopy --add-gnu-debuglink=batch.debug batch-practice-noline
     inspect_main ./batch-practice-noline
     ./batch-practice-noline
   )

三个查询都能报告 ``main`` 的地址，但只有第一个和第三个有 ``batch.c`` 的行号。
剥离前后程序的运算不变；副本加链接前、加链接后都打印 ``accepted=3 total=15``。
照此区分“符号还在”“有源码行”和“运行结果正确”。
