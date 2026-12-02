GitHub Actions
==============

.. meta::
   :group: 实战与测验
   :summary: 理解 Workflow、Event、Job、Step、Action、Runner 核心概念，掌握触发事件、环境变量、Secrets、矩阵构建与常用 Actions，用五个实战示例搭建自动化流程。

GitHub Actions 是 GitHub 内置的自动化平台，允许你在代码仓库中直接定义并运行自动化流程，无需借助任何外部 CI/CD 工具。

常见的用途包括：代码推送后自动运行测试、合并 PR 后自动部署到服务器、定时执行数据抓取脚本等。

GitHub Actions 对**公开仓库完全免费**，私有仓库每月有 2,000 分钟的免费额度。

一、核心概念
------------

在开始编写配置文件之前，需要先理解以下几个核心概念，它们之间的层级关系如下：

.. code-block:: text

   仓库（Repository）
   └── Workflow（工作流）          ← 一个 .yml 文件 = 一个 Workflow
       ├── Event（触发事件）        ← 什么情况下启动这个 Workflow，如 push、PR
       └── Job（作业）× N          ← 一个 Workflow 可以包含多个并行或串行的 Job
           ├── Runner（运行器）     ← 执行 Job 的服务器，如 ubuntu-latest
           └── Step（步骤）× N     ← Job 内按顺序执行的一系列操作
               ├── Action          ← 可复用的封装好的操作，如 actions/checkout
               └── Run             ← 直接执行 Shell 命令

.. csv-table:: 核心概念一览
   :header: "概念", "说明", "类比"

   "**Workflow（工作流）**", "整个自动化流程，由一个 ``.yml`` 文件定义，存放在 ``.github/workflows/`` 目录下", "一份完整的工作计划书"
   "**Event（事件）**", "触发 Workflow 运行的条件，如代码推送、创建 PR、定时任务等", "计划书的启动条件"
   "**Job（作业）**", "Workflow 中的一个独立任务单元，每个 Job 运行在独立的虚拟机上，多个 Job 默认并行执行", "计划书中的一个章节"
   "**Step（步骤）**", "Job 内按顺序执行的最小操作单元，可以是一条 Shell 命令，也可以是一个 Action", "章节中的每一个具体步骤"
   "**Action（动作）**", "可复用的封装好的操作，来自 GitHub 官方、第三方或自己编写，通过 ``uses`` 引用", "现成的工具模板"
   "**Runner（运行器）**", "执行 Job 的服务器，GitHub 提供 Ubuntu、Windows、macOS 三种托管环境", "执行计划的工作人员"

二、创建第一个 Workflow
------------------------

**1、目录结构**

所有 Workflow 文件必须存放在仓库根目录的 ``.github/workflows/`` 文件夹下，文件名以 ``.yml`` 或 ``.yaml`` 结尾，文件名可以自定义：

.. code-block:: text

   your-repo/
   ├── .github/
   │   └── workflows/
   │       ├── ci.yml          ← 持续集成流程（如运行测试）
   │       ├── deploy.yml      ← 部署流程
   │       └── scheduled.yml   ← 定时任务
   ├── src/
   ├── package.json
   └── README.md

一个仓库可以有多个 Workflow 文件，它们相互独立，分别由各自定义的事件触发。

**2、最简单的 Workflow**

下面是一个最基础的示例：每次向仓库推送代码时，打印一行"Hello, GitHub Actions！"（YAML 已通过语法校验）：

.. code-block:: yaml
   # .github/workflows/hello.yml
   name: Hello World                  # Workflow 的名称，显示在 GitHub Actions 页面上
   on: push                           # 触发条件：任意分支有代码推送时触发
   jobs:                              # 定义所有 Job
     say-hello:                       # Job 的 ID（自定义名称，同一 Workflow 内唯一）
       name: 打印问候语                # Job 的显示名称（可选，不填则显示 Job ID）
       runs-on: ubuntu-latest        # 运行环境：GitHub 提供的 Ubuntu 虚拟机
       steps:                         # 该 Job 下的所有步骤，按顺序执行
         - name: 打印消息              # Step 的名称（可选，用于在日志中标识该步骤）
           run: echo "Hello, GitHub Actions！"   # 直接执行 Shell 命令

.. note::

   YAML 文件对缩进非常敏感，必须使用**空格**缩进，不能使用 Tab 键。建议使用 VS Code 并安装 YAML 插件，可以实时检测格式错误。

三、触发事件（on）
-------------------

``on`` 字段定义哪些事件会触发这个 Workflow，可以是单个事件，也可以是多个事件的组合。

**1、常用触发事件**

.. csv-table:: 常用触发事件
   :header: "事件", "触发时机", "常见用途"

   "``push``", "有代码被推送到仓库时", "运行测试、代码检查"
   "``pull_request``", "创建或更新 Pull Request 时", "PR 合并前的自动审查、测试"
   "``schedule``", "按 Cron 表达式定时触发", "定时备份、定时数据抓取"
   "``workflow_dispatch``", "在 GitHub 网页上手动触发", "按需部署、手动执行脚本"
   "``release``", "发布新版本（创建 Release）时", "自动打包、发布到生产环境"
   "``workflow_call``", "被其他 Workflow 调用时", "复用公共流程（如公共测试流程）"

**2、指定分支或路径过滤**

.. code-block:: yaml
   on:
     push:
       branches:
         - main              # 只在推送到 main 分支时触发
         - develop           # 或者推送到 develop 分支时触发
         - 'release/**'      # 或者推送到任何 release/ 开头的分支时触发
         #                   # ** 匹配任意层级字符
       paths:
         - 'src/**'          # 进一步过滤：只有 src/ 目录下的文件发生变化时才触发
         - 'package.json'    # 或者 package.json 文件发生变化时触发
         #                   # 同一列表内多个模式是“或”；branches 与 paths 之间是“与”
     pull_request:
       branches:
         - main              # 只在目标分支为 main 的 PR 上触发
       types:
         - opened            # PR 被创建时
         - synchronize       # PR 有新的提交推入时
         - reopened          # PR 被重新打开时

**3、定时触发（schedule）**

使用标准的 Cron 表达式定义执行时间，时区为 UTC（北京时间 = UTC+8，需换算）：

.. code-block:: yaml
   on:
     schedule:
       # Cron 格式：分 时 日 月 星期
       - cron: '0 2 * * *'      # 每天 UTC 02:00（即北京时间 10:00）执行一次
       - cron: '0 9 * * 1'      # 每周一 UTC 09:00（即北京时间 17:00）执行一次
       - cron: '*/30 * * * *'   # 每 30 分钟执行一次
   # 常用 Cron 表达式速查：
   # '0 0 * * *'    每天午夜（UTC 00:00）
   # '0 * * * *'    每小时整点
   # '0 0 * * 0'    每周日午夜
   # '0 0 1 * *'    每月 1 号午夜

**4、手动触发（workflow_dispatch）**

``workflow_dispatch`` 允许在 GitHub 网页的 Actions 标签页中手动点击按钮启动 Workflow，还可以定义输入参数：

.. code-block:: yaml
   on:
     workflow_dispatch:
       inputs:
         environment:             # 输入参数的名称
           description: '部署目标环境'
           required: true
           default: 'staging'
           type: choice           # 参数类型：choice（下拉选择）
           options:
             - staging
             - production
         run_tests:
           description: '是否运行测试'
           required: false
           type: boolean          # 参数类型：boolean（勾选框）
           default: true
   jobs:
     deploy:
       runs-on: ubuntu-latest
       steps:
         - name: 显示部署参数
           run: |
             echo "目标环境：${{ inputs.environment }}"
             echo "运行测试：${{ inputs.run_tests }}"

四、Jobs 与 Steps 详解
----------------------

**1、Job 的基本结构**

.. code-block:: yaml
   jobs:
     build:                        # Job ID，同一 Workflow 中必须唯一
       name: 构建项目              # Job 的显示名称（可选）
       runs-on: ubuntu-latest      # 运行环境（必填）
       # 可选：为整个 Job 设置环境变量，Job 内所有 Step 都可以访问
       env:
         NODE_ENV: production
         APP_PORT: 8080
       # 可选：设置超时时间（分钟），超时后 Job 自动取消
       timeout-minutes: 30
       steps:
         # Step 写法一：使用 Action（用 uses 引用）
         - name: 拉取代码
           uses: actions/checkout@v4
         # Step 写法二：执行 Shell 命令（用 run 指定）
         - name: 输出 Node 版本
           run: node --version
         # Step 写法三：执行多行 Shell 命令（用 | 表示多行）
         - name: 安装依赖并构建
           run: |
             npm install
             npm run build
             echo "构建完成"

**2、运行环境（runs-on）**

GitHub 提供以下免费的托管运行器：

.. csv-table:: 常用 Runner
   :header: "标签", "操作系统", "说明"

   "``ubuntu-latest``", "Ubuntu（最新 LTS）", "最常用，速度快，免费额度消耗少，推荐优先使用"
   "``ubuntu-22.04``", "Ubuntu 22.04", "指定固定版本，避免因 latest 升级引入不兼容"
   "``windows-latest``", "Windows Server（最新）", "用于需要 Windows 环境的测试或构建"
   "``macos-latest``", "macOS（最新）", "用于 iOS/macOS 应用构建，消耗免费额度最快（约为 Ubuntu 的 10 倍）"

**3、Job 之间的依赖（needs）**

默认情况下，多个 Job 并行运行。使用 ``needs`` 可以设置 Job 的执行顺序，形成串行依赖关系：

.. code-block:: yaml
   jobs:
     test:                        # 第一步：运行测试
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - run: npm test
     build:                       # 第二步：构建项目
       runs-on: ubuntu-latest
       needs: test                # 必须等 test Job 成功完成后才执行
       steps:
         - uses: actions/checkout@v4
         - run: npm run build
     deploy:                      # 第三步：部署
       runs-on: ubuntu-latest
       needs: [test, build]       # 必须等 test 和 build 都成功完成后才执行
       steps:
         - run: echo "开始部署..."
   # 执行顺序：test → build → deploy（串行）
   # 如果去掉 needs，则三个 Job 会同时并行执行

**4、条件执行（if）**

通过 ``if`` 可以控制 Job 或 Step 是否执行，常用于区分分支、判断上一步是否成功等：

.. code-block:: yaml
   jobs:
     deploy:
       runs-on: ubuntu-latest
       # if 写在 Job 级别：整个 Job 只在推送到 main 分支时才运行
       if: github.ref == 'refs/heads/main'
       steps:
         - uses: actions/checkout@v4
         - name: 部署到生产环境
           run: ./deploy.sh
         # if 也可以写在 Step 级别
         - name: 发送成功通知
           if: success()          # 所有前置 Step 都成功时执行
           run: echo "部署成功，发送通知"
         - name: 发送失败通知
           if: failure()          # 任意 Step 失败时执行
           run: echo "部署失败，发送告警"
         - name: 总是执行的清理步骤
           if: always()           # 无论成功失败都执行（常用于清理）
           run: rm -rf ./tmp

五、环境变量与 Secrets
----------------------

**1、环境变量（env）**

环境变量可以在 Workflow 的三个层级定义，作用范围依次缩小：

.. code-block:: yaml
   # 层级一：Workflow 级别（所有 Job 和 Step 都可以访问）
   env:
     APP_NAME: my-app
     NODE_VERSION: '18'
   jobs:
     build:
       runs-on: ubuntu-latest
       # 层级二：Job 级别（当前 Job 内所有 Step 可以访问）
       env:
         BUILD_MODE: production
       steps:
         - name: 显示环境变量
           # 层级三：Step 级别（只有当前 Step 可以访问）
           env:
             STEP_VAR: hello
           run: |
             echo "应用名称：$APP_NAME"         # 访问 Workflow 级别变量
             echo "构建模式：$BUILD_MODE"        # 访问 Job 级别变量
             echo "步骤变量：$STEP_VAR"          # 访问 Step 级别变量
             echo "Node 版本：$NODE_VERSION"

**2、GitHub 内置变量（github 上下文）**

GitHub Actions 提供了一组内置的上下文变量，可以在任意位置通过 ``${{ }}`` 语法引用：

.. code-block:: yaml
   steps:
     - name: 打印常用内置变量
       run: |
         echo "仓库名称：${{ github.repository }}"     # 如：your-user/your-repo
         echo "触发事件：${{ github.event_name }}"      # 如：push、pull_request
         echo "当前分支：${{ github.ref_name }}"        # 如：main、develop
         echo "提交 SHA：${{ github.sha }}"             # 当前提交的完整哈希
         echo "提交者：${{ github.actor }}"              # 触发者的用户名
         echo "工作目录：${{ github.workspace }}"        # 代码检出后所在的目录
         echo "运行 ID：${{ github.run_id }}"           # 本次运行的唯一 ID
         echo "运行编号：${{ github.run_number }}"       # 第几次执行

**3、Secrets（敏感信息管理）**

密码、API 密钥、服务器地址等敏感信息**不能直接写在 yml 文件中**（因为代码是公开的），必须存储在 GitHub 仓库的 Secrets 中。

设置步骤：进入仓库页面 → **Settings** → **Secrets and variables** → **Actions** → 点击 **New repository secret**，填写名称和值后保存。

.. code-block:: yaml
   steps:
     # 在 Step 中通过 ${{ secrets.密钥名称 }} 引用已设置的 Secret
     # Secret 的值在日志中会自动被 *** 遮盖，不会泄露
     - name: 部署到服务器
       env:
         SSH_KEY: ${{ secrets.SSH_PRIVATE_KEY }}     # 服务器 SSH 私钥
         SERVER_IP: ${{ secrets.DEPLOY_SERVER_IP }}  # 服务器 IP 地址
       run: |
         echo "$SSH_KEY" > ~/.ssh/id_rsa
         chmod 600 ~/.ssh/id_rsa
         ssh user@$SERVER_IP "cd /app && git pull && pm2 restart all"
     # GitHub 自动提供 GITHUB_TOKEN，用于操作本仓库，无需手动创建
     - name: 推送变更到仓库
       run: |
         git config user.name "github-actions[bot]"
         git config user.email "github-actions[bot]@users.noreply.github.com"
         git add .
         git commit -m "自动更新 [skip ci]"
         git push
       env:
         GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

六、常用 Actions 介绍
----------------------

GitHub 官方及社区提供了大量开箱即用的 Action，通过 ``uses: action名称@版本`` 引用，可以避免重复编写常见操作。

**1、actions/checkout（拉取代码）**

几乎所有 Workflow 的第一步都是拉取仓库代码：

.. code-block:: yaml
   steps:
     # 最基础的用法：拉取当前分支的最新代码到工作目录
     - uses: actions/checkout@v4
     # 高级用法：通过 with 传入参数进行定制
     - uses: actions/checkout@v4
       with:
         ref: develop             # 拉取指定分支（默认拉取触发事件所在的分支）
         fetch-depth: 0           # 拉取完整的 git 历史（默认只拉取最新一次提交）
         submodules: true          # 同时初始化并更新 git 子模块

**2、actions/setup-node（配置 Node.js 环境）**

.. code-block:: yaml
   steps:
     - uses: actions/checkout@v4
     - name: 配置 Node.js 环境
       uses: actions/setup-node@v4
       with:
         node-version: '20'       # 指定 Node.js 版本
     # 配置完成后，npm 和 node 命令即可直接使用
     - run: node --version
     - run: npm install
     - run: npm test

**3、actions/setup-python（配置 Python 环境）**

.. code-block:: yaml
   steps:
     - uses: actions/checkout@v4
     - name: 配置 Python 环境
       uses: actions/setup-python@v5
       with:
         python-version: '3.11'   # 指定 Python 版本
     - name: 安装依赖
       run: pip install -r requirements.txt
     - name: 运行测试
       run: pytest tests/

**4、actions/cache（缓存依赖加速构建）**

每次 Workflow 运行时都重新下载依赖会很慢。使用 cache Action 可以将依赖缓存起来，下次运行时直接使用缓存，大幅缩短构建时间：

.. code-block:: yaml
   steps:
     - uses: actions/checkout@v4
     - uses: actions/setup-node@v4
       with:
         node-version: '20'
     - name: 缓存 node_modules
       uses: actions/cache@v4
       with:
         path: ~/.npm                      # 指定要缓存的目录
         key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
         # key：缓存的唯一标识符
         # hashFiles('**/package-lock.json')：根据 lock 文件内容生成哈希值
         # lock 文件不变则 key 不变，直接命中缓存；有变化则重新安装依赖
         restore-keys: |
           ${{ runner.os }}-node-
         # restore-keys：当 key 未命中时的降级匹配策略
     - run: npm ci                 # npm ci 比 npm install 更适合 CI 场景，更快更严格
     - run: npm test

**5、actions/upload-artifact / download-artifact（Job 间传递文件）**

不同 Job 运行在独立的虚拟机上，文件不能直接共享。通过 artifact（产物）可以将一个 Job 的输出文件传递给另一个 Job：

.. code-block:: yaml
   jobs:
     build:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - run: npm install && npm run build    # 构建产物输出到 ./dist 目录
         - name: 上传构建产物
           uses: actions/upload-artifact@v4
           with:
             name: dist-files                   # 产物的名称（下载时引用）
             path: ./dist                       # 要上传的目录或文件路径
             retention-days: 7                  # 产物保留天数（最长 90 天）
     deploy:
       runs-on: ubuntu-latest
       needs: build                             # 等 build Job 完成后再执行
       steps:
         - name: 下载构建产物
           uses: actions/download-artifact@v4
           with:
             name: dist-files                   # 与上传时的名称一致
             path: ./dist
         - name: 部署文件
           run: rsync -avz ./dist/ user@server:/var/www/html/

七、矩阵构建（Matrix）
----------------------

矩阵构建允许你用一份 Job 配置同时在多个环境下并行运行，常用于跨版本、跨操作系统的兼容性测试：

.. code-block:: yaml
   jobs:
     test:
       name: 测试 Node ${{ matrix.node-version }} on ${{ matrix.os }}
       runs-on: ${{ matrix.os }}
       strategy:
         matrix:
           os: [ubuntu-latest, windows-latest, macos-latest]   # 3 个操作系统
           node-version: ['18', '20', '22']                      # 3 个 Node 版本
           # 以上组合共产生 3 × 3 = 9 个并行 Job
           fail-fast: false
           # 默认 true：一个 Job 失败后取消其余所有 Job
           # 设为 false：即使某个组合失败，其他组合继续运行，方便看到全部结果
       steps:
         - uses: actions/checkout@v4
         - name: 配置 Node.js ${{ matrix.node-version }}
           uses: actions/setup-node@v4
           with:
             node-version: ${{ matrix.node-version }}   # 引用矩阵变量
         - run: npm ci
         - run: npm test

高级用法：通过 ``exclude`` 排除某些不需要的组合，通过 ``include`` 追加特殊配置：

.. code-block:: yaml
   strategy:
     matrix:
       os: [ubuntu-latest, windows-latest]
       node-version: ['18', '20']
       exclude:
         - os: windows-latest
           node-version: '18'     # 排除 windows + Node 18 这个组合
       include:
         - os: ubuntu-latest
           node-version: '20'
           experimental: true      # 为特定组合追加额外变量

八、实战示例
------------

**示例一：Node.js 项目 CI（自动测试）**

每次推送代码或创建 PR 时，自动安装依赖、运行代码检查和测试：

.. code-block:: yaml
   # .github/workflows/ci.yml
   name: Node.js CI
   on:
     push:
       branches: [main, develop]
     pull_request:
       branches: [main]
   jobs:
     test:
       name: 代码检查与测试
       runs-on: ubuntu-latest
       steps:
         - name: 拉取代码
           uses: actions/checkout@v4
         - name: 配置 Node.js 环境
           uses: actions/setup-node@v4
           with:
             node-version: '20'
             cache: 'npm'        # setup-node 内置缓存支持，比单独用 cache Action 更简洁
         - name: 安装依赖
           run: npm ci          # 严格按照 package-lock.json 安装，适合 CI
         - name: 运行代码检查（ESLint）
           run: npm run lint
         - name: 运行单元测试
           run: npm test -- --coverage
         - name: 上传覆盖率报告
           uses: actions/upload-artifact@v4
           if: always()         # 测试失败也上传报告，方便查看原因
           with:
             name: coverage-report
             path: ./coverage

**示例二：Python 项目 CI**

.. code-block:: yaml
   # .github/workflows/python-ci.yml
   name: Python CI
   on:
     push:
       branches: [main]
     pull_request:
   jobs:
     test:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - name: 配置 Python 环境
           uses: actions/setup-python@v5
           with:
             python-version: '3.11'
             cache: 'pip'
         - name: 安装依赖
           run: |
             python -m pip install --upgrade pip
             pip install -r requirements.txt
             pip install flake8 pytest
         - name: 运行代码格式检查（flake8）
           run: |
             # 检查语法错误和未定义变量，发现问题直接报错退出
             flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
             # 检查代码风格（最大行长 120），只统计不报错退出
             flake8 . --count --max-line-length=120 --statistics
         - name: 运行测试
           run: pytest tests/ -v

**示例三：构建并推送 Docker 镜像**

.. code-block:: yaml
   # .github/workflows/docker.yml
   name: 构建并推送 Docker 镜像
   on:
     push:
       branches: [main]
       tags:
         - 'v*'                # 推送 v 开头的 tag 时触发，如 v1.0.0
   jobs:
     docker:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         # 官方 Docker 元数据 Action 自动生成镜像标签
         # 如推送 tag v1.2.3 时，自动生成 1.2.3、1.2、1、latest 等多个标签
         - name: 提取 Docker 元数据（镜像标签等）
           id: meta              # 为此 Step 设置 ID，供后续 Step 引用其输出
           uses: docker/metadata-action@v5
           with:
             images: your-dockerhub-username/your-image-name
         - name: 登录 Docker Hub
           uses: docker/login-action@v3
           with:
             username: ${{ secrets.DOCKERHUB_USERNAME }}
             password: ${{ secrets.DOCKERHUB_TOKEN }}   # 用 Access Token 更安全
         - name: 构建并推送镜像
           uses: docker/build-push-action@v5
           with:
             context: .                          # Dockerfile 所在目录
             push: true                          # 构建完成后推送到 Registry
             tags: ${{ steps.meta.outputs.tags }}     # 引用 meta Step 生成的标签
             labels: ${{ steps.meta.outputs.labels }}

**示例四：构建后自动部署到服务器**

.. code-block:: yaml
   # .github/workflows/deploy.yml
   name: 构建并部署
   on:
     push:
       branches: [main]          # 只有推送到 main 分支才触发部署
   jobs:
     build-and-deploy:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
           with:
             node-version: '20'
             cache: 'npm'
         - name: 安装依赖并构建
           run: |
             npm ci
             npm run build       # 构建产物输出到 ./dist 目录
         - name: 通过 SSH 部署到服务器
           uses: appleboy/ssh-action@v1.0.3   # 第三方 SSH Action
           with:
             host: ${{ secrets.SERVER_HOST }}
             username: ${{ secrets.SERVER_USER }}
             key: ${{ secrets.SSH_PRIVATE_KEY }}
             port: 22
             script: |
               cd /var/www/my-app
               git pull origin main
               npm ci --production
               pm2 restart my-app
               echo "部署完成：$(date)"

**示例五：定时任务（自动备份数据库）**

.. code-block:: yaml
   # .github/workflows/backup.yml
   name: 定时备份数据库
   on:
     schedule:
       - cron: '0 2 * * *'          # 每天 UTC 02:00（北京时间 10:00）执行
     workflow_dispatch:             # 同时支持手动触发，方便临时备份
   jobs:
     backup:
       runs-on: ubuntu-latest
       steps:
         - name: 通过 SSH 执行备份脚本
           uses: appleboy/ssh-action@v1.0.3
           with:
             host: ${{ secrets.SERVER_HOST }}
             username: ${{ secrets.SERVER_USER }}
             key: ${{ secrets.SSH_PRIVATE_KEY }}
             script: |
               TIMESTAMP=$(date +%Y%m%d_%H%M%S)
               BACKUP_FILE="/backup/db_$TIMESTAMP.sql"
               # 执行数据库备份
               mysqldump -u root -p${{ secrets.DB_PASSWORD }} my_database > $BACKUP_FILE
               # 压缩备份文件
               gzip $BACKUP_FILE
               # 删除 30 天前的旧备份文件，避免磁盘占满
               find /backup -name "*.sql.gz" -mtime +30 -delete
               echo "备份完成：${BACKUP_FILE}.gz"

九、调试技巧
------------

**1、开启 Debug 日志**

当 Workflow 运行失败但日志信息不够时，可以开启详细调试模式。方法：进入仓库 **Settings → Secrets and variables → Actions**，添加以下两个 Secret（值均设为 ``true``）：

* ``ACTIONS_RUNNER_DEBUG``：开启运行器详细日志
* ``ACTIONS_STEP_DEBUG``：开启每个 Step 的详细调试日志

**2、打印上下文信息辅助排查**

.. code-block:: yaml
   steps:
     - name: 打印上下文信息（排查问题临时加入）
       run: |
         echo "=== github 上下文 ==="
         echo '${{ toJson(github) }}'     # toJson() 把对象格式化为 JSON 字符串
         echo "=== env 上下文 ==="
         echo '${{ toJson(env) }}'
         echo "=== job 上下文 ==="
         echo '${{ toJson(job) }}'

**3、本地测试 Workflow（使用 act）**

每次推送代码才能测试 Workflow 效率很低。``act`` 是一个开源工具，可以在本地模拟运行 GitHub Actions：

.. code-block:: bash

   # 安装 act（需要本地已安装 Docker）
   # macOS
   brew install act
   # Linux
   curl https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash

   # 在仓库根目录运行所有 Workflow
   act

   # 只运行指定事件触发的 Workflow
   act push

   # 只运行指定的 Job
   act -j build

.. note::

   本地测试时，``act`` 会使用 Docker 容器模拟 GitHub 运行环境，但部分 Action（如 ``actions/cache``）在本地模拟时效果可能与真实环境有差异，最终结果以 GitHub 上实际运行为准。

十、常见问题与注意事项
----------------------

**1、权限问题（Permission denied）**

如果 Workflow 需要向仓库推送代码或操作 Issues，需要在配置文件中显式声明权限：

.. code-block:: yaml
   # 在 Workflow 顶层或 Job 级别设置权限
   permissions:
     contents: write          # 允许读写仓库内容（代码、文件）
     issues: write            # 允许创建和修改 Issues
     pull-requests: write     # 允许操作 Pull Requests
   # 最小权限原则：只开放实际需要的权限，其余默认为 read 或 none

**2、避免 Workflow 循环触发**

如果 Workflow 会自动向仓库推送代码，可能触发新的 push 事件，导致无限循环。解决方法：在自动提交的 commit message 中加入 ``[skip ci]`` 关键字，GitHub 会跳过该次提交的 Workflow 触发：

.. code-block:: bash

   git commit -m "自动格式化代码 [skip ci]"

**3、YAML 特殊字符转义**

在 ``run`` 字段的 Shell 命令中使用 ``${{ }}`` 表达式时，如果表达式包含冒号（``:``）等 YAML 特殊字符，需要用引号包裹整个值，或改为先赋值给环境变量再使用：

.. code-block:: yaml
   steps:
     # 不推荐：${{ }} 表达式直接嵌入复杂命令，可能引发 YAML 解析错误
     # - run: echo ${{ github.event.pull_request.title }}
     # 推荐：先把值赋给环境变量，再在 Shell 中使用环境变量
     - name: 打印 PR 标题
       env:
         PR_TITLE: ${{ github.event.pull_request.title }}
       run: echo "PR 标题：$PR_TITLE"

更多完整文档请参考官方文档：`https://docs.github.com/zh/actions <https://docs.github.com/zh/actions>`_

.. tip::

   Workflow 文件本质上就是一段 YAML。动手实践最快的方式：在自己的仓库里建一个 ``.github/workflows/hello.yml``，把本章第二节的“最简单的 Workflow”原样粘进去并推送，30 秒后到 Actions 标签页就能看到第一次运行结果。
