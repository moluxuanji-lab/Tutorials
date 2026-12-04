GDB 观察点
====================================================================

.. meta::
   :group: 现场观察
   :summary: 先确认实例的地址与生存期，再用 watch 看到接受计数从 0 变 1，明确硬件观察点的限制。

断点按执行位置暂停，观察点可以在变量值变化时暂停。本章观察第 1 章本地程序中 ``process_batch`` 的局部变量，而不是 GPIO、映射寄存器或其他进程。继续使用 ``-g -O0`` 生成的 ``batch``，并开启一个新的 GDB 会话。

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

累计总和的观察点
----------------------------------------

开启新的 GDB 会话，改为观察 ``total`` 所在的存储：

.. code-block:: gdb

   set disable-randomization off
   break add_reading if value == 2
   run
   set $total_addr = &batch->total
   watch -location *$total_addr
   disable 1
   continue
   print *batch
   delete 2
   continue
   quit

第一次有效输入 3 使 ``total`` 从 0 变为 3，``print *batch`` 显示计数已经为 1。
计数先写、总和后写，所以观察这两个字段会停在不同的位置。下一次运行时重新取地址，
不要沿用旧指针。
