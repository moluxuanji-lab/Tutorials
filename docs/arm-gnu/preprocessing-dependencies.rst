预处理与头文件依赖：改了配置，为什么没重编？
====================================================================

.. meta::
   :group: 构建基础
   :summary: 读预处理结果确认一个配置宏的实际值，再用 GCC 的 .d 文件证明改头文件会触发哪个对象重编。

头文件里明明写着每批 8 条，现场的构建命令却传了另一个值，到底按哪个算？与其在工程里猜，不如直接看这个源文件交给编译器的内容。第二个问题是：改了这个头文件，增量构建会不会漏编？

本章将学习：

* 确认命令行宏和头文件实际交给编译器的内容。
* 用依赖文件追踪头文件改动是否触发对象重编。

这一章在空目录里做。命令使用 Bash、GNU Make 和第 1 章的 ``arm-none-eabi-gcc``；不需要开发板。

准备一个可以被覆盖的配置
----------------------------------------

先创建目录，再按文件名保存下面两个文件。

.. code-block:: bash

   mkdir -p include build

.. code-block:: c

   /* include/report_config.h */
   #ifndef REPORT_CONFIG_H
   #define REPORT_CONFIG_H

   #ifndef REPORT_BATCH
   #define REPORT_BATCH 8u
   #endif

   #if REPORT_BATCH < 1 || REPORT_BATCH > 32
   #error "REPORT_BATCH must be in 1..32"
   #endif

   #endif

.. code-block:: c

   /* batch.c */
   #include "report_config.h"

   unsigned report_batch(void)
   {
       return REPORT_BATCH;
   }

最外层的 ``#ifndef`` 防止同一个头文件在一次翻译中重复展开；里面的 ``#ifndef REPORT_BATCH`` 有另一个目的：只有调用方没给配置值时才选默认值。没有这个条件，命令行定义和头文件定义可能冲突。

用证据判定实际值
----------------------------------------

以下命令在同一 Bash 会话中运行。给这个例子加 ``-P`` 只是为了暂时省掉文件名和行号标记，便于观察；保存定位诊断用的预处理文件时通常保留这些标记。

.. code-block:: bash

   cc_m4() {
       arm-none-eabi-gcc -std=c11 -mcpu=cortex-m4 -mthumb -ffreestanding \
           -Wall -Wextra -Wpedantic -Werror -Iinclude "$@"
   }
   cc_m4 -E -P batch.c -o build/default.i
   cc_m4 -DREPORT_BATCH=16u -E -P batch.c -o build/custom.i
   grep 'return' build/default.i build/custom.i
   cc_m4 -DREPORT_BATCH=16u -dM -E batch.c | grep '^#define REPORT_BATCH '

第一次能看到 ``return 8u;``，第二次是 ``return 16u;``。前两份 ``.i`` 让你看到宏在使用处变成什么；最后一条只查询宏定义表，在这里显示 ``#define REPORT_BATCH 16u``，不生成目标文件。配置超过允许范围时，应当在预处理阶段就失败：

.. code-block:: bash

   if cc_m4 -DREPORT_BATCH=0 -E batch.c -o build/invalid.i; then
       echo '错误：非法值竟通过了' >&2
       exit 1
   else
       echo '预期结果：非法配置被拒绝'
   fi

观察编译器报错是否来自头文件中的 ``#error``，而不是命令未找到或路径错误。

把头文件变化交给 Make
----------------------------------------

.. code-block:: bash

   cc_m4 -MMD -MP -MF build/batch.d -MT build/batch.o \
       -c batch.c -o build/batch.o
   cat build/batch.d

本例生成的依赖关系是：

.. code-block:: text

   build/batch.o: batch.c include/report_config.h
   include/report_config.h:

``-MMD`` 一边编译一边记录非系统头文件依赖；是否属于系统头文件并不是光看引号还是尖括号。``-MF`` 指定写到哪里，``-MT`` 指定冒号左边的目标，``-MP`` 给头文件加一条空规则。空规则不是让编译器忽略丢失的头文件。

把下列内容保存为 ``Makefile``。分号后是 GNU Make 的单行配方，复制时不需要手工输入制表符。

.. code-block:: makefile

   # Makefile
   CC = arm-none-eabi-gcc
   FLAGS = -std=c11 -mcpu=cortex-m4 -mthumb -ffreestanding -Wall -Wextra -Wpedantic -Werror -Iinclude
   build/batch.o: batch.c | build ; $(CC) $(FLAGS) -MMD -MP -MF build/batch.d -MT $@ -c $< -o $@
   build: ; mkdir -p $@
   -include build/batch.d

.. code-block:: bash

   make -n build/batch.o
   make -n -W include/report_config.h build/batch.o

前一步已经生成相同配置的 ``.o``。第一行没有待执行的编译命令；第二行假定这个头文件刚刚变动，会打印重编 ``build/batch.o`` 的命令，但不修改文件。关键是 Makefile 的 ``-include``：光生成 ``.d`` 而构建系统不读取它，头文件依赖不会自动生效。另一方面，单纯改命令行 ``-D`` 的值不等于改了头文件；这份小 Makefile 并没有追踪编译选项，切换配置应使用不同构建目录或明确重建。

练习与核对
----------------------------------------

把覆盖值改为 32，再改为 33。合格的记录应分别是展开得到 32、超限被拒；再用 ``make -n -W`` 找到唯一需要重编的对象。不必修改项目已有文件的时间戳。本例已用 Arm GCC 14.2.1 和 GNU Make 4.4.1 实测，包括上述边界值；本章检查的是预处理、编译和增量构建，并未在板上执行。

- C11 规则：`WG14 草案 N1570，6.10.1、6.10.2、6.10.3、6.10.5 <https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf>`_。
- 选项语义：`GCC 14.2：预处理器选项 <https://gcc.gnu.org/onlinedocs/gcc-14.2.0/gcc/Preprocessor-Options.html>`_；`GNU Make：代替执行的选项 <https://www.gnu.org/software/make/manual/make.html#Instead-of-Execution>`_。
- 入门延伸：`菜鸟教程：C 预处理器 <https://www.runoob.com/cprogramming/c-preprocessors.html>`_。这一章的配置和依赖实验是独立示例。
