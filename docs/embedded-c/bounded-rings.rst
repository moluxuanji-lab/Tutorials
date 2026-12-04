环形队列
========================================================================

.. meta::
   :summary: 用固定容量 FIFO 管理采样数据，验证满时拒绝、空时不改输出和索引回绕。
   :group: 工程实践

环形队列用固定容量数组保存先进先出（FIFO）的数据。这里最多缓存四条采样记录，队列满时拒绝新记录，不覆盖已有数据；这是示例选用的策略，不是环形队列的统一规则。

队首与队列长度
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

适用范围
------------------------------------------------------------------

- 只验证主机上的单上下文实现。线程、DMA 或中断共享时，不能直接照搬这里对 ``head`` 或 ``count`` 的读改写。本章不假设并发安全，也不把 ``volatile`` 当成同步手段。

容量为一的队列
----------------------------------------------------------------

把容量改成 1，连续验证「空 → 入队 → 满，拒绝第二条 → 出队 → 空」，再重复两次。另一个练习是给调用者增加丢样计数：满时只计数，不更改 FIFO 里的内容。

将 ``sample_queue.c`` 另存为 ``queue_exercise.c``。把容量的定义改成下面这一行，然后替换 ``main``。丢样数由调用者维护；队列本身不需要改接口。

.. code-block:: c

   enum { QUEUE_CAP = 1 };

新的 ``main`` 验证三轮空、满、出队；每轮试图入队的 999 都不能覆盖已保存的记录。

.. code-block:: c

   int main(void)
   {
       struct sample_queue q = {0};
       struct sample got = {.light = 777u};
       unsigned dropped = 0;

       CHECK(!queue_pop(&q, &got) && got.light == 777u);
       for (uint16_t value = 101u; value <= 103u; ++value) {
           CHECK(queue_push(&q, (struct sample){.light = value}));
           if (!queue_push(&q, (struct sample){.light = 999u})) {
               ++dropped;
           }
           CHECK(dropped == (unsigned)(value - 100u) && q.count == 1u);
           CHECK(queue_pop(&q, &got) && got.light == value);
           CHECK(!queue_pop(&q, &got) && got.light == value);
           printf("pop=%u dropped=%u\n", (unsigned)got.light, dropped);
       }

       return 0;
   }

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror queue_exercise.c -o queue-exercise
   ./queue-exercise

验收输出：

.. code-block:: text

   pop=101 dropped=1
   pop=102 dropped=2
   pop=103 dropped=3
