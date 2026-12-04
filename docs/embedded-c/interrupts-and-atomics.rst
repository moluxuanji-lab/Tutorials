中断、并发与原子交接
========================================================================

.. meta::
   :summary: 用 C11 原子操作在两个宿主线程间交接样本，并明确移植至 ISR 时需要重新验证的条件。
   :group: 目标端

采样产生后，一边写数据，一边取数据。一个 ``volatile`` 标志不能替两边约定谁拥有缓冲区，也不能防止两个 C 线程并发读写普通对象时发生数据竞争。先约定**所有权怎么转移**，再决定同步方法。

数据发布与缓冲区回收
----------------------------------------------------------------

本例只允许一个生产者和一个消费者，且只有一个槽。原子状态 ``full`` 的 0 代表生产者可以写，1 代表消费者可以读。槽中的数字是普通非原子对象。

* 生产者先用 acquire 读取 ``full``。看到 0 后写数据，再用 release 把 ``full`` 置 1。消费者的 acquire 如果读到这次发布的 1，就能在读数据前取得对应同步。
* 消费者取出数据后，用 release 把 ``full`` 置 0。生产者的 acquire 读到这次归还，才可以覆盖前一份数据。这第二次交接保护的是“消费者读完”。
* 看到不属于自己的一侧时返回 false，不访问槽。这样的读/写分工不支持多个生产者或多个消费者，不能只增加线程数来扩容。

真实 ISR 不是本章的 C11 线程。移植前要看目标的中断并发模型、对齐、具体操作是否无锁、生成指令和能否从 ISR 调用。无锁也不是固定时延保证。若 RTOS 提供明确支持 ISR 的队列或通知，优先从这些接口选；不要在 ISR 里等待被它抢占的线程，不把线程测试当成中断或 DMA 测试。

实验：宿主进程里的单槽邮箱
----------------------------------------------------------------

需要支持 C11 threads 和 atomics 的宿主 C 库；``-pthread`` 是这里 GCC/Linux 的构建选项。两个线程都完成后才核对结果。邮箱有静态存储期，若创建或等待线程失败，结束宿主进程时不会先销毁线程仍可能访问的局部邮箱。``thrd_yield`` 尝试给其他线程运行机会，不是生产环境的通知，也不承诺一定切换。

保存为 ``mailbox.c``：

.. code-block:: c

   #include <stdbool.h>
   #include <stdatomic.h>
   #include <stdio.h>
   #include <threads.h>

   enum { SAMPLES = 20000 };
   struct mailbox {
       atomic_uint full;
       unsigned value;
   };

   static bool try_put(struct mailbox *box, unsigned value)
   {
       if (atomic_load_explicit(&box->full, memory_order_acquire) != 0u) return false;
       box->value = value;
       atomic_store_explicit(&box->full, 1u, memory_order_release);
       return true;
   }

   static bool try_get(struct mailbox *box, unsigned *value)
   {
       if (atomic_load_explicit(&box->full, memory_order_acquire) == 0u) return false;
       *value = box->value;
       atomic_store_explicit(&box->full, 0u, memory_order_release);
       return true;
   }

   static int produce(void *ctx)
   {
       struct mailbox *box = ctx;
       for (unsigned i = 1; i <= SAMPLES; ++i) {
           while (!try_put(box, i)) thrd_yield();
       }
       return 0;
   }

   static int consume(void *ctx)
   {
       struct mailbox *box = ctx;
       bool correct = true;
       for (unsigned i = 1; i <= SAMPLES; ++i) {
           unsigned actual;
           while (!try_get(box, &actual)) thrd_yield();
           if (actual != i) correct = false;
       }
       return correct ? 0 : 1;
   }

   int main(void)
   {
       static struct mailbox box;
       atomic_init(&box.full, 0u);
       box.value = 0;
       thrd_t sender, receiver;
       int sent, received;
       if (thrd_create(&sender, produce, &box) != thrd_success) return 1;
       if (thrd_create(&receiver, consume, &box) != thrd_success) return 1;
       if (thrd_join(sender, &sent) != thrd_success) return 1;
       if (thrd_join(receiver, &received) != thrd_success) return 1;
       if (sent || received) return 1;
       printf("received %d samples in order\n", SAMPLES);
       return 0;
   }

复现与验收
----------------------------------------------------------------

在 Linux shell 中运行如下命令。演示脚本的超时防止回归导致永久等待；它不是实时性能指标。

.. code-block:: bash

   gcc -std=c11 -O2 -Wall -Wextra -Wpedantic -Werror -pthread mailbox.c -o mailbox-demo
   timeout 10s ./mailbox-demo

下列输出已在 x86-64 Linux、GCC 14.2.0 上逐字核对：

.. code-block:: text

   received 20000 samples in order

适用范围
----------------------------------------------------------------

- 只验证 GCC/Linux 的线程运行结果，未验证 ISR 调用、阻塞行为、DMA 可见性或实时性。

验证空槽和满槽
----------------------------------------------------------------

在创建线程之前，先单线程调用 ``try_get``，检查空槽返回 false，且不改变输出的哨兵值。再连续调用两次 ``try_put``，第二次应返回 false，第一次写的数据应还能取到。重置为空或把测试放入另一个 ``mailbox`` 对象，再做双线程实验。不要靠删除同步后“跑起来没报错”来证明正确。

将 ``mailbox.c`` 另存为 ``mailbox_exercise.c``，把下面的代码放在 ``main`` 开头、``static struct mailbox box;`` 之前。新对象 ``probe`` 只由主线程访问；原来的双线程实验仍使用独立的静态邮箱。

.. code-block:: c

   struct mailbox probe;
   atomic_init(&probe.full, 0u);
   probe.value = 0;
   unsigned observed = 77u;
   if (try_get(&probe, &observed) || observed != 77u) return 1;
   if (!try_put(&probe, 123u) || try_put(&probe, 456u)) return 1;
   if (!try_get(&probe, &observed) || observed != 123u) return 1;
   if (try_get(&probe, &observed) || observed != 123u) return 1;
   puts("slot: empty preserves output; full preserves first sample");

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -O2 -pthread mailbox_exercise.c -o mailbox-exercise
   timeout 10s ./mailbox-exercise

验收输出：

.. code-block:: text

   slot: empty preserves output; full preserves first sample
   received 20000 samples in order
