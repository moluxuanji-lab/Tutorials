定点量与回绕计时
========================================================================

.. meta::
   :summary: 显式选择单位和舍入规则，并用 32 位 tick 差值处理一次计数器回绕。
   :group: 工程实践

采样模块要做两件事：把原始读数换算成整数毫伏，再判断一次等待是否超时。两件事都用整数，处理规则却相反：物理量的中间值不能溢出，计时则有意利用计数器的模运算。

把单位、范围和舍入写进接口
------------------------------------------------------------------

这个教学模型约定：12 位读数 0–4095 线性映射到 0–3300 mV，取最接近的整数毫伏。先算 ``raw * 3300``，再做 ``(乘积 + 2047) / 4095``。这里分母 4095 是奇数，余数至少 2048 才需要向上取整，不可能恰好半毫伏。乘法要先提升到足够宽的类型；在本模型里最大中间值 ``4095 * 3300 + 2047 = 13515547``，用 32 位足够。超过 4095 的输入直接拒绝，不把它截断成别的有效样本。真实 ADC 的比例、参考电压和校准方法以器件资料为准，示例不是通用转换公式。

用已过的时间比较，不用直接比较两个时刻
------------------------------------------------------------------

假设计数器从 ``UINT32_MAX`` 递增后回到 0，单位是 tick。``(uint32_t)(now - start)`` 得到模 2³² 的差。如果从开始到检查的实际经过时间小于 2³² tick，这个结果正好是经过的 tick 数，可以与等待阈值比较。比如从 ``0xFFFFFFFD`` 到 1 经过 4 tick，到 2 经过 5 tick。计数器如果重置、倒走，或完整走了一整圈才检查，单凭首尾两个读数就不能恢复实际经过的时间；要缩短观测间隔或使用更宽的计数。本例约定间隔 0 表示关闭，不把 0 当作立即到期。

实验：两个边界分别验
------------------------------------------------------------------

保存为 ``integer_measurement.c``：

.. code-block:: c

   #include <stdbool.h>
   #include <stddef.h>
   #include <stdint.h>
   #include <stdio.h>
   #include <inttypes.h>

   static bool adc_to_mv(uint16_t raw, uint16_t *out)
   {
       if (out == NULL || raw > 4095u) {
           return false;
       }
       uint32_t scaled = (uint32_t)raw * UINT32_C(3300);
       *out = (uint16_t)((scaled + UINT32_C(2047)) / UINT32_C(4095));
       return true;
   }

   static uint32_t tick_elapsed(uint32_t now, uint32_t start)
   {
       return (uint32_t)(now - start);
   }

   /* A valid interval is 1..UINT32_MAX ticks. Zero is disabled. */
   static bool tick_expired(uint32_t now, uint32_t start, uint32_t interval)
   {
       return interval != 0 && tick_elapsed(now, start) >= interval;
   }

   #define CHECK(condition) \
       do { if (!(condition)) { fputs("check failed: " #condition "\n", stderr); \
                                return 1; } } while (0)

   int main(void)
   {
       static const uint16_t raw[] = {0, 1, 2048, 4094, 4095};
       static const uint16_t expected[] = {0, 1, 1650, 3299, 3300};
       uint16_t mv = 0;
       printf("mV:");
       for (size_t i = 0; i < sizeof raw / sizeof raw[0]; ++i) {
           CHECK(adc_to_mv(raw[i], &mv) && mv == expected[i]);
           printf(" %u", (unsigned)mv);
       }
       putchar('\n');
       CHECK(!adc_to_mv(4096u, &mv) && mv == 3300u);
       CHECK(!adc_to_mv(0, NULL));
       puts("range: rejected 4096");

       const uint32_t start = UINT32_MAX - UINT32_C(2);
       CHECK(!tick_expired(start, start, 5));
       CHECK(!tick_expired(2, start, 0));
       CHECK(tick_elapsed(1, start) == 4 && !tick_expired(1, start, 5));
       printf("tick: elapsed=%" PRIu32 " pending\n", tick_elapsed(1, start));
       CHECK(tick_elapsed(2, start) == 5 && tick_expired(2, start, 5));
       printf("tick: elapsed=%" PRIu32 " expired\n", tick_elapsed(2, start));
       return 0;
   }

复现与验收
------------------------------------------------------------------

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror integer_measurement.c -o integer_measurement
   ./integer_measurement

预期标准输出；在 x86-64 Linux 的 GCC 14.2.0 上逐行核对：

.. code-block:: text

   mV: 0 1 1650 3299 3300
   range: rejected 4096
   tick: elapsed=4 pending
   tick: elapsed=5 expired

适用范围
------------------------------------------------------------------

- 实验要求提供 ``uint16_t`` 和 ``uint32_t``。实测的是主机计算与合成 tick，不是硬件精度、校准或实时性。

回绕点前后一个 tick
----------------------------------------------------------------

把等待阈值改为 1，令起点等于 ``UINT32_MAX``。验收：同一读数尚未到期，读到 0 时正好到期；不要通过让程序长时间睡眠来造这个用例。再把读数时间设置成等于起点，解释为什么仅看这两个数无法区分经过 0 tick 和完整一圈。

将 ``integer_measurement.c`` 另存为 ``tick_exercise.c``。保留 ADC 的检查，从 ``main`` 里的 ``const uint32_t start`` 开始替换计时部分；末尾原有 ``return 0;`` 保留。输入全是手工构造的时钟读数。

.. code-block:: c

   const uint32_t start = UINT32_MAX;
   CHECK(tick_elapsed(start, start) == 0u);
   CHECK(!tick_expired(start, start, 1u));
   puts("same tick: pending");

   CHECK(tick_elapsed(0u, start) == 1u);
   CHECK(tick_expired(0u, start, 1u));
   puts("wrapped to zero: expired");

   const uint_least64_t whole_turn = UINT64_C(1) << 32;
   const uint32_t after_turn = (uint32_t)((uint_least64_t)start + whole_turn);
   CHECK(after_turn == start && tick_elapsed(after_turn, start) == 0u);
   puts("full turn: indistinguishable from no tick");

.. code-block:: bash

   gcc -std=c11 -Wall -Wextra -Wpedantic -Werror tick_exercise.c -o tick-exercise
   ./tick-exercise

验收输出：

.. code-block:: text

   mV: 0 1 1650 3299 3300
   range: rejected 4096
   same tick: pending
   wrapped to zero: expired
   full turn: indistinguishable from no tick

窄计数器只保留模 ``2^32`` 的结果；整圈和零间隔的读数完全一样。这就是为什么比较起点和当前时刻时必须满足不到整圈的前提。
