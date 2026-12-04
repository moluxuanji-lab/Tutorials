断点与单步：只停在你要查的那一次
====================================================================

.. meta::
   :group: 现场观察
   :summary: 分清 next、step、finish、continue，用条件断点验证输入刚等于阈值时的函数返回值。

上章的程序会测试五个读数。假设需求是“等于 3 也接受”，可以让调试器只在读数是 3 的那一轮停下。继续使用本目录的 ``batch.c`` 和 ``-g -O0`` 构建；每个练习重新启动一个 GDB 会话，避免上一轮的断点干扰。

本章将学习：

* 区分步入、步过和结束当前函数的用途。
* 用临时断点和条件断点，只观察你要查的调用。

先用临时断点看调用边界
----------------------------------------

.. code-block:: bash

   gdb -q -nx -iex 'set auto-load off' -iex 'set debuginfod enabled off' ./batch

.. code-block:: gdb

   set disable-randomization off
   tbreak add_reading
   run
   print value
   step
   finish
   continue
   quit

本例第一次 ``add_reading`` 的参数是 2。``tbreak`` 命中后自行删除；``step`` 在当前语句尝试进入有源码信息的函数（在本例进入 ``should_keep``），``finish`` 继续执行直到该栈帧返回。预期返回 0。``continue`` 则不是单步，它一直运行到下一个停止条件或程序结束。``next`` 与 ``step`` 的区别，是它通常把当前源码行中的函数调用看作一步，不进入函数体。

用条件把范围缩小到边界值
----------------------------------------

退出并按前面的 Bash 命令重新打开 GDB。条件提到的变量必须在该断点位置可见，优化过的程序还可能让取值受到限制。

.. code-block:: gdb

   set disable-randomization off
   break should_keep if value == 3
   run
   info break
   print value
   finish
   continue
   quit

``print value`` 得到 3，``finish`` 显示该函数返回 1。``info break`` 列出条件和命中状态。要针对一次运行去除检查，可以按列表中的编号用 ``disable 编号`` 暂时关闭，或用 ``delete 编号`` 删除；这里无需删除也能退出，因为剩余读数没有另一个 3。

练习与来源
----------------------------------------

把条件改为 ``value == 7``，确认这次停在第三个输入，返回仍为 1。进阶：在 ``add_reading`` 处用下一章的栈帧命令确认是哪一次循环调用了它。不要用指令地址或调试器自增的结果编号当作固定输出。

- `GNU GDB：Setting Breakpoints <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Set-Breaks.html>`_、`Break Conditions <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Conditions.html>`_、`Continuing and Stepping <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Continuing-and-Stepping.html>`_。
