作用域、链接与头文件
========================================================================

.. meta::
   :summary: 把采样统计拆成头文件、实现和调用方，跟踪名字的作用域、链接以及对象的存储期。
   :group: 数据和模块

如果在头文件最上面写一个计数器，然后让三个源文件都包含它，得到的是一个计数器，还是三个？答案不取决于头文件放在哪个文件夹，而取决于写进去的是声明还是定义，以及这个名字有什么链接。

本章将学习：

* 从作用域、链接和存储期三个角度读声明。
* 把一个模块拆成头文件、实现和调用方，分别编译并链接。

用三个问题读一条声明
------------------------------------------------------------------

**哪里能写出这个名字？** 作用域描述源码中的可见范围。例如文件作用域从声明处延续到翻译单元结尾；函数里的局部声明通常只有块作用域。翻译单元可理解为一个源文件连同预处理后包含的内容。

**两个声明是否指同一实体？** 文件作用域的 ``static`` 对象名有内部链接；不同翻译单元中同名的这类对象互不相干。普通的对外函数名通常有外部链接。需要共享常量对象时，可在公共头写不带初始化器的 ``extern`` 声明，在一个源文件中给出定义。

**对象的值能保留多久？** 下面的文件内 ``static unsigned count`` 有静态存储期，未显式初始化也从 0 起步。块中的 ``static`` 局部对象同样能跨调用保留值，但名字仍是块作用域；“活得久”不等于“别的文件能见到”。

实验：两个翻译单元共享一个模块
------------------------------------------------------------------

公共头只暴露接口与只读版本号。实现文件也包含自己的头，让编译器核对声明与定义是否兼容。头文件保护符防止同一个翻译单元重复处理头内容；它不能合并不同翻译单元中的定义。

保存为 ``sample_count.h``：

.. code-block:: c

   #ifndef TUTORIAL_SAMPLE_COUNT_H
   #define TUTORIAL_SAMPLE_COUNT_H

   extern const unsigned sample_count_abi;
   void sample_count_add(void);
   unsigned sample_count_read(void);

   #endif

保存为 ``sample_count.c``：

.. code-block:: c

   #include "sample_count.h"

   const unsigned sample_count_abi = 1u;
   static unsigned count;

   void sample_count_add(void)
   {
       ++count;
   }

   unsigned sample_count_read(void)
   {
       return count;
   }

保存为 ``client.c``：

.. code-block:: c

   #include "sample_count.h"
   #include "sample_count.h"   /* same translation unit; intentionally repeated */
   #include <assert.h>
   #include <stdio.h>

   int main(void)
   {
       printf("abi=%u before=%u\n", sample_count_abi, sample_count_read());
       sample_count_add();
       sample_count_add();
       unsigned after = sample_count_read();
       assert(after == 2u);
       printf("after=%u\n", after);
       return 0;
   }

复现与验收
------------------------------------------------------------------

在这几个文件所在的目录执行（Linux shell）：

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -fno-common -c sample_count.c -o sample_count.o
   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -fno-common -c client.c -o client.o
   gcc sample_count.o client.o -o count-demo
   ./count-demo

预期标准输出；在 x86-64 Linux 的 GCC 14.2.0 上逐行核对通过：

.. code-block:: text

   abi=1 before=0
   after=2

前两个命令分别编译，各自产生一个目标文件；链接时才把调用与对应的外部定义接起来。``-fno-common`` 有助于揭露误写在多个翻译单元里的暂定定义；它不会把 ``static`` 对象变成共享对象。

练习：画出 ``client.c`` 可见的三个名字，再标出不能以这个名字访问的 ``count``。如果确实需要两个相互独立的计数器，应该把状态放入由调用者持有的对象并传给接口，而不是复制头文件里的全局变量。本例只有一个调用线程，不声称自增具有并发原子性。

资料与适用范围
------------------------------------------------------------------

- 目录参照：`菜鸟教程：作用域规则 <https://m.runoob.com/cprogramming/c-scope-rules.html>`_、`头文件 <https://www.runoob.com/cprogramming/c-header-files.html>`_。
- 语言定义：`WG14 C11 草案 N1570 <https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf>`_，§6.2.1、§6.2.2、§6.2.4、§6.9.2、§6.10.2。
- 工具说明：`GCC 头文件保护 <https://gcc.gnu.org/onlinedocs/cpp/Once-Only-Headers.html>`_、`GCC 编译阶段选项 <https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html>`_。
