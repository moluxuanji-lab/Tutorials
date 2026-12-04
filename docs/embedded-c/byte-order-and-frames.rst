字节序与定长帧编解码
========================================================================

.. meta::
   :summary: 用独立的线格式保存采样数据，验证长度、版本和类型，失败时不接收半份数据。
   :group: 目标端

第 7 章把带标签的结构体写成 3 字节。本章再补另一端：一个收到字节数组的函数，怎样证明能安全取字段，怎样让调用者区分版本不支持和长度不合适？先约定格式，再写两边代码。

本章将学习：

* 按固定偏移和字节序编解码，不直接传输结构体内存。
* 校验长度、字段和值，明确解码失败时保留什么。

先定义线格式，不传结构体内存
----------------------------------------------------------------

本练习使用一个 10 字节固定帧，字段如下。多字节整数一律用大端，即数值最高有效字节在前；这只是这个**自定义格式**的选择，不取决于 CPU 的字节序。

* 偏移 0：版本，固定 ``0x01``。
* 偏移 1：类型，采样记录固定 ``0x31``。
* 偏移 2–3：负载长度，固定 ``00 06``，不包含 4 字节头。
* 偏移 4–7：无符号 32 位序号。
* 偏移 8–9：无符号 16 位毫伏值。

不把缓冲区强转为结构体指针：普通结构体有布局和对齐要求，任意收到的字节没有这种保证。通过移位和掩码逐字节拼装，移位发生在至少 32 位的无符号 ``unsigned long`` 上，和 ``int`` 是 16 位还是 32 位无关。本例要求精确宽度类型 ``uint8_t``、``uint16_t``、``uint32_t`` 可用。

实验：编码、解码和拒绝坏帧
----------------------------------------------------------------

解码先检查头是否完整，再检查头声明的长度是否等于已收到的负载长度。用 ``len - 4`` 时已经知道 ``len >= 4``，不用先做可能溢出的“声明长度 + 头长”。这里只接受**恰好一帧**，多余字节不吞掉。输入和输出必须在各自声明的长度内有效且不重叠；长度是调用者提供的，C 不能替它核对指针后的实际容量。失败不改输出。

保存为 ``wire.h``：

.. code-block:: c

   #ifndef EMBEDDED_C_WIRE_H
   #define EMBEDDED_C_WIRE_H

   #include <stddef.h>
   #include <stdint.h>

   enum { FRAME_WIRE_SIZE = 10 };
   struct frame_sample {
       uint32_t sequence;
       uint16_t millivolts;
   };

   enum frame_result {
       FRAME_OK, FRAME_ARGUMENT, FRAME_LENGTH, FRAME_VERSION, FRAME_KIND
   };

   enum frame_result frame_encode(const struct frame_sample *sample,
                                  uint8_t *out, size_t cap);
   enum frame_result frame_decode(const uint8_t *in, size_t len,
                                  struct frame_sample *out);

   #endif

保存为 ``wire.c``：

.. code-block:: c

   #include "wire.h"

   enum { VERSION = 1, KIND_SAMPLE = 0x31, HEADER = 4, PAYLOAD = 6 };

   enum frame_result frame_encode(const struct frame_sample *sample,
                                  uint8_t *out, size_t cap)
   {
       if (sample == NULL || out == NULL) return FRAME_ARGUMENT;
       if (cap < FRAME_WIRE_SIZE) return FRAME_LENGTH;

       const unsigned long seq = sample->sequence;
       const unsigned long mv = sample->millivolts;
       out[0] = VERSION;
       out[1] = KIND_SAMPLE;
       out[2] = 0;
       out[3] = PAYLOAD;
       out[4] = (uint8_t)(seq >> 24);
       out[5] = (uint8_t)(seq >> 16);
       out[6] = (uint8_t)(seq >> 8);
       out[7] = (uint8_t)seq;
       out[8] = (uint8_t)(mv >> 8);
       out[9] = (uint8_t)mv;
       return FRAME_OK;
   }

   enum frame_result frame_decode(const uint8_t *in, size_t len,
                                  struct frame_sample *out)
   {
       if (in == NULL || out == NULL) return FRAME_ARGUMENT;
       if (len < HEADER) return FRAME_LENGTH;

       const unsigned long declared = ((unsigned long)in[2] << 8) | in[3];
       if (declared != PAYLOAD || len - HEADER != PAYLOAD) return FRAME_LENGTH;
       if (in[0] != VERSION) return FRAME_VERSION;
       if (in[1] != KIND_SAMPLE) return FRAME_KIND;

       const unsigned long seq = ((unsigned long)in[4] << 24)
                               | ((unsigned long)in[5] << 16)
                               | ((unsigned long)in[6] << 8) | in[7];
       const unsigned long mv = ((unsigned long)in[8] << 8) | in[9];
       *out = (struct frame_sample){ (uint32_t)seq, (uint16_t)mv };
       return FRAME_OK;
   }

保存为 ``frame_demo.c``：

.. code-block:: c

   #include "wire.h"
   #include <assert.h>
   #include <stdio.h>
   #include <string.h>

   int main(void)
   {
       const struct frame_sample sent = { UINT32_C(0x12345678), 600u };
       const uint8_t reference[FRAME_WIRE_SIZE] = {
           0x01, 0x31, 0x00, 0x06, 0x12, 0x34, 0x56, 0x78, 0x02, 0x58
       };
       uint8_t packet[FRAME_WIRE_SIZE];
       if (frame_encode(&sent, packet, sizeof packet) != FRAME_OK) return 1;
       assert(memcmp(packet, reference, sizeof packet) == 0);
       for (size_t i = 0; i < sizeof packet; ++i) {
           printf("%s%02X", i ? " " : "", (unsigned)packet[i]);
       }
       putchar('\n');

       struct frame_sample got;
       if (frame_decode(packet, sizeof packet, &got) != FRAME_OK) return 1;
       assert(got.sequence == sent.sequence && got.millivolts == sent.millivolts);
       printf("seq=%08lX mV=%u\n", (unsigned long)got.sequence, (unsigned)got.millivolts);

       for (size_t len = 0; len < sizeof packet; ++len) {
           const enum frame_result result = frame_decode(packet, len, &got);
           assert(result == FRAME_LENGTH);
       }
       packet[0] = 2;
       const enum frame_result version = frame_decode(packet, sizeof packet, &got);
       assert(version == FRAME_VERSION);
       assert(got.sequence == sent.sequence && got.millivolts == sent.millivolts);
       puts("all truncations and wrong version rejected");
       return 0;
   }

复现与验收
----------------------------------------------------------------

将三个文件保存到同一个实验目录，在 Linux shell 中执行。保留 ``wire.h`` 和 ``wire.c``，终章沿用同一套格式。

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror wire.c frame_demo.c -o frame-demo
   ./frame-demo

下列输出已在 x86-64 Linux、GCC 14.2.0 上逐字核对：

.. code-block:: text

   01 31 00 06 12 34 56 78 02 58
   seq=12345678 mV=600
   all truncations and wrong version rejected

不能只测编码后接着解码：如果两边一起写反，往返还可能成功。固定字节向量会把共同的错误找出来。练习：依次改类型为 ``0x32``、长度为 ``00 05``，最后传入 11 字节的数组。分别断言返回 ``FRAME_KIND``、``FRAME_LENGTH``、``FRAME_LENGTH``，且接收结构体保持上一次值。

资料及边界
----------------------------------------------------------------

- `WG14 C11 草案 N1570 <https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf>`_：§6.3.1.1、§6.3.1.3、§6.3.2.3 ¶7、§6.5 ¶7、§6.5.7、§7.20.1.1。
- 本例只处理完整帧，不从字节流寻找帧头、不修复错误，也没有校验和或身份验证。不能据此断言传输链路或设备已验收。
