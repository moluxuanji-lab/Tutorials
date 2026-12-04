指针、空指针与对象生命周期
==========================

.. meta::
   :summary: 通过指针交换两个有效对象，同时明确空指针检查的边界。
   :group: 入门

对象有类型，也有存活时间。``&x`` 取对象 ``x`` 的地址；``long *`` 表示指向
``long`` 的指针类型。在指针确实指向活着的、可访问的 ``long`` 对象时，
可以用 ``*p`` 读取它；对象可写时也可经 ``*p`` 修改它。

C 函数参数按值传递。调用 ``swap_long(&x, &y)`` 时，传的是两份指针值。
把函数内的指针变量重新赋值并不会修改调用方变量；通过这些指针写对象，
才会改变调用方看到的 ``x``、``y`` 值。

最小实验
--------

保存为 ``ch5.c``：

.. code-block:: c

   #include <stdio.h>
   #include <stddef.h>

   void swap_long(long *a, long *b)
   {
       if (a == NULL || b == NULL) {
           return;
       }
       long tmp = *a;
       *a = *b;
       *b = tmp;
   }

   int main(void)
   {
       long x = 9L;
       long y = 21L;

       swap_long(&x, &y);
       printf("x=%ld y=%ld\n", x, y);

       swap_long(&x, NULL);
       printf("x=%ld y=%ld\n", x, y);
       return 0;
   }

Linux 在源文件目录里编译成功后运行：

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic ch5.c -o ch5 && ./ch5

先保存旧的 ``*a``，再写两个对象，避免写第一项时丢失原值。第一次调用中，两个
地址都来自仍在生命周期内的局部对象。第二次刻意传入 ``NULL``，函数在任何
解引用之前返回。打印时 ``%ld`` 与两个 ``long`` 实参匹配。

空指针与对象生命周期
------------------------

空指针不指向任何对象，不能解引用。检查 ``NULL`` 只能识别空指针，不能证明
一个指针指向仍存活的正确对象。按 C11，指向某对象（或其尾后一位）的指针值在
该对象生命周期结束时变为不确定值。不要再读出该值做 ``NULL`` 检查，也不要
把「非空」当成「可以解引用」。本课不构造或运行悬空指针反例。

练习与验收
----------

.. code-block:: text

   x=21 y=9
   x=21 y=9

第一行证明交换确实更新了调用方的对象，第二行证明传入 ``NULL`` 时没有改变
有效对象。解释为什么第二次仍是同样的值，并指出 ``NULL`` 检查无法代替
调用方维护对象生命周期。本章示例在 Debian x86-64 / GCC 14.2.0 上实际编译运行，
未验证 Windows 或实板。

验证交换和两个空指针分支
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

保留 ``ch5.c`` 的头文件和 ``swap_long``，把原来的 ``main`` 换成下面这段。分别验证左、右实参为空时，都不会改动有效对象。

.. code-block:: c

   int main(void)
   {
       long x = 9L;
       long y = 21L;

       swap_long(&x, &y);
       if (x != 21L || y != 9L) return 1;
       printf("swap: x=%ld y=%ld\n", x, y);

       swap_long(&x, NULL);
       if (x != 21L || y != 9L) return 1;
       puts("right NULL: unchanged");

       swap_long(NULL, &y);
       if (x != 21L || y != 9L) return 1;
       puts("left NULL: unchanged");
       return 0;
   }

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror ch5.c -o ch5 && ./ch5

预期输出：

.. code-block:: text

   swap: x=21 y=9
   right NULL: unchanged
   left NULL: unchanged

有空实参就直接返回，没有解引用。这里的 ``&x`` 和 ``&y`` 指向仍活着的对象；不能把悬空指针当成探测用例。
