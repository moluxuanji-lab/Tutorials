作用域、链接与头文件
========================================================================

.. meta::
   :summary: 把采样统计拆成头文件、实现和调用方，跟踪名字的作用域、链接以及对象的存储期。
   :group: 数据和模块

一个头文件可以被多个源文件包含。若把对象定义写进头文件，每个翻译单元都会看到这一定义；最终是多个对象还是出现链接错误，取决于该名字的链接属性。通常在头文件声明，由一个源文件提供定义。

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

检查符号和独立计数器
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``sample_count_abi``、``sample_count_add``、``sample_count_read`` 都由头文件向调用方声明。``count`` 在 ``sample_count.c`` 中具有内部链接，并未向调用方声明。下面先检查原模块对外可见的已定义符号，再把两个计数器各自保存的状态放到调用方。新程序保存为 ``counter_objects.c``。

.. code-block:: c

   #include <stdio.h>

   struct counter {
       unsigned value;
   };

   static void counter_add(struct counter *state)
   {
       ++state->value;
   }

   int main(void)
   {
       struct counter first = {0u};
       struct counter second = {0u};

       counter_add(&first);
       counter_add(&first);
       counter_add(&second);
       if (first.value != 2u || second.value != 1u) return 1;
       printf("first=%u second=%u\n", first.value, second.value);
       return 0;
   }

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -fno-common -c sample_count.c -o sample_count.o &&
   nm -g --defined-only sample_count.o | awk '{ print $NF }'
   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror counter_objects.c -o counter_objects &&
   ./counter_objects

预期输出：

.. code-block:: text

   sample_count_abi
   sample_count_add
   sample_count_read
   first=2 second=1

调用同一个 ``counter_add``，传入不同的 ``struct counter`` 对象，不需要复制全局变量。这里只在一个线程里调用。
