有界内存：用环形队列保存采样
========================================================================

.. meta::
   :summary: 用固定容量 FIFO 管理采样数据，验证满时拒绝、空时不改输出和索引回绕。
   :group: 工程实践

采样来得快，处理来得慢。与其临时分配更多内存，不如先规定：最多缓存四条，满了就拒绝新样本，不悄悄覆盖已经排队的记录。这是本章的满队列策略；更换策略时也要更换测试。

本章将学习：

* 用固定容量数组实现先进先出队列，区分「满」「空」和「回绕」。
* 说明满时拒绝新数据的策略，并验证空队列不会改写调用者的输出。

记住队首和数量，不用移动数组
------------------------------------------------------------------

队列采用先进先出（FIFO）。``head`` 指向下一条要读的记录，``count`` 表示有多少条还没读。初始值都为 0。入队位置是 ``(head + count) % QUEUE_CAP``；出队只在非空时读取 ``slots[head]``，随后前进一格。取余把位置绕回数组开头，空与满则由 ``count`` 区分。已有四个位置就能存四条，不必保留一个空槽。

这个实现要求 ``0 <= count <= QUEUE_CAP``、``head < QUEUE_CAP``，而且一次只在一个执行上下文里使用。例中容量为 4，索引相加不会溢出；若把同一公式用于非常大的可配置队列，要重新证明上界。每条样本按值保存，不保留调用者的指针。队列对象必须初始化并在使用时存活；出队目标若非空指针，需指向独立的可写样本对象，不和队列重叠。局部队列可能占用栈空间，放到哪里要根据目标内存预算决定，不能只看数组长度。

实验：填满、腾出一格，再写回数组开头
------------------------------------------------------------------

保存为 ``sample_queue.c``，在电脑上运行：

.. code-block:: c

   #include <stdbool.h>
   #include <stddef.h>
   #include <stdint.h>
   #include <stdio.h>

   enum { QUEUE_CAP = 4 };

   struct sample {
       uint16_t light;
   };

   struct sample_queue {
       struct sample slots[QUEUE_CAP];
       size_t head;
       size_t count;
   };

   static bool queue_push(struct sample_queue *q, struct sample s)
   {
       if (q->count == QUEUE_CAP) {
           return false;
       }
       size_t tail = (q->head + q->count) % QUEUE_CAP;
       q->slots[tail] = s;
       ++q->count;
       return true;
   }

   static bool queue_pop(struct sample_queue *q, struct sample *out)
   {
       if (q->count == 0 || out == NULL) {
           return false;
       }
       *out = q->slots[q->head];
       q->head = (q->head + 1) % QUEUE_CAP;
       --q->count;
       return true;
   }

   #define CHECK(condition) \
       do { if (!(condition)) { fputs("check failed: " #condition "\n", stderr); \
                                return 1; } } while (0)

   int main(void)
   {
       struct sample_queue q = {0};
       struct sample got = {.light = 777};
       CHECK(!queue_pop(&q, &got) && got.light == 777u);

       for (uint16_t i = 101; i <= 104; ++i) {
           CHECK(queue_push(&q, (struct sample){.light = i}));
       }
       CHECK(!queue_push(&q, (struct sample){.light = 999}));
       CHECK(!queue_pop(&q, NULL));
       puts("full: new sample rejected");

       CHECK(queue_pop(&q, &got) && got.light == 101u);
       printf("pop: %u", (unsigned)got.light);
       CHECK(queue_push(&q, (struct sample){.light = 105}));
       for (uint16_t i = 102; i <= 105; ++i) {
           CHECK(queue_pop(&q, &got) && got.light == i);
           printf(" %u", (unsigned)got.light);
       }
       putchar('\n');
       CHECK(!queue_pop(&q, &got) && got.light == 105u);
       puts("empty: output unchanged");
       return 0;
   }

复现与验收
------------------------------------------------------------------

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror sample_queue.c -o sample_queue
   ./sample_queue

预期标准输出；在 x86-64 Linux 的 GCC 14.2.0 上逐行核对：

.. code-block:: text

   full: new sample rejected
   pop: 101 102 103 104 105
   empty: output unchanged

第一次出队拿到 101，腾出下标 0；随后 105 正好写到下标 0，但它仍排在 104 后面。程序同时检查空队列与空目标指针；检查失败会返回非零。``CHECK`` 只给这段有 ``main`` 的宿主测试使用。

练习：把容量改成 1，连续验证「空 → 入队 → 满，拒绝第二条 → 出队 → 空」，再重复两次。另一个练习是给调用者增加丢样计数：满时只计数，不更改 FIFO 里的内容。

资料与适用范围
------------------------------------------------------------------

- 目录参照：`菜鸟教程：C 数组 <https://m.runoob.com/cprogramming/c-arrays.html>`_。
- 语言定义：`WG14 C11 草案 N1570 <https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf>`_，§6.2.4（存储期）、§6.5.2.1（下标）、§6.5.5（取余）、§6.7.9（初始化）。
- 只验证主机上的单上下文实现。线程、DMA 或中断共享时，不能直接照搬这里对 ``head`` 或 ``count`` 的读改写。本章不假设并发安全，也不把 ``volatile`` 当成同步手段。
