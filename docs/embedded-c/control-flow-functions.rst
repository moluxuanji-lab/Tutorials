控制流与函数
============

.. meta::
   :summary: 用一个有原型的求和函数，读清 for 的执行顺序和返回值边界。
   :group: 入门

把重复的步骤写成循环，把需要复用的逻辑放进函数。先看这段代码的接口：
``unsigned sum_first(unsigned count);`` 是带参数类型的函数声明，即函数原型。
调用点可以据此检查参数、知道返回值类型；函数定义给出真正执行的代码。

本章将学习：

* 看懂循环如何更新状态，以及分支和返回如何结束当前路径。
* 用边界输入核对短路条件、返回值和函数的职责。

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

本章示例在 Debian x86-64 / GCC 14.2.0 上实际编译运行，未验证 Windows 或实板。

参考资料
--------

`WG14 N1570：C11 公开草案 <https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf>`_（6.2.5 第 9 段、6.5 第 5 段、6.7.6.3、6.8.5.3、6.8.6.4、6.9.1）。
