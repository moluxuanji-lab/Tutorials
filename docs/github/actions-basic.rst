GitHub Actions 基础
====================

.. meta::
   :group: 内容与自动化
   :summary: 理解 workflow、job、step、runner、action 的关系，写出第一个 CI 工作流并学会看日志排错。

GitHub Actions 是平台内置的 CI/CD：仓库里放一个 YAML 文件，GitHub 就会在指定事件发生时，分配一台 Runner 执行你定义的步骤。跑测试、构建镜像、发版、定时抓取数据，都可以用它完成。

一、五个核心概念
----------------

.. csv-table:: Actions 概念
   :header: "概念", "说明", "例子"

   "Workflow", "一个 YAML 文件，一套自动化流程", "``.github/workflows/ci.yml``"
   "Event", "触发 workflow 的事件", "``push``、``pull_request``、``schedule``"
   "Job", "workflow 里的一组步骤，默认并行", "``test``、``build``、``deploy``"
   "Step", "job 内顺序执行的最小单元", "``run: npm test`` 或 ``uses: actions/checkout@v6``"
   "Runner", "执行 job 的机器", "``ubuntu-latest``、``windows-latest``、自托管"

Step 有两种写法：``run`` 执行 shell 命令，``uses`` 调用现成的 Action（Marketplace 或仓库内的 action）。同一个 job 的 step 共享工作目录与进程环境；不同 job 默认跑在不同 Runner 上，需要显式传文件或开服务。

二、官方 Quickstart
-------------------

GitHub Docs 的快速入门示例（官方示例，未在本地复跑）：

.. code-block:: yaml

   name: GitHub Actions Demo
   run-name: ${{ github.actor }} is testing out GitHub Actions 🚀
   on: [push]
   jobs:
     Explore-GitHub-Actions:
       runs-on: ubuntu-latest
       steps:
         - run: echo "🎉 The job was automatically triggered by a ${{ github.event_name }} event."
         - run: echo "🐧 This job is now running on a ${{ runner.os }} server hosted by GitHub!"
         - run: echo "🔎 The name of your branch is ${{ github.ref }} and your repository is ${{ github.repository }}."
         - name: Check out repository code
           uses: actions/checkout@v6
         - run: echo "💡 The ${{ github.repository }} repository has been cloned to the runner."
         - run: echo "🖥️ The workflow is now ready to test your code on the runner."
         - name: List files in the repository
           run: |
             ls ${{ github.workspace }}
         - run: echo "🍏 This job's status is ${{ job.status }}."

把它保存为 ``.github/workflows/demo.yml``，推送到仓库，**Actions** 标签页就会出现一次运行记录。点进 job 可以展开每个 step 的日志。

三、一个可用的 Node.js CI
-------------------------

官方 Quickstart 只演示流程，真实项目需要装依赖、跑测试。下面这份配置经过 YAML 语法校验（``js-yaml`` 解析通过），逻辑与 GitHub 官方 Node 模板一致：

.. code-block:: yaml

   name: CI

   on:
     push:
       branches: [main]
     pull_request:
       branches: [main]

   permissions:
     contents: read

   jobs:
     test:
       runs-on: ubuntu-latest
       steps:
         - name: Checkout
           uses: actions/checkout@v6

         - name: Setup Node.js
           uses: actions/setup-node@v4
           with:
             node-version: 22
             cache: npm

         - name: Install dependencies
           run: npm ci

         - name: Run tests
           run: npm test

关键点：

* ``on`` 同时监听 ``push`` 与 ``pull_request``，PR 也会跑检查。
* ``permissions`` 只给读代码权限，默认的最小权限原则。
* ``cache: npm`` 让 ``setup-node`` 缓存 npm 下载目录，第二次运行明显更快。
* ``npm ci`` 按 ``package-lock.json`` 精确安装，比 ``npm install`` 更适合 CI。

四、触发事件与常用键
--------------------

.. code-block:: yaml

   on:
     push:
       branches: [main, 'release/**']
       paths-ignore: ['docs/**']
     pull_request:
       types: [opened, synchronize, reopened]
     schedule:
       - cron: '0 8 * * 1'      # 每周一 08:00 UTC
     workflow_dispatch:          # 允许网页/CLI 手动触发

常用上下文变量：

.. csv-table:: 常用上下文
   :header: "表达式", "含义"

   "``${{ github.repository }}``", "``owner/repo``"
   "``${{ github.ref }}``", "如 ``refs/heads/main``"
   "``${{ github.sha }}``", "触发提交的 SHA"
   "``${{ github.actor }}``", "触发者用户名"
   "``${{ github.event_name }}``", "事件名，如 ``push``"
   "``${{ runner.os }}``", "Runner 操作系统"
   "``${{ secrets.MY_TOKEN }}``", "仓库/组织密钥"
   "``${{ vars.MY_VAR }}``", "仓库/组织变量"

.. warning::

   ``schedule`` 使用 **UTC**，不是北京时间。``0 8 * * 1`` 是周一 08:00 UTC，即北京时间 16:00。定时任务在仓库默认分支上运行，且仓库长期无活动时可能被自动暂停。

五、查看运行与排错
------------------

**Actions** 标签页左侧是 workflow 列表，右侧是运行记录。点进一次运行可以看到：

* 触发事件、分支、提交、耗时；
* 每个 job 的状态与依赖关系；
* 每个 step 的实时日志，可展开原始日志或下载日志包；
* 失败 step 的错误摘要与重跑按钮（**Re-run jobs** / **Re-run failed jobs**）。

常见失败原因：

.. csv-table:: CI 排错表
   :header: "现象", "可能原因", "处理"

   "``Permission denied``", "``GITHUB_TOKEN`` 权限不足", "在 workflow 加 ``permissions``"
   "``command not found``", "Runner 没装该工具", "加 setup action 或 ``apt-get install``"
   "依赖安装超时", "没有缓存或网络问题", "启用 cache，检查锁文件"
   "PR 来自 fork 时密钥为空", "Fork PR 不暴露 secrets", "改用 ``pull_request_target`` 需谨慎，或要求维护者触发"
   "YAML 不生效", "缩进错误 / 文件不在 ``.github/workflows``", "用 YAML 校验器检查，确认路径"

六、Marketplace 与版本固定
--------------------------

Marketplace 上有大量现成 Action。引用格式：

.. code-block:: yaml

   - uses: actions/checkout@v6
   - uses: actions/setup-node@v4
   - uses: docker/build-push-action@v6

``@`` 后面可以是标签、分支或完整 commit SHA。**生产仓库建议固定到完整 SHA**，因为标签可以被移动，SHA 不会：

.. code-block:: yaml

   - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683  # v4.2.2

同时开启 **Settings → Actions → General → Require actions to be pinned to a full-length commit SHA**，可以把“建议”变成“强制”。

.. tip::

   第一次写 workflow，先用 ``workflow_dispatch`` 手动触发，确认步骤能跑通，再挂到 ``push`` 与 ``pull_request`` 上。否则每次提交都失败，会掩盖真正的问题。
