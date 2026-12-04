数组、字符串与生命周期
========================================================================

.. meta::
   :summary: 把定长字段转成 C 字符串，区分数组容量、有效长度与缓冲区的存储期。
   :group: 语言基础

C 字符串以空字符结尾，字符数组则不一定。例中的通道名有 A、B 两个字符，但没有终止符；转成字符串时，既要预留终止符的位置，也要保证结果仍在有效的存储期内。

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

适用范围
--------

本例是主机上的内存实验，无硬件或字符编码转换。

四字符标签的容量边界
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

最少需要 5 字节：4 个字符加 1 个终止符。保留 ``label.c`` 的头文件和 ``copy_label``，替换 ``main``。两个失败用例分别验证长度不足与内容非法，不能只看返回值，还要检查目标缓冲区是否保持原样。

.. code-block:: c

   int main(void)
   {
       const char raw[] = {'A', 'I', 'N', '0'};
       const char with_zero[] = {'A', '\0', 'N', '0'};
       char label[5] = "old";

       if (!copy_label(label, sizeof label, raw, sizeof raw) ||
           strcmp(label, "AIN0") != 0) {
           return 1;
       }
       printf("capacity=%zu text=%s\n", sizeof label, label);

       if (copy_label(label, sizeof label - 1u, raw, sizeof raw) ||
           strcmp(label, "AIN0") != 0) {
           return 1;
       }
       puts("capacity=4 rejected; previous label kept");

       if (copy_label(label, sizeof label, with_zero, sizeof with_zero) ||
           strcmp(label, "AIN0") != 0) {
           return 1;
       }
       puts("embedded NUL rejected; previous label kept");
       return 0;
   }

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror label.c -o label && ./label

预期输出：

.. code-block:: text

   capacity=5 text=AIN0
   capacity=4 rejected; previous label kept
   embedded NUL rejected; previous label kept

标签最后的字符 ``'0'`` 不是零字节 ``'\0'``。
