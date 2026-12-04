GitHub Actions 进阶
====================

.. meta::
   :group: 内容与自动化
   :summary: 矩阵构建、依赖缓存、制品传递、密钥与最小权限、条件依赖、并发控制、可复用工作流与环境审批。

基础 workflow 能跑通之后，真实项目还要解决四个问题：**多环境验证、速度、跨 job 传递、安全**。本章按这四条线展开。

一、矩阵构建
------------

一份配置跑多个操作系统与语言版本：

.. code-block:: yaml

   name: Matrix

   on: [push, pull_request]

   jobs:
     test:
       runs-on: ${{ matrix.os }}
       strategy:
         fail-fast: false
         matrix:
           os: [ubuntu-latest, windows-latest, macos-latest]
           node: [18, 20, 22]
           exclude:
             - os: macos-latest
               node: 18
       steps:
         - uses: actions/checkout@v6
         - uses: actions/setup-node@v4
           with:
             node-version: ${{ matrix.node }}
         - run: npm ci
         - run: npm test

``fail-fast: false`` 表示某个组合失败时不取消其他组合——排查兼容性问题时非常有用。``exclude`` 排除不必要的组合，``include`` 可以追加额外变量。矩阵组合数 = 各维度乘积，注意别把额度烧光。

二、依赖缓存
------------

``actions/cache`` 缓存依赖目录，键通常包含锁文件哈希：

.. code-block:: yaml

   - name: Cache npm
     uses: actions/cache@v4
     with:
       path: ~/.npm
       key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
       restore-keys: |
         ${{ runner.os }}-npm-

命中缓存时日志会显示 ``Cache restored from key``，未命中则显示 ``Cache not found``。键设计原则：**操作系统 + 工具 + 锁文件哈希**；锁文件变化时自动换新缓存。

多数 setup action 已内置缓存，例如 ``actions/setup-node@v4`` 的 ``cache: npm``、``actions/setup-python@v5`` 的 ``cache: pip``，优先用它们，少写一层 ``actions/cache``。

三、制品：跨 job 传文件
-----------------------

job 之间默认不共享文件系统。构建产物用 artifact 上传，下游 job 下载：

.. code-block:: yaml

   jobs:
     build:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v6
         - run: npm ci && npm run build
         - uses: actions/upload-artifact@v4
           with:
             name: dist
             path: dist/
             retention-days: 7

     deploy:
       needs: build
       runs-on: ubuntu-latest
       steps:
         - uses: actions/download-artifact@v4
           with:
             name: dist
             path: dist/
         - run: ls -la dist

``upload-artifact@v4`` 起，同一 workflow 内 artifact 名称必须唯一，不能像 v3 那样多个 job 往同名 artifact 追加。需要合并时用 ``merge-multiple: true`` 或分别命名。

四、密钥、变量与 GITHUB_TOKEN
----------------------------

**Secrets** 放在 **Settings → Secrets and variables → Actions**，加密保存，日志自动打码。引用方式：

.. code-block:: yaml

   - name: Deploy
     run: ./deploy.sh
     env:
       API_TOKEN: ${{ secrets.API_TOKEN }}

**Variables**（``vars``）保存非敏感配置，如区域、版本号，不需要加密。

**GITHUB_TOKEN** 是每次运行自动生成的临时令牌，生命周期结束即失效。它的权限由 workflow 的 ``permissions`` 决定：

.. code-block:: yaml

   permissions:
     contents: read
     pull-requests: write
     issues: write

不写 ``permissions`` 时使用仓库默认设置（可能偏宽）。**最小权限**是硬原则：只读代码就只给 ``contents: read``；要评论 PR 才加 ``pull-requests: write``。

.. warning::

   来自 fork 的 PR 默认拿不到 secrets，``GITHUB_TOKEN`` 也是只读的。不要为了“让 fork PR 能部署”而改用 ``pull_request_target`` 并检出 PR 代码——这等于把密钥交给不可信代码，是已被反复利用的供应链攻击入口。

五、条件、依赖与输出
--------------------

``needs`` 控制 job 顺序，``if`` 控制是否执行，``outputs`` 在 job 间传值：

.. code-block:: yaml

   jobs:
     build:
       runs-on: ubuntu-latest
       outputs:
         version: ${{ steps.meta.outputs.version }}
       steps:
         - id: meta
           run: echo "version=1.4.2" >> "$GITHUB_OUTPUT"

     publish:
       needs: build
       if: github.ref == 'refs/heads/main'
       runs-on: ubuntu-latest
       steps:
         - run: echo "Publishing ${{ needs.build.outputs.version }}"

``$GITHUB_OUTPUT`` 是 step 输出文件，每行一个 ``key=value``；多行值用分隔符语法。step 级条件写作 ``if: ${{ ... }}``，job 级通常可省略表达式括号。

六、并发控制
------------

同一分支连续推送时，旧运行应被取消，避免浪费额度与部署竞态：

.. code-block:: yaml

   concurrency:
     group: ci-${{ github.ref }}
     cancel-in-progress: true

部署场景则相反——宁可排队也不要取消：

.. code-block:: yaml

   concurrency:
     group: deploy-production
     cancel-in-progress: false

七、可复用工作流
----------------

把一段 workflow 抽成“被调用”的模板，放在 ``.github/workflows/`` 下：

.. code-block:: yaml

   # .github/workflows/reusable-test.yml
   on:
     workflow_call:
       inputs:
         node-version:
           required: false
           type: string
           default: '20'
       secrets:
         npm-token:
           required: false

   jobs:
     test:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v6
         - uses: actions/setup-node@v4
           with:
             node-version: ${{ inputs.node-version }}
         - run: npm ci
         - run: npm test

调用方：

.. code-block:: yaml

   jobs:
     unit:
       uses: ./.github/workflows/reusable-test.yml
       with:
         node-version: '22'
       secrets:
         npm-token: ${{ secrets.NPM_TOKEN }}

可复用工作流的调用链最多四层（顶层调用方 + 三层可复用工作流）；``secrets: inherit`` 可以把调用方的密钥整体传下去，但会削弱权限边界，谨慎使用。

八、环境与审批
--------------

**Environments**（Settings → Environments）给部署加保护：必需评审人、等待时间、只允许特定分支、环境级密钥。

.. code-block:: yaml

   jobs:
     deploy:
       runs-on: ubuntu-latest
       environment:
         name: production
         url: https://example.com
       steps:
         - run: ./deploy.sh
           env:
             DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}

生产环境配置 Required reviewers 后，job 会停在等待状态，批准后才继续。环境级 secrets 只在对应 job 中可见，比仓库级密钥更细。

九、自托管 Runner
-----------------

公共 Runner 有额度与时长限制，内网部署或特殊硬件可以自建 Runner：**Settings → Actions → Runners → New self-hosted runner**，按页面命令下载并注册。workflow 中用标签选择：

.. code-block:: yaml

   runs-on: [self-hosted, linux, x64, gpu]

自托管 Runner 的安全责任在你自己：它会执行仓库里的任意 workflow 代码，务必只给可信仓库使用，及时更新，隔离敏感网络。

.. tip::

   进阶配置的排查顺序：先看 **Actions** 运行图（job 依赖是否正确），再看失败 job 的 step 日志，最后检查 ``permissions``、secrets 是否在该上下文可见。多数“本地能跑、CI 失败”源于环境差异与权限，而不是代码本身。
