综合练习：定位“正好等于阈值时少算了一条”
====================================================================

.. meta::
   :group: 综合练习
   :summary: 复现一个无害的比较逻辑偏差，用条件断点和栈帧拿到证据，修完再做结果回归。

这次只在自己的小程序上模拟一次常见的边界错误。规则仍是读数大于等于 3 就保留。先取得失败结果，再解释为什么；不要看到一个可疑的运算符就跳过证据。

本章将学习：

* 先重现阈值边界漏计，再把断点条件缩到对应输入。
* 对照函数返回与汇总结果，修改比较条件后重跑回归。

一、制造一份可复现的失败产物
----------------------------------------

第一章的 ``batch.c`` 应是未改练习值的原版。下面另建文件，不覆盖它：

.. code-block:: bash

   sed 's/return value >= 3u;/return value > 3u;/' batch.c > batch-bug.c
   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -g -O0 batch-bug.c -o batch-bug
   ./batch-bug

实际打印 ``accepted=2 total=12``，缺的值是阈值 3。到这里我们只知道输出，尚未确认遗漏发生的具体环节。

二、把范围缩到那次调用
----------------------------------------

.. code-block:: bash

   gdb -q -nx -iex 'set auto-load off' -iex 'set debuginfod enabled off' ./batch-bug

.. code-block:: gdb

   set disable-randomization off
   break should_keep if value == 3
   run
   bt
   print value
   finish
   continue
   quit

命中时已经传入 3，调用栈也证明它来自处理批次的路径；``finish`` 返回 0，与规则冲突。这比修改总计、在循环里多加一次计数更贴近原因。因修复的是业务条件，不是对寄存器或设备的操作，所以这里只改取样谓词。

三、修复并留下回归输出
----------------------------------------

.. code-block:: bash

   (
     set -euo pipefail
     sed 's/return value > 3u;/return value >= 3u;/' batch-bug.c > batch-fixed.c
     gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -g -O2 batch-fixed.c -o batch-fixed
     ./batch-fixed | grep -Fx 'accepted=3 total=15'
   )

验收单至少记三条：失败输出、错误停点及参数/返回值、修复后输出。再想一个一般的测试方法：把输入阈值以下、恰好阈值、阈值以上分别作为断言，不依赖调试器。GDB 给出定位证据，程序测试防止问题回来。

- `GNU GDB：Break Conditions <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Conditions.html>`_、`Backtraces <https://sourceware.org/gdb/current/onlinedocs/gdb.html/Backtrace.html>`_。
