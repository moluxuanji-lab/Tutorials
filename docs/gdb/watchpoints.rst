观察点：从“谁经过这里”换成“谁改了这个值”
====================================================================

.. meta::
   :group: 现场观察
   :summary: 先确认实例的地址与生存期，再用 watch 看到接受计数从 0 变 1，明确硬件观察点的限制。

当你还不知道哪一句修改了计数，与其到处打断点，不如观察真正关心的变量。这里观察第一章本地程序中 ``process_batch`` 栈上的计数，**不是**监视 GPIO、映射寄存器或其他进程。继续使用 ``-g -O0`` 生成的 ``batch``，开启一个新 GDB 会话。

本章将学习：

* 用观察点追踪具体对象的写入，再对照触发的位置。
* 判断作用域和目标支持何时会限制观察点。

.. code-block:: bash

   gdb -q -nx -iex 'set auto-load off' -iex 'set debuginfod enabled off' ./batch

定位本轮实例，再观察变化
----------------------------------------

.. code-block:: gdb

   set disable-randomization off
   break add_reading if value == 2
   run
   print *batch
   set $accepted_addr = &batch->accepted
   watch -location *$accepted_addr
   disable 1
   continue
   print *batch
   delete 2
   continue
   quit

- 在初次进入 ``add_reading`` 时，计数为 0、总和为 0。``set $accepted_addr`` 存的是 GDB 自己的便利变量，不改 C 程序数据。
- ``watch -location`` 观察这次运行的该块存储；``disable 1`` 停用辅助断点，让下次停下是观察点引起的。第一次有效输入是 3，应观察到计数从 0 变成 1。此时总和还未增加，所以观察点回答的是“哪个写入刚完成”，不表示整段更新已结束。
- 上述新会话只有断点 1 和观察点 2；若你之前加过其他断点，先 ``info break`` 查编号。删掉观察点再继续，以免继续观察已经离开生命周期的栈地址。下一次 ``run`` 需要重新取地址。

观察点不会无条件生效
----------------------------------------

普通 ``watch`` 关注表达式值变化，有些目标可借硬件触发，也可由软件逐步比较；支持、可观察大小和数量受目标与调试实现约束。软件方式可能比正常运行慢很多。``rwatch`` 和 ``awatch`` 分别针对读和访问，GNU GDB 的这两种命令要求硬件支持。本章不假设你的板卡支持，也不会为了演示修改系统策略。

练习与来源
----------------------------------------

在同一模式下改为观察 ``&batch->total``；有效输入 3 使其第一次从 0 变为 3。再说明为什么它停的位置会和计数观察点不同。

- `GNU GDB：Setting Watchpoints <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Set-Watchpoints.html>`_、`Convenience Variables <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Convenience-Vars.html>`_。
