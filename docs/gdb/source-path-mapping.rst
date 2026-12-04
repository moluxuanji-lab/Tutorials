符号有了，源码在哪：把构建路径映射到本机
====================================================================

.. meta::
   :group: 工程实践
   :summary: 在本地模拟两台机器的源码路径不同，实测 GDB 从“有行号、无源码”恢复到显示正确源码。

同事发来带调试信息的程序，你能看到 ``main`` 的行号，却打不开那一行。通常不是再加一次 ``-g`` 就好：调试信息里记录的是编译时的路径，而你的源码保存在别处。本章用同一个可执行文件做对照，不启动任何监听服务，也不让 GDB 启动被调试的进程。

本章将学习：

* 判断找不到源码是记录的路径不匹配，还是缺少调试符号。
* 用同一程序的两份路径位置验证源码映射，不必连接远程机器。

一、保留同一份程序，模拟另一台机器的路径
----------------------------------------

在第一章的实验目录里执行。要保证演示时不可见虚拟路径，实际源码与 GDB 的工作目录分开。

.. code-block:: bash

   mkdir -p mapped/source mapped/session
   cp batch.c mapped/source/batch.c
   (
     set -e
     cd mapped/source
     source_dir="$(pwd -P)"
     gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -g -O0 \
         -fdebug-prefix-map="$source_dir"=/gdb-course-build-tree \
         "$source_dir/batch.c" -o ../session/batch-mapped
   )

``-fdebug-prefix-map`` 把这次构建的真实源文件路径写成虚拟前缀。它不搬动任何源码，也不是为了修改源程序行为。把源码复制到另一目录是为了给 GDB 一个明确且匹配的本机位置。

二、确认是路径问题，再验证映射
----------------------------------------

.. code-block:: bash

   (
     set -euo pipefail
     export LC_ALL=C
     source_dir="$(cd mapped/source && pwd -P)"
     cd mapped/session
     ./batch-mapped
     sha256sum batch-mapped > image.sha256

     gdb -q -nx --batch -iex 'set auto-load off' -iex 'set debuginfod enabled off' \
         -ex 'info line main' ./batch-mapped
     gdb -q -nx --batch -iex 'set auto-load off' -iex 'set debuginfod enabled off' \
         -ex 'list main' ./batch-mapped > without-map.log 2>&1
     grep -F '/gdb-course-build-tree/batch.c: No such file or directory' without-map.log

     gdb -q -nx --batch -iex 'set auto-load off' -iex 'set debuginfod enabled off' \
         -ex "set substitute-path /gdb-course-build-tree \"$source_dir\"" \
         -ex 'show substitute-path' -ex 'list main' ./batch-mapped | tee with-map.log
     grep -F 'const Batch result = process_batch();' with-map.log
     sha256sum -c image.sha256
   )

Debian GDB 16.3 实测：程序仍输出 ``accepted=3 total=15``；第一次 ``info line main`` 可找行号，但第一次 ``list main`` 报源码找不到；加映射后显示本地正确的 C 行，二进制哈希验证不变。缺少源码那次 GDB 返回了 0，所以必须检查提示，不能把命令的退出码当成“源码已找到”。

路径映射只回答“到哪里找文件”。保证源文件对应同一次构建仍是你的责任；同名源码或相近的文件日期都不能替代版本记录。若源码树保留目录结构，用前缀映射比逐个添加目录更直观。

远程调试延伸
----------------------------------------

远程调试时，本地 GDB 发出命令，目标端的调试服务或探头执行暂停、继续等操作；GDB 使用与目标程序匹配的符号和源码解释状态。两端的工作目录不同，正是本章路径映射的使用场景。本章未运行远程调试；学习连接方式和权限限制，请看 GNU 手册。``gdbserver`` 不自带身份认证，不要将它暴露到公网或共享网络。

- `GNU GDB：Specifying Source Directories <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Source-Path.html>`_。
- `GCC 14.2：Debugging Options <https://gcc.gnu.org/onlinedocs/gcc-14.2.0/gcc/Debugging-Options.html>`_。
- `GNU GDB：Using the gdbserver Program <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Server.html>`_。
