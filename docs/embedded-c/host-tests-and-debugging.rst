宿主测试与源代码故障定位
========================================================================

.. meta::
   :summary: 用一条边界用例抓住回归，再用同一份二进制的调试符号找到出错函数。
   :group: 工程实践

“编译通过”只说明编译器接受了程序。比如一个 12 位采样值合法范围是 0–4095，错误写法 ``x < 4095`` 一样能编译，测试还可能一直拿 2000 当输入而发现不了。先让边界变成验收条件，再用构建产物定位。

本章将学习：

* 先为程序写预期结果，再用失败用例缩小排查范围。
* 分清主机逻辑检查和目标端验证，记录可复现的故障输入。

先定结果，再选工具
----------------------------------------------------------------

这里测 0、4094、4095、4096，覆盖两个有效边界和一个紧邻的无效值。正常构建必须退出 0；人为插入回归的版本必须以指定诊断及非零退出，不能把“启动失败”误记成用例抓到了问题。本例用明确的比较与返回码，而不是把测试行为放进可由 ``NDEBUG`` 禁用的 ``assert``。

``-g3`` 生成调试信息，``-O0`` 便于观察此实验的函数；这不是产品的构建配置。符号文件要和所调试的二进制对应。后面 ``nm`` 得到的是 ELF 内符号值，不是任意正在运行进程的地址；解析真实进程地址还要考虑加载位置等条件。

实验：有意引入一条可控回归
----------------------------------------------------------------

保存为 ``range_demo.c``：

.. code-block:: c

   #include <stdbool.h>
   #include <stddef.h>
   #include <stdio.h>

   static bool sample_in_range(unsigned raw)
   {
   #ifdef DEMO_EDGE_REGRESSION
       return raw < 4095u;          /* deliberately wrong for 4095 */
   #else
       return raw <= 4095u;
   #endif
   }

   int main(void)
   {
       static const struct { unsigned input; bool expected; } cases[] = {
           {0u, true}, {4094u, true}, {4095u, true}, {4096u, false}
       };
       for (size_t i = 0; i < sizeof cases / sizeof cases[0]; ++i) {
           const bool actual = sample_in_range(cases[i].input);
           if (actual != cases[i].expected) {
               fprintf(stderr, "range regression: input=%u actual=%d expected=%d\n",
                       cases[i].input, actual, cases[i].expected);
               return 1;
           }
       }
       puts("4 boundary cases passed");
       return 0;
   }

复现与验收
----------------------------------------------------------------

用 Linux 上的 GCC 和 GNU binutils。先测正确行为，再从错误版本的 ELF 找到这个比较函数。脚本只打印稳定输出，不把随构建变化的符号地址写入验收答案。

.. code-block:: bash

   (
      set -eu
      export LC_ALL=C
      gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -g3 -O0 range_demo.c -o clean
      ./clean
      gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -g3 -O0 \
          -DDEMO_EDGE_REGRESSION=1 range_demo.c -o defect
      status=0
      ./defect >defect.out 2>defect.log || status=$?
      test "$status" -eq 1
      grep -Fx 'range regression: input=4095 actual=0 expected=1' defect.log

      addr=$(nm -n ./defect | awk '$3 == "sample_in_range" { print "0x" $1 }')
      test -n "$addr"
      addr2line -f -e ./defect "$addr" | awk '
          NR == 1 { func = ($0 == "sample_in_range") }
          NR == 2 { source = ($0 ~ /range_demo\.c:[1-9][0-9]*$/) }
          END { exit !(func && source) }'
      printf 'debug info: sample_in_range in range_demo.c\n'
   )

下列输出已在 x86-64 Linux、GCC 14.2.0 上逐字核对：

.. code-block:: text

   4 boundary cases passed
   range regression: input=4095 actual=0 expected=1
   debug info: sample_in_range in range_demo.c

``addr2line`` 找到了函数对应的源码位置，不是自动定位到哪一个比较错了。结合诊断中的输入值检查实现，才能得出是 “<” 写成了边界排除。练习：用 ``-O2`` 重跑行为测试；不把优化后仍存在同名函数当成必须结果。若编译器把函数内联，结构会变，行为测试应保持同样结论。更进一步可在宿主开启 ``-fsanitize=undefined`` 增加运行时检查，但它不会自动认识 4095 的业务含义。

资料及边界
----------------------------------------------------------------

- `GNU binutils：nm <https://sourceware.org/binutils/docs/binutils/nm.html>`_、`addr2line <https://sourceware.org/binutils/docs/binutils/addr2line.html>`_；`GCC：Instrumentation Options <https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html>`_。
- 日志仅来自本例可控的主机回归；调试固件还要对应构建版本、目标配置、链接脚本和可复现的设备输入。
