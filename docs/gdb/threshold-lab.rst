综合练习：阈值判断错误
====================================================================

.. meta::
   :group: 综合练习
   :summary: 复现一个无害的比较逻辑偏差，用条件断点和栈帧拿到证据，修完再做结果回归。

这次只在自己的小程序上模拟一次常见的边界错误。规则仍是读数大于等于 3 就保留。先取得失败结果，再解释为什么；不要看到一个可疑的运算符就跳过证据。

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

边界输入回归
----------------------------------------

从 ``batch-fixed.c`` 生成三个单输入变体。分别测试阈值以下、恰好阈值、阈值以上；
这一步不启动调试器：

.. code-block:: bash

   (
     set -eu
     check_reading() {
         local value=$1 expected=$2 name actual
         name="batch-case-$value"
         sed "s/{2u, 3u, 7u, 1u, 5u}/{${value}u}/" batch-fixed.c > "$name.c"
         gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -O2 "$name.c" -o "$name"
         actual=$(./"$name")
         printf 'input=%s: %s\n' "$value" "$actual"
         test "$actual" = "$expected"
     }
     check_reading 2 'accepted=0 total=0'
     check_reading 3 'accepted=1 total=3'
     check_reading 4 'accepted=1 total=4'
   )

每条输出应与调用里给出的预期一致，否则这一组检查失败。把这三条与最初的失败
输出、GDB 里的参数和返回值一起记录；前者验证修复，后者说明为什么漏计。
