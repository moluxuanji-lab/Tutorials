volatile 与内存映射 I/O
========================================================================

.. meta::
   :summary: 区分 volatile 的访问语义与硬件寄存器的读写规则，用主机模型验证只清一位。
   :group: 目标端

第 9 章在普通 RAM 变量上用掩码做读改写。把同一行移到外设状态寄存器上未必对：一次读可能有副作用，写入的 1 也可能是“清除该位”的命令，而不是要保留的新值。先读手册里的寄存器访问类型，再决定怎么读、怎么写。

volatile 修饰谁
----------------------------------------------------------------

在 §§5.1.2.3、6.7.3 的 C11 规则下，访问 volatile 对象属于需要保留的可观察行为；什么构成一次访问由实现规定。声明中，从名字向外读：

* ``volatile uint32_t *p``：``p`` 是普通指针，指向 volatile 限定的 ``uint32_t``。对 ``*p`` 的访问才是我们关心的。
* ``uint32_t *volatile p``：``p`` 指针对象本身是 volatile，所指对象没有因此获得该限定。
* ``const volatile uint32_t *p``：不能通过 ``*p`` 写入；读取仍有 volatile 语义。适合描述某个只读访问接口，不表示硬件状态不会变化。

volatile 不提供互斥、跨线程同步、对普通内存的屏障，也不保证 ``reg |= mask`` 原子。寄存器的访问宽度、对齐、保留位，以及内存属性或屏障要求，以芯片手册、体系结构和工具链约定为准。不要用没有核对过的真实地址做这个实验。

实验：当写入值不是最终值
----------------------------------------------------------------

约定一个模拟状态寄存器，位 0 表示“样本就绪”，位 1 表示“队列曾满”，均为 W1C（写 1 清除，写 0 保持）；其它位当作保留位。生产代码先读一次状态取得快照，再只向写接口传入要清的位。下面模型里，``reg_write_w1c`` 用普通内存的读改写**模拟设备内部行为**，不是实板驱动应向 W1C 地址发出的操作。测试计数的是 accessor 调用，不是处理器总线事务。

保存为 ``mmio_demo.c``：

.. code-block:: c

   #include <assert.h>
   #include <stdbool.h>
   #include <stdint.h>
   #include <stdio.h>

   #define READY UINT32_C(1)
   #define OVERRUN UINT32_C(2)
   #define STATUS_MASK (READY | OVERRUN)

   struct fake_status {
       volatile uint32_t state;
       unsigned reads;
       unsigned writes;
   };

   static uint32_t reg_read(struct fake_status *r)
   {
       ++r->reads;
       return r->state;
   }

   static void reg_write_w1c(struct fake_status *r, uint32_t ones)
   {
       assert((ones & (uint32_t)~(unsigned long)STATUS_MASK) == 0);
       ++r->writes;
       r->state &= (uint32_t)~(unsigned long)ones;
   }

   static bool take_ready(struct fake_status *r)
   {
       const uint32_t snapshot = reg_read(r);
       if ((snapshot & READY) == 0) {
           return false;
       }
       reg_write_w1c(r, READY);
       return true;
   }

   int main(void)
   {
       struct fake_status first = { .state = STATUS_MASK };
       bool ready = take_ready(&first);
       assert(ready && first.state == OVERRUN);
       assert(first.reads == 1u && first.writes == 1u);
       printf("direct: state=%lu read=%u write=%u\n",
              (unsigned long)first.state, first.reads, first.writes);

       ready = take_ready(&first);
       assert(!ready && first.state == OVERRUN);
       assert(first.reads == 2u && first.writes == 1u);
       printf("no event: read=%u write=%u\n", first.reads, first.writes);

       struct fake_status second = { .state = STATUS_MASK };
       /* Anti-example confined to the host model: like status |= READY. */
       const uint32_t wrong_write = reg_read(&second) | READY;
       reg_write_w1c(&second, wrong_write);
       assert(second.state == 0);
       printf("read-modify-write: state=%lu\n", (unsigned long)second.state);
       return 0;
   }

复现与验收
----------------------------------------------------------------

在 Linux shell 中把代码存到专用实验目录，使用下述命令。无需板卡、驱动或管理员权限。

.. code-block:: bash

   gcc -std=c11 -O2 -Wall -Wextra -Wpedantic -Werror mmio_demo.c -o mmio-demo
   ./mmio-demo

下列输出已在 x86-64 Linux、GCC 14.2.0 上逐字核对：

.. code-block:: text

   direct: state=2 read=1 write=1
   no event: read=2 write=1
   read-modify-write: state=0

紧接着再读时，位 0 已清，不应增加写次数。反例读到两位都是 1，将它们一起写回，演示了位 1 是怎么被误清的。

适用范围
----------------------------------------------------------------

- 本章只验一个有明文约定的模拟寄存器，不宣称已验证 Cortex-M、厂商寄存器、DMA 或中断行为。

原子和中断边界在后续章节说明。

四种状态位组合
----------------------------------------------------------------

在模型中把初值分别设为 0、仅 READY、仅 OVERRUN 和两者同时置位，断言只有 READY 置位时才写，另一位始终不动。若同一个事件位在软件读取后、清除前再次置位，单个粘滞位不保证能表示两次事件。真设备是否丢事件取决于它的锁存规则、FIFO 或计数器，不能从这个模型推断。

将上面的 ``mmio_demo.c`` 另存为 ``mmio_exercise.c``，只替换 ``main``，保留读写模型。每一项重新初始化模拟状态，读一次；只有就绪位原来为 1 才写。此练习仅运行主机模型，不访问真实寄存器。

.. code-block:: c

   int main(void)
   {
       const uint32_t initial[] = {0, READY, OVERRUN, STATUS_MASK};
       for (size_t i = 0; i < sizeof initial / sizeof initial[0]; ++i) {
           struct fake_status state = { .state = initial[i] };
           const bool had_ready = (initial[i] & READY) != 0;
           const bool took_ready = take_ready(&state);
           const uint32_t remaining = initial[i] & OVERRUN;
           if (took_ready != had_ready || state.state != remaining ||
               state.reads != 1u || state.writes != (unsigned)had_ready) {
               return 1;
           }
           printf("initial=%lu after=%lu reads=%u writes=%u\n",
                  (unsigned long)initial[i], (unsigned long)state.state,
                  state.reads, state.writes);
       }
       return 0;
   }

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -O2 mmio_exercise.c -o mmio-exercise
   ./mmio-exercise

验收输出：

.. code-block:: text

   initial=0 after=0 reads=1 writes=0
   initial=1 after=0 reads=1 writes=1
   initial=2 after=2 reads=1 writes=0
   initial=3 after=2 reads=1 writes=1
