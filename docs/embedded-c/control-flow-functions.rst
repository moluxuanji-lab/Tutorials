控制流与函数
============

.. meta::
   :summary: 用一个有原型的求和函数，读清 for 的执行顺序和返回值边界。
   :group: 入门

把重复的步骤写成循环，把需要复用的逻辑放进函数。先看这段代码的接口：
``unsigned sum_first(unsigned count);`` 是带参数类型的函数声明，即函数原型。
调用点可以据此检查参数、知道返回值类型；函数定义给出真正执行的代码。

读懂 for 与 return
------------------

``for (unsigned i = 0u; i < count; ++i)`` 只做一次初始化，每轮进入前检查条件，
执行循环体后才更新 ``i``。这里 ``i`` 的作用域包括循环条件、更新部分和
循环体，循环结束后不能再使用这个名字。``return total;`` 结束本次函数调用，
把结果交回调用方。

最小实验
--------

保存为 ``ch4.c``：

.. code-block:: c

   #include <stdio.h>

   unsigned sum_first(unsigned count);

   int main(void)
   {
       printf("%u\n", sum_first(0u));
       printf("%u\n", sum_first(1u));
       printf("%u\n", sum_first(5u));
       return 0;
   }

   unsigned sum_first(unsigned count)
   {
       unsigned total = 0u;
       for (unsigned i = 0u; i < count; ++i) {
           total += i;
       }
       return total;
   }

Linux 在源文件目录里编译成功后运行：

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic ch4.c -o ch4 && ./ch4

练习与验收
----------

三个调用依次输出：

.. code-block:: text

   0
   0
   10

``count`` 为 0 时不进循环；为 1 时只加 0；为 5 时加 0、1、2、3、4。
手推三次循环次数，再对照输出。这个练习只保证这组小输入的数学结果。
这里累加使用 ``unsigned``，超过结果类型范围时按模归约，并不会自动报告
「数学和已变小」。如果换成有符号累加器，且数学结果超出了该有符号类型的范围，
则是未定义行为，不能拿它来演示回绕。

记录循环次数
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

保存为 ``loop_practice.c``。在每次进入循环体时更新 ``steps``，把手推的次数变成能观察的输出。最后一行只用无符号运算演示回绕。

.. code-block:: c

   #include <limits.h>
   #include <stdio.h>

   static unsigned sum_first(unsigned count, unsigned *steps)
   {
       unsigned sum = 0u;
       *steps = 0u;
       for (unsigned i = 0u; i < count; ++i) {
           sum += i;
           ++*steps;
       }
       return sum;
   }

   int main(void)
   {
       const unsigned counts[] = {0u, 1u, 5u};
       for (size_t i = 0; i < sizeof counts / sizeof counts[0]; ++i) {
           unsigned steps;
           const unsigned sum = sum_first(counts[i], &steps);
           printf("count=%u steps=%u sum=%u\n", counts[i], steps, sum);
       }
       printf("UINT_MAX + 1u = %u\n", UINT_MAX + 1u);
       return 0;
   }

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror loop_practice.c -o loop_practice && ./loop_practice

预期输出：

.. code-block:: text

   count=0 steps=0 sum=0
   count=1 steps=1 sum=0
   count=5 steps=5 sum=10
   UINT_MAX + 1u = 0

本章示例在 Debian x86-64 / GCC 14.2.0 上实际编译运行，未验证 Windows 或实板。
