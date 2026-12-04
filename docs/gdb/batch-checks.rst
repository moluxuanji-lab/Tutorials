批处理：把一次调试变成可复查的记录
====================================================================

.. meta::
   :group: 工程实践
   :summary: 把断点动作写入 GDB 命令文件，跑完程序，再用退出码与固定检查点验证结果。

在线下手敲能定位问题；要让同事复现，最好保存“用什么二进制、在哪停、看到什么”。只用本地自编的 ``batch``，不加载来自外部的 GDB 脚本。命令文件和 Shell 脚本一样，应先阅读内容再执行。

本章将学习：

* 把断点动作保存成 GDB 命令文件。
* 用批处理重放同一次观察，并留下便于核对的输出。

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

练习与来源
----------------------------------------

把断点换成 ``break add_reading if value == 3``，并把断点动作次数的预期改为 1。它能验证边界路径，但少了其余四条的证据。对功能验收，优先写普通程序测试；调试记录用于解释“不符合时实际走到哪了”。

- `GNU GDB：Mode Options <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Mode-Options.html>`_、`Command Files <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Command-Files.html>`_、`Breakpoint Command Lists <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Break-Commands.html>`_。
