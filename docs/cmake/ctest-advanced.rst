CMake 测试进阶
==============

.. meta::
   :group: 工程化
   :summary: 测试属性、标签筛选、夹具、并行与 CI 输出控制，把 CTest 用到持续集成的深度。

“测试与打包”一章完成了最小接入。这一章把 CTest 的组织能力补全：属性控制超时与环境、标签批量筛选、夹具管理公共资源、CI 友好的输出与失败重放。

一、测试属性
------------

``set_tests_properties`` 给单个测试挂属性；多个测试一次传入：

.. code-block:: cmake

   add_test(NAME math_add COMMAND math-test 1 2 3)
   add_test(NAME math_edge COMMAND math-test 0 0 0)

   set_tests_properties(math_add PROPERTIES
       TIMEOUT 30                      # 秒，超时判失败
       ENVIRONMENT "GREETING=hello;LANG=C"   # 注入环境变量（分号分隔多对）
       WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}/data
   )

   set_tests_properties(math_add math_edge PROPERTIES
       LABELS "unit;math"              # 打标签，多个分号分隔
   )

.. csv-table:: 常用属性
   :header: "属性", "含义"

   "TIMEOUT", "超时秒数；``TIMEOUT_AFTER_MATCH`` 可在特定输出后重新计时"
   "ENVIRONMENT / ENVIRONMENT_MODIFICATION", "注入/修改环境变量"
   "WORKING_DIRECTORY", "工作目录"
   "LABELS", "标签，供 ``-L``/``-LE`` 筛选"
   "DEPENDS", "声明先后依赖（被依赖者先跑；失败则跳过本测试）"
   "RUN_SERIAL", "置 ON 后不与其它测试并行"
   "SKIP_RETURN_CODE", "以该退出码退出视为 SKIP 而非 FAIL"
   "DISABLED", "置 ON 后默认不执行（ctest ---tests-All 仍可强制）"
   "WILL_FAIL", "声明该测试预期失败（反向校验专用）"
   "PASS_REGULAR_EXPRESSION / FAIL_REGULAR_EXPRESSION", "输出校验"

二、标签与筛选
--------------

.. code-block:: bash

   ctest --test-dir build --print-labels        # 列出全部标签
   ctest --test-dir build -L unit               # 只跑带 unit 标签的
   ctest --test-dir build -LE slow              # 排除 slow 标签
   ctest --test-dir build -R math --parallel 4  # 名字正则 + 并行

输出结果类似如下：

.. code-block:: text

   Test project .../build
       Start 1: math_add
   1/3 Test #1: math_add ....................   Passed    0.01 sec
       Start 2: math_edge
   2/3 Test #2: math_edge ...................   Passed    0.01 sec
       Start 3: math_slow
   3/3 Test #3: math_slow ...................   Passed    0.51 sec

   100% tests passed, 0 tests failed out of 3

   Label Time Summary:
   unit         =   0.02 sec (2 tests)

   Total Test time =   0.55 sec

三、夹具：公共资源的准备与回收
------------------------------

多个测试共享一套数据库/临时目录时，用夹具把 “准备” 和 “清理” 表达成测试图的一部分：

.. code-block:: cmake

   add_test(NAME db_setup   COMMAND db_tool setup)
   set_tests_properties(db_setup PROPERTIES FIXTURES_SETUP db)

   add_test(NAME db_query   COMMAND math-test query)
   set_tests_properties(db_query PROPERTIES FIXTURES_REQUIRED db)

   add_test(NAME db_cleanup COMMAND db_tool teardown)
   set_tests_properties(db_cleanup PROPERTIES FIXTURES_CLEANUP db)

执行顺序由 CTest 自动推导：``db_setup`` 先于所有 ``REQUIRED db`` 的测试，``db_cleanup`` 最后。命令行还能定向干预：

.. code-block:: bash

   ctest --test-dir build -FS db          # 只跑夹具 db 及其依赖链
   ctest --test-dir build -FF db          # 反向：跳过夹具 db 相关测试

四、并行与顺序
--------------

``ctest -j 8`` 并行执行。互不干扰是并行的前提：共享同一临时目录的测试加 ``RUN_SERIAL``，或各自 ``WORKING_DIRECTORY`` / 唯一目录。``ctest --schedule-random`` 会随机打乱执行顺序，用来暴露隐藏的顺序耦合；4.1 起可用 ``--schedule-random-seed`` 固定种子复现问题。

五、CI 友好输出
---------------

.. code-block:: bash

   ctest --test-dir build --output-junit result.xml    # JUnit 报告（3.21+）
   ctest --test-dir build --no-tests=error             # 没有测试也算失败（3.20+）
   ctest --test-dir build --repeat until-fail:3        # 反复执行同一测试
   ctest --test-dir build --stop-on-failure            # 首个失败即停
   ctest --test-dir build --output-log last.log        # 全量输出落盘

.. csv-table::
   :header: "选项", "用途"

   "--output-junit", "输出 JUnit XML，Jenkins/GitLab CI 直接识别"
   "--no-tests=error", "空测试套件视为错误，防止漏注册"
   "--repeat until-pass:3", "最多重试 N 次，容忍偶发抖动"
   "--timeout <秒>", "给所有测试统一兜底超时"

六、完整可构建示例
------------------

.. code-block:: cmake

   # CMakeLists.txt
   cmake_minimum_required(VERSION 3.20)
   project(advtest LANGUAGES CXX)

   enable_testing()

   add_library(math STATIC src/math.cpp)
   target_include_directories(math PUBLIC include)

   add_executable(math-test test/math_test.cpp)
   target_link_libraries(math-test PRIVATE math)

   add_test(NAME math_add   COMMAND math-test add 2 3)
   add_test(NAME math_mul   COMMAND math-test mul 4 5)
   add_test(NAME math_slow  COMMAND math-test slow)

   set_tests_properties(math_add math_mul PROPERTIES
       LABELS "unit"
       TIMEOUT 30)
   set_tests_properties(math_slow PROPERTIES
       LABELS "integration"
       TIMEOUT 60
       RUN_SERIAL ON
       ENVIRONMENT "ADVTEST_MODE=slow")

.. code-block:: cpp

   // include/math/math.h
   #pragma once
   int add(int a, int b);
   int mul(int a, int b);

.. code-block:: cpp

   // src/math.cpp
   #include "math/math.h"
   int add(int a, int b) { return a + b; }
   int mul(int a, int b) { return a * b; }

.. code-block:: cpp

   // test/math_test.cpp
   #include "math/math.h"
   #include <chrono>
   #include <cstdlib>
   #include <iostream>
   #include <thread>

   int main(int argc, char *argv[]) {
       if (argc < 2) return 2;
       std::string mode = argv[1];
       if (mode == "add") { std::cout << (add(2, 3) == 5 ? "PASS" : "FAIL"); return add(2, 3) == 5 ? 0 : 1; }
       if (mode == "mul") { std::cout << (mul(4, 5) == 20 ? "PASS" : "FAIL"); return mul(4, 5) == 20 ? 0 : 1; }
       if (mode == "slow") {
           std::cout << "mode=" << (std::getenv("ADVTEST_MODE") ? std::getenv("ADVTEST_MODE") : "?");
           std::this_thread::sleep_for(std::chrono::milliseconds(500));
           return 0;
       }
       return 2;
   }

.. code-block:: bash

   cmake -S . -B build
   cmake --build build
   ctest --test-dir build --output-on-failure

输出结果类似如下：

.. code-block:: text

   Test project .../build
       Start 1: math_add
   1/3 Test #1: math_add ....................   Passed    0.01 sec
       Start 2: math_mul
   2/3 Test #2: math_mul ...................   Passed    0.01 sec
       Start 3: math_slow
   3/3 Test #3: math_slow ...................   Passed    0.52 sec

   100% tests passed, 0 tests failed out of 3

   Label Time Summary:
   integration  =   0.52 sec (1 test)
   unit         =   0.02 sec (2 tests)

   Total Test time =   0.55 sec

七、练习任务
------------

任务 1：给 ``math_slow`` 加 ``SKIP_RETURN_CODE 77``，并在测试程序里探测到环境变量 ``ADVTEST_SKIP`` 时返回 77，观察 ctest 报告 “Skipped”

任务 2：注册夹具三件套并验证 ``-FS``/``-FF`` 行为

.. code-block:: cmake

   add_test(NAME db_setup   COMMAND math-test setup)
   set_tests_properties(db_setup   PROPERTIES FIXTURES_SETUP db)
   add_test(NAME db_query   COMMAND math-test query)
   set_tests_properties(db_query   PROPERTIES FIXTURES_REQUIRED db)
   add_test(NAME db_cleanup COMMAND math-test cleanup)
   set_tests_properties(db_cleanup PROPERTIES FIXTURES_CLEANUP db)

任务 3：在 CI 里产出 JUnit 报告并验证 ``--no-tests=error`` 对空测试目录的拦截

.. code-block:: bash

   ctest --test-dir build --output-junit report.xml --no-tests=error
