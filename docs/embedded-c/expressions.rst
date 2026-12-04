表达式、优先级与短路求值
========================

.. meta::
   :summary: 用短路保护除法，并区分表达式分组与运行时求值顺序。
   :group: 入门

优先级与结合性决定表达式怎样分组，并不一般性地规定先计算哪边。
例如，``a + b * c`` 按 ``a + (b * c)`` 分组，这并不保证先读取 ``a``。
同样，函数调用前会完成实参求值，但 C11 不保证多个实参之间是从左到右求值的。

逻辑与的明确保证
----------------

``&&`` 是有明确规则的情形：先求左操作数。如果左操作数为零，整个结果为
``0``，右边不求值；否则才求右边，最终结果一律是 ``int`` 类型的 ``0`` 或
``1``。这叫短路求值。不要把这一保证套用到按位与 ``&`` 或普通算术运算。

下面的条件按优先级分成 ``(denominator != 0u) && ((72u / denominator) > 5u)``。
分组来自优先级，非零检查一定先完成、零除数时不做除法，才来自 ``&&`` 的
求值规则。如果除法真的以零为除数执行，C11 将其定义为未定义行为；
示例没有执行该操作。

最小实验
--------

保存为 ``ch3.c``：

.. code-block:: c

   #include <stdio.h>

   int main(void)
   {
       unsigned denominator = 0u;

       if (denominator != 0u && 72u / denominator > 5u) {
           puts("above");
       } else {
           puts("skip");
       }
       return 0;
   }

Linux 在源文件目录里编译成功后运行：

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic ch3.c -o ch3 && ./ch3

练习与验收
----------

* 默认 ``0u`` 输出 ``skip``，此时除法没有执行。
* 改为 ``8u`` 输出 ``above``，此时整数商等于 9。
* 改为 ``16u`` 输出 ``skip``。此时确实做了除法，整数商等于 4，比较为假。

输入 ``0u`` 和 ``16u`` 时，输出相同，但走过的求值路径不同。用这一区别解释
为什么不能只看程序输出就断定右操作数是否执行。三个输入均在
Debian x86-64 / GCC 14.2.0 上实际编译运行，未验证 Windows 或实板。

记录右操作数是否运行
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

保存为 ``short_circuit_practice.c``。把除法放进 ``divide_above``，进入函数时递增计数。这里仍然由左侧的非零检查保护除法。

.. code-block:: c

   #include <stdbool.h>
   #include <stdio.h>

   static bool divide_above(unsigned denominator, unsigned *calls)
   {
       ++*calls;
       return 72u / denominator > 5u;
   }

   int main(void)
   {
       const unsigned inputs[] = {0u, 8u, 16u};

       for (size_t i = 0; i < sizeof inputs / sizeof inputs[0]; ++i) {
           const unsigned denominator = inputs[i];
           unsigned calls = 0u;
           const bool above = denominator != 0u && divide_above(denominator, &calls);

           printf("%u: %s; division calls=%u\n",
                  denominator, above ? "above" : "skip", calls);
       }
       return 0;
   }

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror short_circuit_practice.c -o short_circuit_practice && ./short_circuit_practice

预期输出：

.. code-block:: text

   0: skip; division calls=0
   8: above; division calls=1
   16: skip; division calls=1

两个 ``skip`` 意义不同：0 没有做除法；16 做了除法，只是整数商 4 没有超过 5。
