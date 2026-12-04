结构体、联合体与对齐
========================================================================

.. meta::
   :summary: 用结构体和带标签的联合体表示两种采样记录，再把记录显式编码成三个字节。
   :group: 数据和模块

一条日志有时记毫伏，有时记通道编号。可以让内存中的记录表达两种含义，但写到文件里的记录必须有固定格式；两件事不一定用同一种布局。

本章将学习：

* 区分结构体的内存布局和明确约定的文件格式。
* 用标签选择联合体中的成员，把记录逐字节编码。

内存布局不是文件格式
------------------------------------------------------------------

``struct`` 的普通成员按声明顺序排列，编译器可按目标平台的对齐要求在成员之间或末尾留填充。``sizeof`` 包含填充，``_Alignof(类型)`` 给出类型的对齐要求，``offsetof`` 能查询普通成员距起点的字节数。两个成员的偏移或总大小，不要凭主机结果推断到 MCU。

``union`` 的成员共享存储，其大小足以容纳最大的成员，还可能包含填充。单看这片内存无法知道它代表哪项数据：在联合体外另存一个标签，写入与读取端都按标签选择成员。不要用联合体读另一个成员来猜协议的字节序。

即使同一款芯片，编译选项或 ABI（应用二进制接口）的改变也可能改变布局。把整个结构体按 ``sizeof`` 写出去会把布局、填充和字节序一起写进文件。这里改成明文约定：第 0 字节为记录类型，第 1、2 字节分别为数值的高、低八位。

实验：同一种文件格式，两种记录
------------------------------------------------------------------

为了把 C 字节直接当作协议的八位组，本例选用提供 ``uint8_t`` 和 ``uint16_t`` 的平台。输出数组至少有 3 个元素，调用者保证两个指针有效。``switch`` 遇到未知类型时提前返回，输出数组保持原样。

保存为 ``records.c``：

.. code-block:: c

   #include <assert.h>
   #include <stdbool.h>
   #include <stddef.h>
   #include <stdint.h>
   #include <stdio.h>

   enum kind { MILLIVOLTS = 1, CHANNEL = 2 };

   struct record {
       enum kind tag;
       union {
           uint16_t mv;
           uint8_t channel;
       } data;
   };

   static bool encode(const struct record *r, uint8_t out[static 3])
   {
       unsigned long value;
       switch (r->tag) {
       case MILLIVOLTS: value = r->data.mv; break;
       case CHANNEL:    value = r->data.channel; break;
       default:         return false;
       }
       out[0] = (uint8_t)r->tag;
       out[1] = (uint8_t)(value >> 8);
       out[2] = (uint8_t)(value & 0xffUL);
       return true;
   }

   int main(void)
   {
       const struct record samples[] = {
           {.tag = MILLIVOLTS, .data.mv = 0x3456u},
           {.tag = CHANNEL, .data.channel = 7u}
       };
       uint8_t out[3] = {0};
       printf("native: size=%zu align=%zu payload-offset=%zu\n",
              sizeof(struct record), _Alignof(struct record), offsetof(struct record, data));
       for (size_t i = 0; i < sizeof samples / sizeof samples[0]; ++i) {
           if (!encode(&samples[i], out)) return 1;
           printf("wire: %02X %02X %02X\n", (unsigned)out[0],
                  (unsigned)out[1], (unsigned)out[2]);
       }
       const struct record unknown = {.tag = (enum kind)0, .data.mv = 0};
       bool ok = encode(&unknown, out);
       assert(!ok && out[0] == 2 && out[1] == 0 && out[2] == 7);
       puts("unknown: rejected; previous bytes kept");
       return 0;
   }

复现与验收
------------------------------------------------------------------

在这几个文件所在的目录执行（Linux shell）：

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror records.c -o records
   ./records

预期标准输出；在 x86-64 Linux 的 GCC 14.2.0 上逐行核对通过：

.. code-block:: text

   native: size=8 align=4 payload-offset=4
   wire: 01 34 56
   wire: 02 00 07
   unknown: rejected; previous bytes kept

首行是这台主机的观测值，不是通用验收条件；后两条字节序列和未知标签处理才是外部格式的要求。``0x3456`` 的高、低位不同，能揭露把两个字节写反的错误。

练习：把毫伏记录换成 ``0x0000`` 和 ``0xffff``，后两字节应分别是 ``00 00`` 和 ``FF FF``；保留 ``0x3456`` 这一组，不能只用前两组判断字节序。

资料与适用范围
------------------------------------------------------------------

- 目录参照：`菜鸟教程：结构体 <https://www.runoob.com/cprogramming/c-structures.html>`_、`共用体 <https://www.runoob.com/cprogramming/c-unions.html>`_。
- 语言定义：`WG14 C11 草案 N1570 <https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf>`_，§6.2.8、§6.5.3.4、§6.7.2.1、§7.19、§7.20.1.1。
- 实现边界：`GCC 的结构体、联合体、枚举与位域说明 <https://gcc.gnu.org/onlinedocs/gcc/Structures-unions-enumerations-and-bit-fields-implementation.html>`_。只验证了主机内存和输出，不宣称测试了目标 ABI。
