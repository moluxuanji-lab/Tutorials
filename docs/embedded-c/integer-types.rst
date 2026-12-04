整数类型、范围与转换
====================

.. meta::
   :summary: 区分运算和转换的边界，在转换前检查输入范围。
   :group: 入门

在嵌入式项目里，从通信数据或配置文件读出的数值，常常要转换成更窄的类型。
先确定目标范围，再决定接受、拒绝还是截断。强制转换只是请求转换，不是范围检查。

认识整数类型
------------

不要从类型名推断同样的位宽。例如，C11 不要求所有平台的 ``int`` 都是 32 位。
``<limits.h>`` 提供类型的取值范围；``sizeof`` 以 C 的字节计数，而一个字节的
位数由 ``CHAR_BIT`` 表示。``<stdint.h>`` 的 ``uint16_t`` 表示恰好 16 位且没有
填充位的无符号类型。只有实现提供相应类型时才能使用它；本例要求有该类型以及
``UINT16_MAX``。如果只要求至少 16 位，可另选 ``uint_least16_t``，不要把它当成
协议字段的精确宽度。

运算与转换不是一回事
--------------------

* 无符号算术按结果类型的模数计算。例如，两个 ``unsigned int`` 相加时，结果
  超出该类型范围便按模归约；但窄类型的操作数可能先经整数提升变成 ``int``，
  不要从变量声明直接推断中间表达式的类型。
* C11 中，有符号算术的数学结果不能用结果类型表示，会产生未定义行为。相反，
  **把一个整数转换到无法表示它的有符号类型**，结果由实现定义，或引发由实现定义
  的信号。不能把这两件事当成同一种「溢出」。
* 转换到无符号整数类型时，若原值不能表示，结果按目标类型的最大值加一取模。
  因此，直接转窄并不能保留「这个输入不合法」的信息。

最小实验
--------

保存为 ``ch2.c``：

.. code-block:: c

   #include <stdio.h>
   #include <stdint.h>

   int main(void)
   {
       long raw_mv = 70000L;
       uint16_t mv = 0;

       if (raw_mv >= 0L && (unsigned long)raw_mv <= UINT16_MAX) {
           mv = (uint16_t)raw_mv;
           printf("in range: %u\n", (unsigned int)mv);
       } else {
           printf("out of range\n");
       }
       return 0;
   }

先检查 ``raw_mv >= 0L``，再对非负值做上界比较；负值不会先被转成无符号数。
本例先判断再转换，比依赖转换后的值来推测原值更直接。``%u`` 需要
``unsigned int``，打印处的显式转换保证参数类型匹配。

Linux 在源文件目录里编译成功后运行：

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic ch2.c -o ch2 && ./ch2

练习与验收
----------

默认输入 ``70000L`` 输出 ``out of range``。改成 ``65535L`` 应输出
``in range: 65535``；改成 ``-1L`` 仍应输出 ``out of range``。
解释为什么 ``-1L`` 如果直接转成 ``unsigned long`` 会变成 ``ULONG_MAX``，
以及为什么本例不需要先做该转换就能拒绝负值。默认与两个变体均在
Debian x86-64 / GCC 14.2.0 上实际编译运行，未验证 Windows 或实板。

验证转换边界
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

保存为 ``range_practice.c``。依次用题目给出的三个输入检查转换；最后单独观察 ``-1L`` 的无符号转换，不把转换结果拿来判断原值是否为负。

.. code-block:: c

   #include <limits.h>
   #include <stdint.h>
   #include <stdio.h>

   int main(void)
   {
       const long inputs[] = {70000L, 65535L, -1L};

       for (size_t i = 0; i < sizeof inputs / sizeof inputs[0]; ++i) {
           const long raw = inputs[i];
           if (raw >= 0L && (unsigned long)raw <= UINT16_MAX) {
               const uint16_t mv = (uint16_t)raw;
               printf("%ld -> in range: %u\n", raw, (unsigned)mv);
           } else {
               printf("%ld -> out of range\n", raw);
           }
       }

       if ((unsigned long)-1L != ULONG_MAX) {
           return 1;
       }
       puts("-1L converted to ULONG_MAX");
       return 0;
   }

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror range_practice.c -o range_practice && ./range_practice

预期输出：

.. code-block:: text

   70000 -> out of range
   65535 -> in range: 65535
   -1 -> out of range
   -1L converted to ULONG_MAX

转成无符号类型按 ``ULONG_MAX + 1`` 的数学意义取模；``-1L`` 对应最大值。范围检查里的 ``raw >= 0L`` 为假时，``&&`` 右边不会求值，因此无需转换就能拒绝负数。
