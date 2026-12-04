数组、字符串与生命周期
========================================================================

.. meta::
   :summary: 把定长字段转成 C 字符串，区分数组容量、有效长度与缓冲区的存储期。
   :group: 语言基础

一条采样记录附带两个字符的通道名，输入只有字母 A、B，没有结尾的零。直接交给字符串函数，函数从哪里知道该停？本章用同一个短字段说明：数组容量、有效长度、对象还能用多久，是三个不同的问题。

本章将学习：

* 区分数组容量、有效数据长度和字符串终止符。
* 把定长字段安全地放进由调用者提供且容量明确的缓冲区。

先确定边界，再问能不能当字符串
------------------------------------------------------------------

数组的元素连续存放。对当前作用域里的数组对象，``sizeof a / sizeof a[0]`` 得到元素数。作为函数形参的 ``char a[]`` 会调整为指针；在函数里对这个形参取 ``sizeof`` 得到的是指针大小，不是调用者的数组容量。把长度当作独立参数传入。

C 字符串一直到第一个 ``'\0'`` 为止。数组 ``char a[] = "AB"`` 有三个元素；``strlen(a)`` 为 2。单独的两个字符没有终止符，不能按字符串求长。终止符占一个位置，所以两个字符需要至少三个位置才能作为字符串保存。

普通局部数组的存储期随其所在块结束而结束，不要把指向它的指针返回给调用者。字符串字面量有静态存储期，但不允许修改。想取得可修改且返回后可用的内容，让调用者提供缓冲区，而不是借用函数里的临时数组。

实验：定长标签转为调用者的字符串
------------------------------------------------------------------

接口接收可读的 ``n`` 个字符与可写的 ``cap`` 个字符，二者不得重叠。空标签允许，但空指针、容量不足或输入含零都拒绝；失败不改目标。判定 ``n >= cap`` 能给终止符留位置，又不用先算可能溢出的 ``n + 1``。

保存为 ``label.c``：

.. code-block:: c

   #include <assert.h>
   #include <stdbool.h>
   #include <stdio.h>
   #include <string.h>

   static bool copy_label(char *dst, size_t cap, const char *src, size_t n)
   {
       if (dst == NULL || src == NULL || n >= cap || memchr(src, '\0', n) != NULL) {
           return false;
       }
       memcpy(dst, src, n);
       dst[n] = '\0';
       return true;
   }

   int main(void)
   {
       const char raw[] = {'A', 'B'};  /* not a C string */
       const char with_zero[] = {'A', '\0', 'B'};
       char label[3] = "?";
       bool copied = copy_label(label, sizeof label, raw, sizeof raw);
       assert(copied && strcmp(label, "AB") == 0);
       printf("label=%s; bytes=%zu; text=%zu\n", label, sizeof label, strlen(label));

       bool short_ok = copy_label(label, 2, raw, sizeof raw);
       bool zero_ok = copy_label(label, sizeof label, with_zero, 2);
       assert(!short_ok && !zero_ok && strcmp(label, "AB") == 0);
       printf("short=%d; embedded-zero=%d; kept=%s\n", short_ok, zero_ok, label);

       bool empty_ok = copy_label(label, 1, raw, 0);
       assert(empty_ok && label[0] == '\0');
       printf("empty=%d; text=%zu\n", empty_ok, strlen(label));
       return 0;
   }

复现与验收
------------------------------------------------------------------

在这几个文件所在的目录执行（Linux shell）：

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror label.c -o label
   ./label

预期标准输出；在 x86-64 Linux 的 GCC 14.2.0 上逐行核对通过：

.. code-block:: text

   label=AB; bytes=3; text=2
   short=0; embedded-zero=0; kept=AB
   empty=1; text=0

为什么测试用 ``with_zero`` 的前两个字节？这时目标有三个位置，足够放两个字符和终止符，因此失败测试的是内嵌零，而不是容量不足。

练习：如果通道名长度变为四个字符，调用者最少需要多少容量？用同样的三种边界验收：刚好容纳、少一个位置、内嵌零。对于二进制标签，不要套用这条拒绝内嵌零的业务规则，继续以指针和长度表示。

资料与适用范围
------------------------------------------------------------------

- 目录参照：`菜鸟教程：数组 <https://www.runoob.com/cprogramming/c-arrays.html>`_、`字符串 <https://www.runoob.com/cprogramming/c-strings.html>`_。
- 语言定义：`WG14 C11 草案 N1570 <https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf>`_，§6.2.4、§6.4.5、§6.7.6.3、§7.1.1、§7.24。
- 编译器诊断：`GCC 警告选项 <https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html>`_ 中的 ``-Wsizeof-array-argument``。本例是主机上的内存实验，无硬件或字符编码转换。
