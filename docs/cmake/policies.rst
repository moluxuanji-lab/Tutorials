CMake 策略与版本升级
====================

.. meta::
   :group: 进阶
   :summary: 策略机制、cmake_minimum_required 与 <min>...<max> 范围写法、CMAKE_POLICY_DEFAULT_CMP 与 CMAKE_POLICY_VERSION_MINIMUM，安全地把项目升级到 CMake 4.x。

策略（policy）是 CMake 处理 “历史行为变更” 的机制：每个重大行为变化分配一个 ``CMP<编号>``，新行为叫 NEW，旧行为叫 OLD。理解策略，老项目升级 CMake 才能心里有底。

一、策略是什么
--------------

.. code-block:: cmake

   # CMP0091：MSVC 运行库从编译选项改为属性/变量选择（3.15 引入）
   if(POLICY CMP0091)
       cmake_policy(GET CMP0091 state)      # NEW / OLD / 未设定
       message(STATUS "CMP0091 = ${state}")
   endif()

规则：

* 策略编号 ``CMP0NNNN`` 固定，随版本递增；官方手册 ``cmake-policies(7)`` 逐一说明。
* ``cmake_minimum_required(VERSION x.y)`` 会把 **小于等于 x.y** 的策略全部设为 NEW，更高的保持未设定（触发告警）。
* 策略告警形如 ``Policy CMP0126 is not set ...``，按提示补 ``cmake_policy(SET CMP0126 NEW)`` 即可。
* OLD 行为在策略弃用周期结束后移除——**依赖 OLD 行为的项目终将无法构建**，迁移方向永远是 NEW。

二、cmake_minimum_required 与范围写法
-------------------------------------

范围写法 ``<min>...<max>``（3.12+）声明兼容窗口：要求最低 ``<min>`` 的 CMake 才能配置，但在新版本上把策略按 ``<max>`` 设定：

.. code-block:: cmake

   cmake_minimum_required(VERSION 3.5...3.30)
   # CMake 3.30 以下：按各自版本设定策略
   # CMake 3.30 及以上：策略按 3.30 设定；3.5 起点的声明保证 4.x 不拒绝

这一行同时解决两件事：给老用户保留低版本可用性；给 4.x 用户免掉 “声明的版本太老” 的错误。没有上限的 ``cmake_minimum_required(VERSION 3.5)`` 在 4.x 上只会告警（3.5 处于弃用窗口），而 ``VERSION 3.2`` 这样的 **低于 3.5** 的声明在 4.0 起是硬错误。

三、cmake_policy 的四种用法
---------------------------

.. code-block:: cmake

   cmake_policy(SET CMP0126 NEW)        # 设定单个策略
   cmake_policy(GET CMP0126 var)        # 读取当前状态
   cmake_policy(PUSH)                   # 保存当前策略栈
   cmake_policy(SET CMP0126 OLD)        # 临时回到 OLD（尽量别）
   cmake_policy(POP)                    # 恢复

``PUSH``/``POP`` 适合第三方子目录：进入前 PUSH 并统一设定，退出时 POP 归还原状。``block(SCOPE_FOR POLICIES)``（3.25+）是更现代的替代。

四、老项目升级的两把钥匙
------------------------

**钥匙一：CMAKE_POLICY_DEFAULT_CMP<NNNN>。** 子项目/第三方源码自己不设定策略时，从命令行替它决定：

.. code-block:: bash

   cmake -S . -B build -DCMAKE_POLICY_DEFAULT_CMP0126=NEW

**钥匙二：CMAKE_POLICY_VERSION_MINIMUM。** 4.0 移除了对 3.5 以下的兼容，老项目 ``cmake_minimum_required(VERSION 3.2)`` 直接被拒绝。临时抬升声明的版本，先让项目跑起来：

.. code-block:: bash

   cmake -S . -B build -DCMAKE_POLICY_VERSION_MINIMUM=3.5
   # 或在环境变量里设置：CMAKE_POLICY_VERSION_MINIMUM=3.5

.. warning::

   这两把钥匙是 **迁移拐杖**：跑通后应该把项目自身的 ``cmake_minimum_required`` 改成范围写法并逐个处理策略告警，而不是长期依赖外部变量。

五、CMake 4.x 迁移检查清单
--------------------------

.. csv-table::
   :header: "变更", "影响", "处理"

   "移除对 <3.5 的兼容", "``cmake_minimum_required(VERSION 3.2)`` 直接报错", "改成 ``3.5...3.30`` 范围写法"
   "顶层缺少 cmake_minimum_required", "CMP0000 由告警升级为错误", "所有 CMakeLists.txt 顶部补上该命令"
   "``--warn-uninitialized`` 等旧选项弃用", "命令行提示改用 ``-W`` 系列", "换 ``-Wuninitialized`` / ``-Wno-unused-cli``"
   "FindGTest 的 ``GTEST_*`` 变量弃用", "改用 ``GTest::gtest`` / ``GTest::gtest_main`` 导入目标", "链接处替换为目标写法"
   "AIX 的 SHARED 库默认产归档", "CMP0182 行为变化", "AIX 项目核对链接产物"
   "``CMAKE_WARN_DEPRECATED`` 变量弃用", "4.4 起用 ``cmake_diagnostic`` 管理", "脚本里改用诊断命令"

六、完整可构建示例
------------------

用范围写法声明兼容窗口，并主动设定策略：

.. code-block:: cmake

   # CMakeLists.txt
   cmake_minimum_required(VERSION 3.5...3.30)
   project(policy-demo LANGUAGES CXX)

   if(POLICY CMP0091)
       cmake_policy(SET CMP0091 NEW)
   endif()

   add_executable(policy-demo src/main.cpp)
   set_property(TARGET policy-demo PROPERTY CXX_STANDARD 17)

.. code-block:: cpp

   // src/main.cpp
   #include <iostream>
   int main() {
       std::cout << "policy demo" << std::endl;
       return 0;
   }

同一份工程，CMake 3.30 与 4.x 都能配置：

.. code-block:: bash

   cmake -S . -B build && cmake --build build

输出结果类似如下：

.. code-block:: text

   -- The CXX compiler identification is GNU 15.1.0
   -- Configuring done (0.4s)
   -- Generating done (0.0s)
   [1/2] Building CXX object CMakeFiles/policy-demo.dir/src/main.cpp.obj
   [2/2] Linking CXX executable policy-demo.exe

七、练习任务
------------

任务 1：把 ``cmake_minimum_required(VERSION 3.5)`` 改成 ``3.5...3.30``，分别用 3.30 与 4.x 配置同一工程，对比告警数量

任务 2：故意声明 ``cmake_minimum_required(VERSION 3.2)``，在 4.x 下观察硬错误，再用 ``-DCMAKE_POLICY_VERSION_MINIMUM=3.5`` 放行并找出真正需要更新的策略

.. code-block:: bash

   cmake -S . -B build -DCMAKE_POLICY_VERSION_MINIMUM=3.5

任务 3：用 CMake 3.25 或更新版本，为第三方子项目尚未设定的 ``CMP0126`` 提供 ``NEW`` 默认值。这里设置的是普通变量 ``CMAKE_POLICY_DEFAULT_CMP0126``，不是用 ``cmake_policy(SET ...)`` 修改父项目策略。用 ``VARIABLES`` 把默认值限制在块内，避免影响后续子项目。

.. code-block:: cmake

   block(SCOPE_FOR POLICIES VARIABLES)
       set(CMAKE_POLICY_DEFAULT_CMP0126 NEW)
       add_subdirectory(third_party)
   endblock()

在第三方子项目调用 ``cmake_minimum_required(VERSION 3.16)`` 后，用 ``cmake_policy(GET CMP0126 state)`` 验证 ``state`` 为 ``NEW``。在父项目中比较块前后的变量状态：若进入时变量未定义，退出后仍应未定义。
