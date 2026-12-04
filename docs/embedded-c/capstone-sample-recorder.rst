综合项目：采样记录器
========================================================================

.. meta::
   :summary: 把计时、有限内存、回调、编解码和错误处理接成一个可重复测试的宿主采样记录器。
   :group: 工程实践

最后把几章连起来：主循环周期性尝试采样，暂存记录并编码成完整帧；接收方解码再使用。我们先让这条链路完全在主机内可验，不把模拟回调等同于真实传感器或串口驱动。

先写接收条件和故障策略
----------------------------------------------------------------

1. 每满 3 tick 尝试采样；从本次尝试时刻重新计时，不为迟到补采。计数是连续递增的 32 位计数，每次比较用的起点和当前时刻来自同一时钟，二者的实际间隔小于整圈。
2. 注入一个同步读取回调：返回真必须填写输出，且回调不会保留这个临时输出指针。返回假不产生新记录，也不增加记录序号。已排队的旧记录仍可发送。
3. 队列容量 2，满时拒绝新的记录。有效采样都先分配一个序号，所以后续能看到缺号。丢弃次数在 ``UINT_MAX`` 饱和，不会被计数回绕伪装成 0。
4. 只在一条记录成功编码到输出缓冲区后才出队。这里说的“交付”是到内存缓冲区，并不是线上发送成功。接收方拒绝不完整帧，失败后不采用上一次的数据。全程单执行上下文、无动态分配。

实验：一条链路的六个验收点
----------------------------------------------------------------

沿用第 12 章的 ``wire.h`` 和 ``wire.c``，不要包含那章的 ``frame_demo.c``。本章的 ``recorder.c`` 同目录保存。为缩小实验，采样回调选择同步返回；异步外设可用第 17 章的非阻塞状态机获得样本后，再接到入队逻辑。

保存为 ``recorder.c``：

.. code-block:: c

   #include "wire.h"
   #include <limits.h>
   #include <stdbool.h>
   #include <stdio.h>

   enum { CAPACITY = 2, PERIOD = 3 };
   enum record_step { NOT_DUE, RECORDED, DROPPED, SOURCE_ERROR };
   typedef bool (*read_mv)(void *ctx, uint16_t *value);

   struct recorder {
       struct frame_sample queued[CAPACITY];
       size_t head, count;
       unsigned dropped;
       uint32_t last_tick, sequence;
   };

   static enum record_step tick(struct recorder *r, uint32_t now,
                                read_mv read, void *ctx)
   {
       if ((uint32_t)(now - r->last_tick) < PERIOD) return NOT_DUE;
       r->last_tick = now;
       uint16_t mv;
       if (!read(ctx, &mv)) return SOURCE_ERROR;

       const struct frame_sample new_sample = { r->sequence, mv };
       r->sequence = (uint32_t)((unsigned long)r->sequence + 1UL);
       if (r->count == CAPACITY) {
           if (r->dropped < UINT_MAX) ++r->dropped;
           return DROPPED;
       }
       const size_t tail = (r->head + r->count) % CAPACITY;
       r->queued[tail] = new_sample;
       ++r->count;
       return RECORDED;
   }

   /* A successfully encoded sample is handed to the caller, not sent over I/O. */
   static bool encode_next(struct recorder *r, uint8_t *out, size_t cap)
   {
       if (r->count == 0 || frame_encode(&r->queued[r->head], out, cap) != FRAME_OK)
           return false;
       r->head = (r->head + 1) % CAPACITY;
       --r->count;
       return true;
   }

   struct fixture { size_t next; };

   static bool fixture_read(void *ctx, uint16_t *out)
   {
       static const struct { bool ok; uint16_t mv; } script[] = {
           {true, 600}, {true, 601}, {true, 602}, {false, 0}, {true, 603}
       };
       struct fixture *f = ctx;
       if (f->next >= sizeof script / sizeof script[0]) return false;
       const size_t idx = f->next++;
       if (!script[idx].ok) return false;
       *out = script[idx].mv;
       return true;
   }

   #define REQUIRE(condition) \
       do { if (!(condition)) { fprintf(stderr, "check failed: %s\n", #condition); \
                                return 1; } } while (0)

   int main(void)
   {
       struct recorder r = { .last_tick = UINT32_MAX - 1u, .sequence = 5u };
       struct fixture source = {0};
       uint8_t packet[FRAME_WIRE_SIZE];
       struct frame_sample sample = {0};
       REQUIRE(tick(&r, 0u, fixture_read, &source) == NOT_DUE && source.next == 0);
       REQUIRE(tick(&r, 1u, fixture_read, &source) == RECORDED);
       REQUIRE(tick(&r, 4u, fixture_read, &source) == RECORDED);
       puts("wrap: first two samples queued");

       REQUIRE(tick(&r, 7u, fixture_read, &source) == DROPPED && r.dropped == 1u);
       REQUIRE(tick(&r, 10u, fixture_read, &source) == SOURCE_ERROR);
       puts("overflow: 1 dropped; source error did not enqueue");

       REQUIRE(!encode_next(&r, packet, sizeof packet - 1));
       REQUIRE(encode_next(&r, packet, sizeof packet));
       REQUIRE(frame_decode(packet, sizeof packet - 1, &sample) == FRAME_LENGTH);
       REQUIRE(sample.sequence == 0 && sample.millivolts == 0);
       REQUIRE(frame_decode(packet, sizeof packet, &sample) == FRAME_OK);
       REQUIRE(sample.sequence == 5u && sample.millivolts == 600u);

       REQUIRE(encode_next(&r, packet, sizeof packet));
       REQUIRE(frame_decode(packet, sizeof packet, &sample) == FRAME_OK);
       REQUIRE(sample.sequence == 6u && sample.millivolts == 601u);
       REQUIRE(!encode_next(&r, packet, sizeof packet));
       puts("frames: 5/600 6/601; short buffer and truncated frame rejected");

       REQUIRE(tick(&r, 13u, fixture_read, &source) == RECORDED);
       REQUIRE(encode_next(&r, packet, sizeof packet));
       REQUIRE(frame_decode(packet, sizeof packet, &sample) == FRAME_OK);
       REQUIRE(sample.sequence == 8u && sample.millivolts == 603u);
       REQUIRE(!encode_next(&r, packet, sizeof packet));
       puts("recovered: 8/603; gap shows discarded sample 7");
       return 0;
   }

复现与验收
----------------------------------------------------------------

.. code-block:: bash

   gcc -std=c11 -O2 -Wall -Wextra -Wpedantic -Werror wire.c recorder.c -o recorder-demo
   ./recorder-demo

下列输出已在 x86-64 Linux、GCC 14.2.0 上逐字核对：

.. code-block:: text

   wrap: first two samples queued
   overflow: 1 dropped; source error did not enqueue
   frames: 5/600 6/601; short buffer and truncated frame rejected
   recovered: 8/603; gap shows discarded sample 7

手工追踪一次：``UINT32_MAX - 1`` 到 0 是 2 tick，到 1 是 3 tick，所以第一个任务在 1 才发生。两个成功样本保留了序号 5 和 6；队满时丢弃了已经编号的 7；读源失败不分配编号，恢复读到的 603 因而是序号 8。

相关章节
----------------------------------------------------------------

- `字节序与定长帧编解码 <byte-order-and-frames.html>`_ 给出完整线格式和两端代码。
- `定点与回绕计时 <fixed-point-and-ticks.html>`_、`驱动接口与故障恢复 <driver-callback-state-machine.html>`_ 分开解释计时和回调边界。

序号回绕和连续丢样
----------------------------------------------------------------

显式测试序号从 ``UINT32_MAX`` 回绕到 0，再增加一个队列满后连续失败的用例。写出你的验收表：哪份数据已入队，哪份已编码交给调用者，哪些证据表明数据真的被接收。若移植到 RTOS 或实板，再另测调度时限、堆栈、断线、回调超时和并发保护，不用这份宿主报告替代。

将 ``recorder.c`` 另存为 ``recorder_exercise.c``，保留第 12 章的 ``wire.h`` 和 ``wire.c``。为了连测两次队满，把 ``fixture_read`` 里 ``script`` 的数据行换成下面这一行，五次采样都报告成功。

.. code-block:: c

   {true, 600}, {true, 601}, {true, 602}, {true, 607}, {true, 603}

替换 ``main``。前两次采样把队列填满，后两次分别分配序号 1、2 后被拒绝。腾出空间后再采一次。

.. code-block:: c

   int main(void)
   {
       struct recorder r = { .sequence = UINT32_MAX };
       struct fixture f = {0};
       uint8_t packet[FRAME_WIRE_SIZE];
       struct frame_sample got = {0};

       REQUIRE(tick(&r, 3u, fixture_read, &f) == RECORDED);
       REQUIRE(tick(&r, 6u, fixture_read, &f) == RECORDED);
       REQUIRE(r.sequence == 1u && r.count == CAPACITY);
       REQUIRE(tick(&r, 9u, fixture_read, &f) == DROPPED);
       REQUIRE(tick(&r, 12u, fixture_read, &f) == DROPPED);
       REQUIRE(r.sequence == 3u && r.count == CAPACITY && r.dropped == 2u);
       puts("queued: max, 0; dropped: 1, 2");

       REQUIRE(!encode_next(&r, packet, sizeof packet - 1) && r.count == CAPACITY);
       REQUIRE(encode_next(&r, packet, sizeof packet));
       REQUIRE(frame_decode(packet, sizeof packet, &got) == FRAME_OK);
       REQUIRE(got.sequence == UINT32_MAX && got.millivolts == 600u);
       printf("decoded: %lu/%u\n", (unsigned long)got.sequence, (unsigned)got.millivolts);

       REQUIRE(encode_next(&r, packet, sizeof packet));
       REQUIRE(frame_decode(packet, sizeof packet, &got) == FRAME_OK);
       REQUIRE(got.sequence == 0u && got.millivolts == 601u);
       printf("decoded: %lu/%u\n", (unsigned long)got.sequence, (unsigned)got.millivolts);
       REQUIRE(!encode_next(&r, packet, sizeof packet));

       REQUIRE(tick(&r, 15u, fixture_read, &f) == RECORDED);
       REQUIRE(encode_next(&r, packet, sizeof packet));
       REQUIRE(frame_decode(packet, sizeof packet, &got) == FRAME_OK);
       REQUIRE(got.sequence == 3u && got.millivolts == 603u);
       REQUIRE(!encode_next(&r, packet, sizeof packet) && r.dropped == 2u);
       printf("decoded after recovery: %lu/%u\n",
              (unsigned long)got.sequence, (unsigned)got.millivolts);
       return 0;
   }

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -O2 wire.c recorder_exercise.c -o recorder-exercise
   ./recorder-exercise

验收输出：

.. code-block:: text

   queued: max, 0; dropped: 1, 2
   decoded: 4294967295/600
   decoded: 0/601
   decoded after recovery: 3/603

验收分三步：``RECORDED`` 只证明已入队；``encode_next`` 返回真才证明拿到了完整帧，短空间重试不应丢队；``frame_decode`` 成功且序号和值正确，才证明主机模拟接收方读到了该记录。实物链路还需从另一端收帧及核对两端日志。
