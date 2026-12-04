调用栈与变量：同一个停点，怎样查到调用者
====================================================================

.. meta::
   :group: 现场观察
   :summary: 用 bt 和 frame 回到上层循环，核对实参、数组下标、局部变量和当前内存。

停在 ``should_keep`` 只能证明“这次传进来的是 3”。要知道它是数组的第几个元素、到这里前接受了几条，应该读调用者的帧，而不是在当前函数里硬找不属于它的变量。

本章将学习：

* 从停下的函数向调用者回溯，选择对应栈帧。
* 区分当前栈帧的参数、局部变量和调用现场。

从停点向上找证据
----------------------------------------

继续使用第一章的 ``-g -O0`` 二进制，在新的会话里运行：

.. code-block:: bash

   gdb -q -nx -iex 'set auto-load off' -iex 'set debuginfod enabled off' ./batch

.. code-block:: gdb

   set disable-randomization off
   break should_keep if value == 3
   run
   bt
   frame 0
   info args
   frame 2
   info locals
   print readings[i]
   ptype readings
   print sizeof readings[0]
   x/5uw readings
   frame 0
   continue
   quit

这版的预期调用顺序是帧 0 ``should_keep``、帧 1 ``add_reading``、帧 2 ``process_batch``、帧 3 ``main``。在帧 2 看到 ``i = 1``，``readings[i]`` 等于 3，且 ``result`` 的计数和总和都为 0，因为首个值 2 不满足阈值。``frame`` 只改变当前查看位置，不会让程序回到过去，也不执行代码。

``ptype`` 显示类型；``print`` 用 C 语义解释表达式；``x/5uw`` 从指定地址读 5 个 4 字节字，以无符号十进制打印。先看 sizeof：这是已验证的 x86-64 上与本例 ``unsigned`` 宽度相符的格式，不把 C 的所有平台都当成 32 位 unsigned。可输出稳定的 ``2 3 7 1 5``；行首绝对地址和每行显示几个值都不是固定结果。只读取这份自有程序中本章创建的数组。

练习与来源
----------------------------------------

换成 ``value == 7`` 的条件断点，记下调用者里 ``i``、当前元素和已累计总和。预期依次是 2、7、3。若开启优化后缺少某些帧，不要使用固定的 ``frame 2`` 猜是哪一帧。

- `GNU GDB：Backtraces <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Backtrace.html>`_、`Information About a Frame <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Frame-Info.html>`_、`Examining Memory <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Memory.html>`_。
