GDB 批处理
====================================================================

.. meta::
   :group: 工程实践
   :summary: 把断点动作写入 GDB 命令文件，跑完程序，再用退出码与固定检查点验证结果。

GDB 可以从命令文件读取断点和打印指令，批量运行同一组检查。记录所用的二进制文件、停点和输出，就能重放调试过程。本章只使用本地自编的 ``batch``，不加载未经检查的外部脚本。

写出断点动作
----------------------------------------

保存为 ``trace.gdb``。这里在 ``add_reading`` 每次进入时记录改变前的计数，然后立即继续。``silent`` 必须位于断点动作列表的开头；``continue`` 之后放在同一动作列表的命令不会执行。

.. code-block:: gdb

   # trace.gdb
   set disable-randomization off
   break add_reading
   commands
     silent
     printf "READING value=%u before=%u\n", value, batch->accepted
     continue
   end
   run

从 Bash 运行：

.. code-block:: bash

   (
     set -euo pipefail
     gdb -q -nx --batch --return-child-result \
         -iex 'set auto-load off' -iex 'set debuginfod enabled off' \
         -x trace.gdb ./batch | tee trace.log
     test "$(grep -c '^READING value=' trace.log)" -eq 5
     grep -Fx 'READING value=3 before=0' trace.log
     grep -Fx 'accepted=3 total=15' trace.log
   )

``-x`` 读取命令文件，``--batch`` 执行完退出，``--return-child-result`` 要求结合被调程序的退出状态判断。管道末尾的 ``tee`` 成功不能掩盖 GDB 出错，所以 Bash 用 ``pipefail``；最后再独立检查五次读数、边界点和正常输出。不要用绝对地址或行号硬匹配日志。

单次边界命中
----------------------------------------

在同一目录从 ``trace.gdb`` 另存一份命令文件，只改变断点条件：

.. code-block:: bash

   (
     set -euo pipefail
     sed 's/^break add_reading$/break add_reading if value == 3/' \
         trace.gdb > trace-boundary.gdb
     gdb -q -nx --batch --return-child-result \
         -iex 'set auto-load off' -iex 'set debuginfod enabled off' \
         -x trace-boundary.gdb ./batch | tee trace-boundary.log
     test "$(grep -c '^READING value=' trace-boundary.log)" -eq 1
     grep -Fxq 'READING value=3 before=0' trace-boundary.log
     grep -Fxq 'accepted=3 total=15' trace-boundary.log
   )

日志只出现一条 ``READING value=3 before=0``，程序汇总仍为 ``accepted=3 total=15``。
这只给出边界那次调用的证据，其余四次没有被记录；它不能替代普通功能测试。
