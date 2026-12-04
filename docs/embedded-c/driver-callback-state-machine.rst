驱动接口与状态机
========================================================================

.. meta::
   :summary: 为采样模块注入模拟 I/O，把超时、拒绝交付旧数据和恢复都做成可测试的状态转移。
   :group: 工程实践

驱动请求不一定立即完成。若在主循环中一直等待，其他任务也可能无法推进。本例让每次调用最多推进一个状态，再用模拟 I/O 验证等待、完成和异常三种情况。

先定接口约定，再画状态转移
------------------------------------------------------------------

``struct reader_io`` 保存三支函数指针和调用者提供的上下文 ``ctx``。``start`` 返回真才表示接受请求；假表示没有为该请求启动新操作。``poll`` 返回 ``IO_BUSY``、``IO_VALUE`` 或 ``IO_ERROR``，仅在返回 ``IO_VALUE`` 时应填写样本，也不能把函数收到的临时输出指针留到以后。``cancel`` 必须能清理本次操作，让它不再向后续请求提供数据。真实驱动若取消是异步的，应明确等待取消完成后再恢复，不能假定在一次调用中就停干净。

- ``IDLE`` 可发起采样；开始失败进入 ``FAULT``。
- ``WAITING`` 从开始时刻等最多 5 tick。一次调用先查期限，没超时才轮询一次。到期优先于读取设备，即使此时设备可能已就绪。该比较沿用上一章的 32 位计数契约。
- ``READY`` 只允许取走一次当前样本。``FAULT`` 不交付旧样本，也不悄悄重试；调用者处理故障后显式恢复。
- 回调与上下文都在初始化时建立，在使用期间必须有效。回调不得直接或间接重入同一个 reader；recover 只重置软件状态，调用者必须先确认底层操作已取消或设备已清理。这里全部在主循环的同一个执行上下文里进入，不涉及 ISR、DMA 或多线程。

实验：注入正常返回、超时和 I/O 错误
------------------------------------------------------------------

保存为 ``reader_fsm.c``。主函数手工给时钟推进，不睡眠，不接真实设备。

.. code-block:: c

   #include <stdbool.h>
   #include <stddef.h>
   #include <stdint.h>
   #include <stdio.h>

   enum io_result { IO_BUSY, IO_VALUE, IO_ERROR };
   enum reader_state { IDLE, WAITING, READY, FAULT };
   enum reader_fault { NO_FAULT, START_DENIED, TIMED_OUT, READ_ERROR };

   struct reader_io {
       void *ctx;
       bool (*start)(void *ctx);
       enum io_result (*poll)(void *ctx, uint16_t *value);
       void (*cancel)(void *ctx);
   };

   struct reader {
       struct reader_io io;
       enum reader_state state;
       enum reader_fault fault;
       uint32_t start_tick;
       uint16_t value;
   };

   static bool reader_request(struct reader *r, uint32_t now)
   {
       if (r->state != IDLE) {
           return false;
       }
       if (!r->io.start(r->io.ctx)) {
           r->state = FAULT;
           r->fault = START_DENIED;
           return false;
       }
       r->start_tick = now;
       r->state = WAITING;
       return true;
   }

   static void reader_step(struct reader *r, uint32_t now)
   {
       if (r->state != WAITING) {
           return;
       }
       if ((uint32_t)(now - r->start_tick) >= UINT32_C(5)) {
           r->io.cancel(r->io.ctx);
           r->state = FAULT;
           r->fault = TIMED_OUT;
           return;
       }
       uint16_t v;
       switch (r->io.poll(r->io.ctx, &v)) {
       case IO_BUSY:
           break;
       case IO_VALUE:
           r->value = v;
           r->state = READY;
           break;
       case IO_ERROR:
           r->io.cancel(r->io.ctx);
           r->state = FAULT;
           r->fault = READ_ERROR;
           break;
       }
   }

   static bool reader_take(struct reader *r, uint16_t *out)
   {
       if (r->state != READY || out == NULL) {
           return false;
       }
       *out = r->value;
       r->state = IDLE;
       return true;
   }

   static bool reader_recover(struct reader *r)
   {
       if (r->state != FAULT) {
           return false;
       }
       r->fault = NO_FAULT;
       r->state = IDLE;
       return true;
   }

   struct fake_io {
       bool active;
       bool fail;
       unsigned busy_polls;
       unsigned cancels;
       uint16_t next;
   };

   static bool fake_start(void *ctx)
   {
       struct fake_io *f = ctx;
       if (f->active) {
           return false;
       }
       f->active = true;
       return true;
   }

   static enum io_result fake_poll(void *ctx, uint16_t *value)
   {
       struct fake_io *f = ctx;
       if (!f->active || f->fail) {
           return IO_ERROR;
       }
       if (f->busy_polls != 0) {
           --f->busy_polls;
           return IO_BUSY;
       }
       f->active = false;
       *value = f->next;
       return IO_VALUE;
   }

   static void fake_cancel(void *ctx)
   {
       struct fake_io *f = ctx;
       f->active = false;
       ++f->cancels;
   }

   #define CHECK(condition) \
       do { if (!(condition)) { fputs("check failed: " #condition "\n", stderr); \
                                return 1; } } while (0)

   int main(void)
   {
       struct fake_io fake = {.busy_polls = 1, .next = 1200};
       struct reader r = {
           .io = {.ctx = &fake, .start = fake_start, .poll = fake_poll, .cancel = fake_cancel},
           .state = IDLE
       };
       uint16_t got = 999;
       CHECK(reader_request(&r, 0));
       CHECK(!reader_request(&r, 1));
       reader_step(&r, 1);
       CHECK(r.state == WAITING && !reader_take(&r, &got) && got == 999u);
       reader_step(&r, 2);
       CHECK(reader_take(&r, &got) && got == 1200u);
       printf("pending -> ready: %u\n", (unsigned)got);

       fake.busy_polls = 1;
       CHECK(reader_request(&r, UINT32_MAX - UINT32_C(2)));
       reader_step(&r, 1);
       CHECK(r.state == WAITING && fake.busy_polls == 0u);
       reader_step(&r, 2);
       CHECK(r.state == FAULT && r.fault == TIMED_OUT);
       CHECK(fake.cancels == 1u && !fake.active);
       CHECK(!reader_take(&r, &got) && !reader_request(&r, 3) && got == 1200u);
       puts("timeout: canceled; no stale value");

       CHECK(reader_recover(&r));
       fake.next = 1210;
       CHECK(reader_request(&r, 3));
       reader_step(&r, 4);
       CHECK(reader_take(&r, &got) && got == 1210u && r.fault == NO_FAULT);
       printf("recovered -> ready: %u\n", (unsigned)got);

       fake.fail = true;
       CHECK(reader_request(&r, 10));
       reader_step(&r, 11);
       CHECK(r.state == FAULT && r.fault == READ_ERROR && fake.cancels == 2u);
       CHECK(!reader_take(&r, &got) && got == 1210u && reader_recover(&r));
       puts("io-error: canceled; recovered");
       return 0;
   }

复现与验收
------------------------------------------------------------------

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror reader_fsm.c -o reader_fsm
   ./reader_fsm

预期标准输出；在 x86-64 Linux 的 GCC 14.2.0 上逐行核对：

.. code-block:: text

   pending -> ready: 1200
   timeout: canceled; no stale value
   recovered -> ready: 1210
   io-error: canceled; recovered

第二次采样跨过 tick 回绕。第 4 tick 还在等待，模拟设备下一次轮询本可给出结果；第 5 tick 已到期限，因此先取消而不再取值。``no stale value`` 的含义是取样接口返回失败且不改输出，并不表示调用者手里上一个值变成了 0。上层应按返回值判断数据有效性。

适用范围
------------------------------------------------------------------

- 只验证了主机上的模拟 I/O。移植时应依据目标驱动核对操作何时完成、如何取消、晚到的中断或回调如何处理，以及接口可在哪个执行上下文调用。

启动被拒绝后的恢复
----------------------------------------------------------------

为 ``fake_start`` 增加一个能拒绝下一次请求的开关。验收：第一次失败可区分为 ``START_DENIED``，不调用取消，不交付旧样本；显式恢复后，下一次启动才能重新成功。若要连续调用两次 ``reader_take``，验证只有第一次成功。

将 ``reader_fsm.c`` 另存为 ``reader_exercise.c``。用下面代码替换 ``struct fake_io`` 和 ``fake_start``，保留 ``fake_poll``、``fake_cancel`` 和阅读器逻辑。新开关只拒绝一次，还没启动就不需要取消。

.. code-block:: c

   struct fake_io {
       bool active;
       bool fail;
       unsigned busy_polls;
       unsigned cancels;
       uint16_t next;
       bool reject_next;
   };

   static bool fake_start(void *ctx)
   {
       struct fake_io *f = ctx;
       if (f->reject_next) {
           f->reject_next = false;
           return false;
       }
       if (f->active) {
           return false;
       }
       f->active = true;
       return true;
   }

替换 ``main``，令阅读器先保存一个旧值，然后让第一次启动失败。恢复后用两次取值确认新样本只能交付一次。

.. code-block:: c

   int main(void)
   {
       struct fake_io f = { .next = 1200u, .reject_next = true };
       struct reader r = {
           .io = { .ctx = &f, .start = fake_start, .poll = fake_poll, .cancel = fake_cancel },
           .state = IDLE,
           .value = 700u
       };
       uint16_t got = 999u;

       CHECK(!reader_request(&r, 0u));
       CHECK(r.state == FAULT && r.fault == START_DENIED);
       CHECK(!f.active && f.cancels == 0u && !f.reject_next);
       CHECK(!reader_take(&r, &got) && got == 999u);
       CHECK(!reader_request(&r, 1u) && !f.active);
       puts("start denied: no cancel and no sample");

       CHECK(reader_recover(&r));
       CHECK(reader_request(&r, 1u));
       reader_step(&r, 2u);
       CHECK(reader_take(&r, &got) && got == 1200u);
       CHECK(!reader_take(&r, &got) && got == 1200u);
       puts("recovered: delivered one sample");
       return 0;
   }

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror reader_exercise.c -o reader-exercise
   ./reader-exercise

验收输出：

.. code-block:: text

   start denied: no cancel and no sample
   recovered: delivered one sample

这里只驱动模拟回调。真实驱动的清理、恢复与超时行为仍需在目标环境验证。
