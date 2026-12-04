GDB 调用栈与变量
====================================================================

.. meta::
   :group: 现场观察
   :summary: 用 bt 和 frame 回到上层循环，核对实参、数组下标、局部变量和当前内存。

GDB 停在 ``should_keep`` 时，当前帧能看到参数值 3。要检查对应的数组下标和此前的累计值，需要选择调用者的栈帧。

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

读取循环下标和累计值
----------------------------------------

仍用 ``-g -O0`` 的原版程序，新开会话，将停点换到值为 7 的一轮：

.. code-block:: gdb

   set disable-randomization off
   break should_keep if value == 7
   run
   bt
   frame 2
   print i
   print readings[i]
   print result.total
   frame 0
   continue
   quit

``bt`` 应显示 ``process_batch`` 在第 2 帧，再进入该帧。三个 ``print`` 的值依次是
2、7、3：下标 2 是第三条读数，当前的 7 还没加进去。若优化改变了调用栈，
以 ``bt`` 中的函数名为准，不照搬编号。
