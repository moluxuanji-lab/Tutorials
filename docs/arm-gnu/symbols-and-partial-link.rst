两个目标文件怎么接上：声明、符号和重定位
====================================================================

.. meta::
   :group: 构建基础
   :summary: 用两个独立翻译单元查出谁引用、谁定义，再做一次部分链接，把“模块接得上”和“有可启动固件”分开验收。

报告模块调用了另一个模块的编号函数。每个 ``.c`` 都能编译，为什么最终构建有时还提示缺符号？这个实验把“编译器见过声明”“目标文件包含实现”“链接器能把两者接上”拆开观察。只生成中间对象，不构造启动镜像。

本章将学习：

* 用符号表分辨哪个对象定义符号、哪个对象引用它。
* 观察部分链接消除了哪些外部引用，还有哪些重定位需要后续完成。

让编译器检查同一份接口
----------------------------------------

在空目录保存下面三个文件。两个源文件都包含同一个头文件，调用方和实现方因此能在编译时分别按同一个原型检查；链接器一般按符号名匹配，并不会替 C 编译器检查整个函数原型。

.. code-block:: c

   /* labels.h */
   #ifndef LABELS_H
   #define LABELS_H

   unsigned bucket_index(unsigned sample);
   unsigned report_code(unsigned sample);

   #endif

.. code-block:: c

   /* bucket.c */
   #include "labels.h"

   unsigned bucket_index(unsigned sample)
   {
       return sample & 7u;
   }

.. code-block:: c

   /* report.c */
   #include "labels.h"

   unsigned report_code(unsigned sample)
   {
       return 100u + bucket_index(sample);
   }

分别编译，找引用和定义
----------------------------------------

.. code-block:: bash

   mkdir -p build
   export LC_ALL=C
   cc_m4() {
       arm-none-eabi-gcc -std=c11 -mcpu=cortex-m4 -mthumb -ffreestanding \
           -Wall -Wextra -Wpedantic -Werror -O2 -fno-lto "$@"
   }
   cc_m4 -c report.c -o build/report.o
   cc_m4 -c bucket.c -o build/bucket.o
   arm-none-eabi-nm -u build/report.o
   arm-none-eabi-nm -g --defined-only build/bucket.o
   arm-none-eabi-readelf -rW build/report.o

这里保留 ``-O2`` 优化，单独关闭链接时优化（LTO），便于观察两个模块的边界。调用方有 ``U bucket_index``；提供方有 ``T bucket_index``，表示本例的定义位于代码节。调用方的重定位表还有一项指向 ``bucket_index``：机器指令中的调用目标要等后续链接确定。它不是第三个函数，也不是“编译失败”。本例在所测工具链上显示 ``R_ARM_THM_CALL``；不要把这个重定位名当成所有 Arm 函数调用的固定结果。

做一个故意不完整的组合，再补齐
----------------------------------------

.. code-block:: bash

   arm-none-eabi-ld -r build/report.o -o build/only-report.o
   arm-none-eabi-nm -u build/only-report.o

   arm-none-eabi-ld -r build/report.o build/bucket.o -o build/labels.o
   arm-none-eabi-nm -u build/labels.o
   arm-none-eabi-nm -g --defined-only build/labels.o
   arm-none-eabi-readelf -h build/labels.o | grep 'Type:'
   arm-none-eabi-readelf -rW build/labels.o

第一次 ``ld -r`` 也能成功退出，因此单看退出码会误判；``nm -u`` 仍列出编号函数。第二次同时给出提供方后，``nm -u`` 没有输出，已定义的列表则同时含有 ``bucket_index`` 和 ``report_code``。但 ELF 类型仍是 ``REL``，不是可执行文件。部分链接可以保留重定位：**引用已有定义，不代表最终地址已经决定**。这个区别是排查“所有 C 文件都编过”的关键。

在宿主机另测函数逻辑
----------------------------------------

若还想确认编号行为，用电脑本机的 C 编译器重新从源码生成测试程序；不要让宿主机链接前面的 Arm 对象。保存第四个文件：

.. code-block:: c

   /* check.c */
   #include <limits.h>
   #include "labels.h"

   int main(void)
   {
       if (report_code(0u) != 100u || report_code(7u) != 107u) {
           return 1;
       }
       if (report_code(8u) != 100u || report_code(UINT_MAX) != 107u) {
           return 1;
       }
       return 0;
   }

.. code-block:: bash

   cc -std=c11 -Wall -Wextra -Wpedantic -Werror bucket.c report.c check.c -o build/check-host
   ./build/check-host && echo '宿主逻辑检查通过'

本章实测运行了这个宿主程序，并用 Arm GCC 14.2.1 / GNU Binutils 2.44 检查了上述目标文件。前者验证四个值，后者验证这组符号能在 Arm 对象间匹配。两者都没有验证复位入口、链接地址、栈或任何板上行为，不能作为烧录或实板通过的依据。

练习与核对
----------------------------------------

只看 ``build/only-report.o`` 和 ``build/labels.o``，分别写下：还有哪些未定义符号、ELF 类型是什么、能否当作可执行镜像。前两个问题用命令输出回答，最后一个用“部分链接”的含义解释。

- `GNU nm：符号字母和筛选选项 <https://sourceware.org/binutils/docs/binutils/nm.html>`_；`GNU readelf 2.44 <https://sourceware.org/binutils/docs-2.44/binutils/readelf.html>`_。
- `GNU ld 2.44：-r / --relocatable <https://sourceware.org/binutils/docs-2.44/ld/Options.html>`_；`Arm 官方 ELF32 ABI：重定位类型 <https://github.com/ARM-software/abi-aa/blob/main/aaelf32/aaelf32.rst>`_。
- `WG14 草案 N1570：6.2.2 标识符的链接、6.2.7 兼容类型 <https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf>`_。
