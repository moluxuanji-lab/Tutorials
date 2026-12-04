预处理、条件编译与宏
========================================================================

.. meta::
   :summary: 用 0/1 宏选择日志功能，用类型明确的内联函数计算，验证两种构建以及非法配置。
   :group: 数据和模块

同一段采样逻辑需要两个版本：开发构建多输出一条日志，普通构建不输出。开关影响哪些代码被编译；限幅运算只是在运行时把一个值换成另一个值。不必为这两件事都写宏。

条件编译选代码，函数处理值
------------------------------------------------------------------

预处理以记号为单位展开宏。对象式宏适合提供开关；函数式宏看似函数调用，却会把实参按替换规则放进宏体。给参数和整体加括号能防运算符优先级出错，却不能让被写了两遍的实参只求值一次。如果实参会取出下一条采样，重复求值甚至会多取一条。

``#ifdef NAME`` 问“这个名字是否已定义”；把它定义为 0，答案仍是“是”。约定只取 0/1 的功能开关，要用 ``#if NAME`` 检查其值。下面先提供默认值，再检查宏展开后的表达式是否为 0 或 1。每次使用开关宏都加括号，避免宏展开成表达式时改变判定的优先级。也用 GCC 的 ``-Wundef`` 协助发现误拼成标识符的值。

对有类型的计算，普通函数或 ``static inline`` 往往更直观。这里不论实际是否内联，作为函数实参的那一次取样都只求值一次。``inline`` 不是让编译器必须把函数体展开的命令。

实验：同一份限幅代码构建三次
------------------------------------------------------------------

把默认开关留给普通构建；命令行仅覆盖开关值，不复制源文件。可数的 ``reads`` 用来证明启用日志没有多读一次样本。

保存为 ``config_demo.c``：

.. code-block:: c

   #include <assert.h>
   #include <stdio.h>

   #ifndef DEMO_TRACE
   #define DEMO_TRACE 0
   #endif
   #if (DEMO_TRACE) != 0 && (DEMO_TRACE) != 1
   #error "DEMO_TRACE must be 0 or 1"
   #endif

   static unsigned next_sample(unsigned *reads)
   {
       ++*reads;
       return 17u;
   }

   static inline unsigned clip_max(unsigned value, unsigned limit)
   {
       return value > limit ? limit : value;
   }

   int main(void)
   {
       unsigned reads = 0;
       unsigned limited = clip_max(next_sample(&reads), 10u);
   #if (DEMO_TRACE)
       puts("trace: sample complete");
   #endif
       assert(limited == 10u && reads == 1u);
       printf("limited=%u reads=%u\n", limited, reads);
       return 0;
   }

复现与验收
------------------------------------------------------------------

在这几个文件所在的目录执行（Linux shell）：

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -Wundef config_demo.c -o quiet
   ./quiet
   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -Wundef -DDEMO_TRACE=1 config_demo.c -o verbose
   ./verbose
   if gcc -std=c11 -Wundef -Werror -DDEMO_TRACE=2 -c config_demo.c -o bad.o 2>bad.log; then
       echo 'unexpected: accepted 2'; exit 1
   else
       grep -Fq 'DEMO_TRACE must be 0 or 1' bad.log && echo '2: rejected'
   fi

预期标准输出；在 x86-64 Linux 的 GCC 14.2.0 上逐行核对通过：

.. code-block:: text

   limited=10 reads=1
   trace: sample complete
   limited=10 reads=1
   2: rejected

普通构建只输出限幅结果。开启日志后额外输出一行，但取样次数仍是 1；非法值在预处理阶段报错，实验脚本核对诊断后才打印 ``2: rejected``。这种受控的失败是配置校验成功，不是开发版运行失败。

练习：再显式传入 ``-DDEMO_TRACE=0``，输出应与默认构建相同。判断原因：开关已定义，但值为假。若要排查“改开关没有效果”，先核对实际编译命令，再查看该翻译单元经预处理后留下哪一条分支。

适用范围
--------

实验只比较主机生成的两个程序和一次预期诊断。

比较默认构建和显式关闭
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

沿用 ``config_demo.c``，执行下面的 Shell 代码。先比较两份程序的实际输出，再用 ``-E`` 只做预处理，并检查日志那一行有没有保留。无需修改 C 文件。

.. code-block:: bash

   (
       set -eu
       export LC_ALL=C
       gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -Wundef config_demo.c -o default_trace
       gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -Wundef -DDEMO_TRACE=0 config_demo.c -o trace_off
       ./default_trace > default_trace.txt
       ./trace_off > trace_off.txt
       diff -u default_trace.txt trace_off.txt
       cat trace_off.txt

       gcc -std=c11 -E -P -DDEMO_TRACE=0 config_demo.c -o trace_off.i
       gcc -std=c11 -E -P -DDEMO_TRACE=1 config_demo.c -o trace_on.i
       ! grep -Fq 'trace: sample complete' trace_off.i || exit 1
       grep -Fq 'trace: sample complete' trace_on.i
       printf '%s\n' 'trace line: absent with 0, present with 1'
   )

预期输出：

.. code-block:: text

   limited=10 reads=1
   trace line: absent with 0, present with 1

``DEMO_TRACE`` 定义为 0 时，宏存在，但是 ``#if (DEMO_TRACE)`` 判断为假。
