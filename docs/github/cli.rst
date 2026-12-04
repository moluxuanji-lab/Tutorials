GitHub CLI：把手上的活搬到终端
===============================

.. meta::
   :group: 管理与安全
   :summary: 安装并登录 gh，用命令行管理仓库、Issue、PR、Actions 与 Release，掌握 gh api 与别名。

GitHub CLI（``gh``）把网页上的常用操作搬到终端：创建仓库、提 PR、看 CI 日志、发 Release、调 API。它和 ``git`` 分工明确——``git`` 管本地版本历史，``gh`` 管 GitHub 平台对象。

一、安装与认证
--------------

.. code-block:: bash

   # Windows（winget）
   winget install --id GitHub.cli

   # macOS（Homebrew）
   brew install gh

   # Debian / Ubuntu
   sudo apt install gh

   # 其他方式见官方文档
   gh --version

登录与检查状态：

.. code-block:: bash

   gh auth login          # 选择 GitHub.com → HTTPS/SSH → 浏览器或令牌
   gh auth status         # 当前账号、协议、令牌权限
   gh auth logout
   gh auth refresh -s project   # 给现有令牌追加 scope

``gh auth login`` 支持交互式浏览器授权，也支持粘贴 PAT。CI 里通常直接设环境变量：

.. code-block:: bash

   export GH_TOKEN=ghp_xxx
   gh pr list

二、仓库操作
------------

.. code-block:: bash

   gh repo create my-app --public --clone
   gh repo create my-app --private --source=. --remote=origin --push
   gh repo clone OWNER/REPO
   gh repo fork OWNER/REPO --clone
   gh repo view OWNER/REPO --web
   gh repo list OWNER --limit 20
   gh repo edit --description "演示项目" --add-topic demo,cli
   gh repo delete OWNER/REPO --confirm OWNER/REPO

``gh repo create`` 的 ``--source`` 把当前目录作为源，``--push`` 直接推上去；没有 ``--clone`` 时不会在本地创建目录。删除仓库是高危操作，必须带 ``--confirm`` 且名称完全匹配。

三、Issue 与 PR
---------------

.. code-block:: bash

   gh issue create --title "..." --body "..." --label bug
   gh issue list --state open --assignee @me
   gh issue view 42 --web
   gh issue comment 42 --body "已复现"
   gh issue close 42

   gh pr create --base main --head feature/login --fill
   gh pr list --state open
   gh pr view 7 --web
   gh pr diff 7
   gh pr checks 7
   gh pr checkout 7
   gh pr review 7 --approve
   gh pr review 7 --request-changes --body "请补测试"
   gh pr merge 7 --squash --delete-branch
   gh pr merge 7 --auto --merge     # 开启自动合并，等检查通过

``gh pr merge`` 的三种方式分别对应 ``--merge``、``--squash``、``--rebase``；``--admin`` 可绕过分支保护（仅限有管理员权限的账号，慎用）。

四、Actions 与 Release
----------------------

.. code-block:: bash

   gh workflow list
   gh workflow view ci.yml
   gh workflow run ci.yml --ref main
   gh workflow run deploy.yml -f environment=staging

   gh run list --workflow=ci.yml --limit 5
   gh run view 123456789
   gh run view 123456789 --log
   gh run watch 123456789
   gh run rerun 123456789 --failed

   gh release create v1.4.2 --generate-notes
   gh release list
   gh release view v1.4.2
   gh release download v1.4.2 --pattern "*.zip"

``gh run watch`` 会实时刷新运行状态，适合本地等 CI；``--log`` 把完整日志打到终端，排查失败 step 很快。

五、gh api：直接调用 REST/GraphQL
---------------------------------

``gh api`` 自动带上认证，省去手写 header：

.. code-block:: bash

   gh api repos/OWNER/REPO
   gh api repos/OWNER/REPO/issues --field title="New issue" --field body="..."
   gh api repos/OWNER/REPO/pulls/7 --jq '.state'
   gh api graphql -f query='
     query {
       viewer { login }
     }'

常用参数：

.. csv-table:: gh api 参数
   :header: "参数", "作用"

   "``--jq`` / ``-q``", "用 jq 表达式筛选输出"
   "``--field`` / ``-f``", "添加字符串字段（POST/PATCH）"
   "``--raw-field``", "不转义的原始字段"
   "``--method`` / ``-X``", "指定 HTTP 方法"
   "``--paginate``", "自动翻页，合并结果"
   "``--cache``", "缓存响应，减少重复请求"

分页示例：

.. code-block:: bash

   gh api --paginate repos/OWNER/REPO/issues --jq '.[].title'

六、别名与扩展
--------------

.. code-block:: bash

   gh alias set pv 'pr view'
   gh alias set bugs 'issue list --label bug'
   gh alias list
   gh pv 7                 # 等价于 gh pr view 7

   gh extension install owner/gh-extension
   gh extension list
   gh extension upgrade --all

``gh config`` 可以设置默认编辑器、协议、分页行为：

.. code-block:: bash

   gh config set editor "code --wait"
   gh config set git_protocol ssh
   gh config list

七、常用命令速查
----------------

.. csv-table:: gh 高频命令
   :header: "命令", "作用"

   "``gh auth status``", "查看登录状态"
   "``gh repo create``", "创建仓库"
   "``gh repo clone``", "克隆仓库"
   "``gh pr create``", "创建 PR"
   "``gh pr checkout``", "把 PR 拉到本地"
   "``gh pr checks``", "查看 CI 检查"
   "``gh pr merge``", "合并 PR"
   "``gh issue create``", "创建 Issue"
   "``gh workflow run``", "手动触发 workflow"
   "``gh run watch``", "实时查看运行"
   "``gh release create``", "创建 Release"
   "``gh api``", "调用 API"

.. tip::

   记不住参数时，``gh <命令> --help`` 永远是最新、最准确的说明；本教程核对的是 ``gh 2.105`` 的参数集，升级后个别参数可能增删。
