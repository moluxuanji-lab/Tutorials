位运算：掩码、取位与改位
========================================================================

.. meta::
   :summary: 在一个普通内存值中更新三位字段，校验范围并证明相邻位不变。
   :group: 语言基础

日志格式给采样档位留了三位（第 4 至第 6 位，最低位算第 0 位）。旧值里其他标志已经有人使用，不能顺手清零。只用 ``|`` 写新值又不够：原字段里已有的 1 无法被它清掉。

本章将学习：

* 用掩码读取和修改指定字段，而不碰相邻标志位。
* 判断整数提升和位移边界，用输出验证非法参数。

先在纸上圈出会变的位
------------------------------------------------------------------

``&`` 只保留双方都为 1 的位；``|`` 合并位；``^`` 标出不同的位；``~`` 先对操作数做整数提升，再对提升后的值逐位取反；结果也是提升后的类型。它们不同于 ``&&``、``||``、``!`` 这类得到真假值的运算符。掩码 ``0x07`` 有连续三个 1，向左移四位得到 ``0x70``，覆盖位 4、5、6。

读字段时先右移，再与 ``0x07`` 相与。写字段分两步：把旧值与掩码的反码相与，清出这三位；把检查过的新值移到位 4，再用或运算放回。用 ``(旧值 ^ 新值) & ~掩码`` 可以检查是否误改了字段以外的任何位。

移位前先做整数提升，尤其不要以为 ``uint8_t`` 参与运算时一定仍是八位无符号类型。在 C11 中，移位计数为负或达到提升后左操作数的位宽都会产生未定义行为；负的有符号数右移的结果由实现定义。这里用至少 32 位的 ``unsigned long`` 作移位左操作数，并在运行时检查可变位号。

实验：更新档位，再单独读取最高位
------------------------------------------------------------------

本例模拟一份 32 位格式的日志值，只改 RAM 普通整数，不读写硬件。为了让 16 位 ``int`` 的实现也能表示常量，掩码和移位底数带 ``UL`` 后缀。例子要求平台提供 ``uint32_t``。

保存为 ``fields.c``：

.. code-block:: c

   #include <assert.h>
   #include <stdbool.h>
   #include <stdint.h>
   #include <stdio.h>

   #define MODE_SHIFT 4u
   #define MODE_MASK (0x07UL << MODE_SHIFT)

   static unsigned read_mode(uint32_t word)
   {
       return (unsigned)(((unsigned long)word >> MODE_SHIFT) & 0x07UL);
   }

   static bool set_mode(uint32_t *word, unsigned mode)
   {
       if (word == NULL || mode > 7u) return false;
       unsigned long bits = (unsigned long)*word;
       *word = (uint32_t)((bits & ~MODE_MASK) | ((unsigned long)mode << MODE_SHIFT));
       return true;
   }

   static bool read_flag(uint32_t word, unsigned pos, bool *value)
   {
       if (value == NULL || pos >= 32u) return false;
       *value = (((unsigned long)word >> pos) & 1UL) != 0;
       return true;
   }

   int main(void)
   {
       const uint32_t before = (uint32_t)0x800000BDUL;
       uint32_t word = before;
       if (!set_mode(&word, 2u)) return 1;
       unsigned long changed = (unsigned long)before ^ (unsigned long)word;
       assert((changed & ~MODE_MASK) == 0);
       printf("mode %u -> %u; word=%08lX\n", read_mode(before), read_mode(word),
              (unsigned long)word);

       uint32_t saved = word;
       bool accepted = set_mode(&word, 8u);
       assert(!accepted && word == saved);
       bool top = false;
       if (!read_flag(word, 31u, &top)) return 1;
       bool bad_pos = read_flag(word, 32u, &top);
       assert(!bad_pos && top);
       printf("mode8=%d; bit31=%d; position32=%d\n", accepted, top, bad_pos);
       return 0;
   }

复现与验收
------------------------------------------------------------------

在这几个文件所在的目录执行（Linux shell）：

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror fields.c -o fields
   ./fields

预期标准输出；在 x86-64 Linux 的 GCC 14.2.0 上逐行核对通过：

.. code-block:: text

   mode 3 -> 2; word=800000AD
   mode8=0; bit31=1; position32=0

初值低字节 ``BD`` 的三位档位是 ``011``；改成 ``010`` 后低字节成为 ``AD``。随后的非法档位被拒绝，整个值保持不变。位号 32 即使在 ``unsigned long`` 大于 32 位的主机上，也被拒绝，因为日志格式只定义了 32 位。

练习：在合法档位 0–7 上逐一验证“写入后读回原值、字段外各位不变”两个条件。位号的边界是 31 与 32，档位的边界是 7 与 8；这两组数字测的不是同一个约束。

资料与适用范围
------------------------------------------------------------------

- 目录参照：`菜鸟教程：C 运算符 <https://www.runoob.com/cprogramming/c-operators.html>`_ 的位运算部分。
- 语言定义：`WG14 C11 草案 N1570 <https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf>`_，§5.2.4.2.1、§6.3.1.1、§6.5.3.3 第 4 段、§6.5.7、§6.5.10–6.5.12。
- 实现与标准的区别：`GCC 整数行为说明 <https://gcc.gnu.org/onlinedocs/gcc/Integers-implementation.html>`_。这里只验证数据变换，不将普通变量读改写等同于外设寄存器操作。
