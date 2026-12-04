GDB 源码路径映射
====================================================================

.. meta::
   :group: 工程实践
   :summary: 在本地模拟两台机器的源码路径不同，实测 GDB 从“有行号、无源码”恢复到显示正确源码。

调试信息记录的是编译时的源码路径。如果源码在调试机的另一个目录，GDB 可能知道函数和行号，却无法显示源码。本章使用同一个可执行文件对照映射前后，不启动监听服务，也不启动被调试进程。

一、准备源码路径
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

二、设置源码路径映射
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

远程调试时，本地 GDB 发出命令，目标端的调试服务或探头执行暂停、继续等操作；GDB 使用与目标程序匹配的符号和源码解释状态。两端的工作目录不同，正是本章路径映射的使用场景。本章未运行远程调试；学习连接方式和权限限制，请看 `GNU GDB 手册的 gdbserver 一节 <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Server.html>`_。``gdbserver`` 不自带身份认证，不要将它暴露到公网或共享网络。
