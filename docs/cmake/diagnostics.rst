CMake 诊断与调试
================

.. meta::
   :group: 工程化
   :summary: message 日志分级、--trace 跟踪、未初始化变量检查、查找失败调试与 cmake_diagnostic，构建脚本出错时知道往哪看。

构建脚本的行为 “看不见” 时，CMake 提供了一整套由浅入深的观察手段：从 ``message`` 分级日志，到 ``--trace`` 逐行跟踪，再到查找失败的专项调试。这一章把它们串成排查流程。

一、日志分级与上下文
--------------------

``message`` 的日志模式按严重度排列（默认 ``NOTICE``）：

.. code-block:: cmake

   message(STATUS "常规状态信息")      # 前缀 "--"，默认可见
   message(VERBOSE "详细过程")         # --log-level=VERBOSE 起可见
   message(DEBUG "调试细节")           # --log-level=DEBUG 起可见
   message(TRACE "逐条跟踪")           # --log-level=TRACE 起可见
   message(DEPRECATION "弃用提示")     # 出现 CMake 弃用策略时触发
   message(AUTHOR_WARNING "给项目作者的警告")
   message(SEND_ERROR "记录错误但继续处理，最后退出码非 0")
   message(FATAL_ERROR "立即终止配置")

命令行控制可见级别：

.. code-block:: bash

   cmake --log-level=VERBOSE -S . -B build       # 或 --loglevel
   cmake -S . -B build -DCMAKE_MESSAGE_LOG_LEVEL=DEBUG   # 缓存变量等效

递归函数/子模块多时，给消息加上下文标签，`--log-context` 才能把来源对上号：

.. code-block:: cmake

   list(APPEND CMAKE_MESSAGE_CONTEXT "mypkg")
   message(STATUS "出现在 [mypkg] 前缀里")     # 输出 [mypkg] 出现在 ...
   list(REMOVE_AT CMAKE_MESSAGE_CONTEXT -1)

多行消息对齐用 ``CMAKE_MESSAGE_INDENT``：

.. code-block:: cmake

   list(APPEND CMAKE_MESSAGE_INDENT "  ")
   message(STATUS "带缩进的消息")
   list(REMOVE_AT CMAKE_MESSAGE_INDENT -1)

二、跟踪脚本执行
----------------

怀疑某段逻辑被意外执行/变量被意外覆盖时，用 ``--trace`` 回放整个配置过程：

.. code-block:: bash

   cmake -S . -B build --trace --trace-expand --trace-redirect=trace.log
   # --trace            每条执行的命令记一行（文件:行号）
   # --trace-expand     同时展开 ${变量}
   # --trace-format=json-v1  JSON 格式，便于工具处理
   # --trace-redirect   输出到文件，避免淹没在终端里

.. code-block:: text

   trace.log 片段：
   .../CMakeLists.txt:7(set): set(BUILD_TESTS ON)
   .../CMakeLists.txt:12(if): if(BUILD_TESTS)

三、变量诊断：未初始化与未使用
------------------------------

最隐蔽的错误是 ``${VAR}`` 拼写错误——展开成空串不报错。让 CMake 替你盯着：

.. code-block:: bash

   cmake -S . -B build -Wuninitialized            # 4.0~4.3 用 --warn-uninitialized
   cmake -S . -B build -Werror=uninitialized      # 直接当作错误

.. code-block:: text

   CMake Warning (dev) at CMakeLists.txt:9 (message):
     uninitialized variable 'BUILD_TEST'

.. note::

   ``--warn-uninitialized``、``--no-warn-unused-cli`` 这类旧拼写从 4.4 起弃用，统一换成 ``-W`` 系列：``-Wuninitialized``、``-Wno-unused-cli``。4.4 之前的版本仍用旧拼写。

四、查找失败调试
----------------

``find_package`` 找不到库时，按三步走：

.. code-block:: bash

   # 1) 打开查找调试，看每个候选路径的判定过程
   cmake -S . -B build --debug-find-pkg=ZLIB

   # 2) 或在脚本里局部打开
   #    set(CMAKE_FIND_DEBUG_MODE ON) ... set(CMAKE_FIND_DEBUG_MODE OFF)

   # 3) 查看配置日志（3.26+ 起的统一位置）
   less build/CMakeFiles/CMakeConfigureLog.yaml

``CMakeConfigureLog.yaml`` 记录了每次探测的编译器测试、``find_*`` 命中与失败原因，是排查 “找不到库” 的第一手材料。3.26 之前的信息散落在 ``CMakeError.log`` / ``CMakeOutput.log``。

五、cmake_diagnostic：诊断开关的统一入口
----------------------------------------

4.4 起，各类诊断（弃用、未初始化、绝对路径安装……）统一由 ``cmake_diagnostic`` 管理，脚本内即可调整某类诊断的处置动作：

.. code-block:: cmake

   # 4.4+；老版本用 if(COMMAND cmake_diagnostic) 守卫
   if(COMMAND cmake_diagnostic)
       cmake_diagnostic(GET CMD_UNINITIALIZED action)   # 查询当前动作
       message(STATUS "uninitialized 当前动作: ${action}")
       # 把“弃用”诊断升级为错误（IGNORE/WARN/SEND_ERROR/FATAL_ERROR）
       cmake_diagnostic(PROMOTE CMD_DEPRECATED SEND_ERROR)
   endif()

.. csv-table:: 常用诊断类别
   :header: "类别", "默认动作", "含义"

   "CMD_AUTHOR", "WARN", "项目构建系统用法不当（message(AUTHOR_WARNING) 同源）"
   "CMD_DEPRECATED", "WARN", "使用了弃用命令或变量"
   "CMD_UNINITIALIZED", "IGNORE", "引用未初始化变量"
   "CMD_POLICY", "WARN", "策略相关的警告（CMPxxxx）"
   "CMD_UNUSED_CLI", "WARN", "命令行 -D 传入但脚本未使用的变量"
   "CMD_INSTALL_ABSOLUTE_DESTINATION", "WARN", "install() 用了绝对路径 DESTINATION"

六、常见报错速查
----------------

.. csv-table::
   :header: "报错信息", "原因", "处理"

   "Cannot find source file: xxx.cpp", "add_executable 引用的文件不存在或路径拼错", "核对路径；GLOB 场景加 CONFIGURE_DEPENDS 后重新配置"
   "Unknown CMake command \"my_func\"", "函数所在模块未 include，或 CMAKE_MODULE_PATH 没加", "先 include() 再调用"
   "Flow control statements are not properly nested", "if/endforeach/endfunction 没闭合或嵌套错位", "检查括号块配对；多行参数别漏右括号"
   "Target \"app\" links to: math but the target was not found", "链接时目标还没定义，或不在当前目录链", "调整定义顺序；跨目录目标先在父目录创建"
   "Parse error. Function missing ending \")\"", "命令参数跨行时漏了右括号，或引号未闭合", "从报错行向上找未闭合的 \"(\""
   "by not providing \"Find<name>.cmake\" in CMAKE_MODULE_PATH", "find_package 两种模式都没命中", "见 “查找失败调试” 三步法"

七、练习任务
------------

任务 1：在模块里写一段 ``DEBUG`` 级消息，分别用默认与 ``--log-level=DEBUG`` 配置同一项目对比输出

.. code-block:: cmake

   message(DEBUG "只有 DEBUG 级别可见：CMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}")

任务 2：故意引用一个拼写错误的变量，分别用普通配置与 ``-Werror=uninitialized`` 配置，观察行为差异

任务 3：用 ``--trace-expand --trace-redirect`` 抓一次完整配置，在 trace 日志里搜索你的某个缓存变量首次被赋值的位置
