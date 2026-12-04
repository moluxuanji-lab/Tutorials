综合实战与测验
===============

.. meta::
   :group: 实战与测验
   :summary: 把分支、PR、Actions、Pages 与 Release 串成一条完整链路，并用 20 道题检验掌握程度。

一、综合实战：从分支到发布
--------------------------

假设你要为 ``hello-github`` 仓库加一个登录页，并让它自动测试、自动发布。完整链路如下：

**1、准备仓库与分支**

.. code-block:: bash

   gh repo clone YOURNAME/hello-github
   cd hello-github
   git switch -c feature/login
   # 编写 login.html、login.js 与测试
   git add .
   git commit -m "Add login page with tests"
   git push -u origin feature/login

**2、创建 PR 并观察 Checks**

.. code-block:: bash

   gh pr create --base main --head feature/login --fill
   gh pr checks --watch

在网页 PR 的 **Files changed** 里自查 diff，确认没有把 ``.env``、``node_modules`` 提交进去。

**3、配置 CI**

``.github/workflows/ci.yml`` 使用第 9 章的配置；推送后 Actions 自动运行，PR 的 Checks 出现 ``test``。若失败，点 **Details** 看日志，修复后继续在同一分支提交。

**4、评审与合并**

请一位协作者 **Approve**，或自己在网页完成评审流程；然后：

.. code-block:: bash

   gh pr merge --squash --delete-branch

合并后本地同步：

.. code-block:: bash

   git switch main
   git pull
   git branch -d feature/login

**5、发布 Pages**

按第 11 章配置 Pages workflow，把构建产物发布到 ``https://YOURNAME.github.io/hello-github/``。确认首页、样式、图片都能加载。

**6、打 tag 并发布 Release**

.. code-block:: bash

   git tag -a v1.0.0 -m "First release"
   git push origin v1.0.0
   gh release create v1.0.0 --generate-notes --title "v1.0.0"

检查 Release 页面是否自动附带源码 zip/tar，附件与说明是否完整。

**7、收尾检查**

* Actions 最近一次运行是绿色；
* Pages 页面可访问，HTTPS 正常；
* Release 的 tag 指向正确提交；
* Issue 若被 PR 引用，已自动关闭；
* 临时分支、临时文件已清理。

二、命令速查
------------

.. csv-table:: 一条链路对应的命令
   :header: "阶段", "命令"

   "克隆", "``gh repo clone OWNER/REPO``"
   "开分支", "``git switch -c feature/login``"
   "提交", "``git add . && git commit -m \"...\"``"
   "推送", "``git push -u origin feature/login``"
   "建 PR", "``gh pr create --fill``"
   "看检查", "``gh pr checks --watch``"
   "合并", "``gh pr merge --squash --delete-branch``"
   "同步", "``git switch main && git pull``"
   "打标签", "``git tag -a v1.0.0 -m \"...\" && git push origin v1.0.0``"
   "发布", "``gh release create v1.0.0 --generate-notes``"

三、测验（20 题）
-----------------

**1、关于 Git 与 GitHub，下列说法正确的是：**

A. Git 是托管平台，GitHub 是版本控制工具
B. Git 管本地版本历史，GitHub 提供托管与协作
C. 没有 GitHub 就无法使用 Git
D. GitHub 只能托管公开仓库

**2、验证 SSH 密钥是否配置成功，应执行：**

A. ``ssh github.com``
B. ``ssh -T git@github.com``
C. ``git ssh --test``
D. ``gh ssh login``

**3、HTTPS 方式推送时提示输入密码，应输入：**

A. GitHub 账号密码
B. 邮箱验证码
C. 个人访问令牌（PAT）
D. 仓库名

**4、把本地默认分支从 ``master`` 改名为 ``main``，正确命令是：**

A. ``git rename master main``
B. ``git branch -m master main``
C. ``git checkout -b main master``
D. ``git remote rename master main``

**5、新分支首次推送并建立跟踪关系，应使用：**

A. ``git push``
B. ``git push -u origin feature/login``
C. ``git push --tags``
D. ``git pull origin feature/login``

**6、没有原仓库写权限时，向开源项目贡献代码的标准方式是：**

A. 直接在主分支提交
B. Fork 后在自己的副本改，再向原仓库发 PR
C. 让管理员给 Admin 权限
D. 下载 ZIP 后邮件发送

**7、创建 PR 时，base 与 compare 分别表示：**

A. base 是来源分支，compare 是目标分支
B. base 是目标分支，compare 是来源分支
C. 两者都是目标分支
D. 两者都是来源分支

**8、GitHub 的 “Create a merge commit” 等价于本地：**

A. ``git merge --ff-only``
B. ``git merge --no-ff``
C. ``git rebase``
D. ``git cherry-pick``

**9、使用 Squash and merge 后，功能分支上的多个提交会：**

A. 原样保留
B. 合并成一个新提交，原提交 SHA 不再出现在主线
C. 被自动删除且无法恢复
D. 变成 tag

**10、Draft Pull Request 的特点是：**

A. 可以立即合并
B. 不能合并，适合先讨论方向
C. 不显示 diff
D. 不需要分支

**11、PR 描述中写哪一句会在合并后自动关闭 12 号 Issue：**

A. ``See #12``
B. ``Refs #12``
C. ``Fixes #12``
D. ``Issue 12``

**12、GitHub 警报（Alert）的正确写法是：**

A. ``> [!NOTE] 内容``
B. ``> [!INFO] 内容``
C. ``<!-- NOTE -->``
D. ``!! NOTE 内容``

**13、GitHub Actions 的 workflow 文件应放在：**

A. ``.github/actions/``
B. ``.github/workflows/``
C. ``workflows/``
D. ``.actions/``

**14、在 workflow 的 step 中，``uses`` 与 ``run`` 的区别是：**

A. ``uses`` 执行 shell，``run`` 调用 Action
B. ``uses`` 调用现成 Action，``run`` 执行 shell 命令
C. 两者完全等价
D. ``run`` 只能执行 Python

**15、矩阵构建中 ``fail-fast: false`` 的作用是：**

A. 失败时立即取消所有组合
B. 某个组合失败时不取消其他组合
C. 跳过所有失败步骤
D. 只运行第一个组合

**16、跨 job 传递构建产物，应使用：**

A. ``actions/cache``
B. ``actions/upload-artifact`` 与 ``download-artifact``
C. ``git stash``
D. ``secrets``

**17、仓库名为 ``demo``、owner 为 ``alice`` 的项目站地址是：**

A. ``https://alice.github.io``
B. ``https://alice.github.io/demo``
C. ``https://demo.github.io/alice``
D. ``https://github.io/alice/demo``

**18、关于 Release 附件，下列说法正确的是：**

A. 单文件最大 2 GiB，最多 1000 个附件
B. 单文件最大 100 MB，最多 10 个
C. 不能上传二进制
D. 附件不会随 Release 删除

**19、同一仓库多条 Ruleset 同时匹配时，GitHub 的行为是：**

A. 最后一条覆盖前面的
B. 取最严格的组合
C. 随机选一条
D. 全部忽略

**20、Dependabot 版本更新默认扫描：**

A. 所有分支
B. 仅默认分支
C. 仅 PR 分支
D. 仅 tag

四、答案与解析
--------------

.. csv-table:: 答案
   :header: "题号", "答案", "题号", "答案"

   "1", "B", "11", "C"
   "2", "B", "12", "A"
   "3", "C", "13", "B"
   "4", "B", "14", "B"
   "5", "B", "15", "B"
   "6", "B", "16", "B"
   "7", "B", "17", "B"
   "8", "B", "18", "A"
   "9", "B", "19", "B"
   "10", "B", "20", "B"

**1、B。** Git 是本地分布式版本控制系统，GitHub 是托管与协作平台；Git 可完全离线使用，GitHub 也支持私有仓库。

**2、B。** ``ssh -T git@github.com`` 只做认证测试，不分配 shell；成功输出 “Hi USERNAME! You've successfully authenticated…”。

**3、C。** GitHub 已移除 HTTPS 密码认证，密码位置要填 PAT；SSH 方式则用密钥。

**4、B。** ``git branch -m`` 重命名分支；改名后还要推新分支并在 GitHub 设置默认分支，再删旧分支。

**5、B。** ``-u`` 即 ``--set-upstream``，把本地分支与 ``origin/feature/login`` 绑定，之后可直接 ``git push``。

**6、B。** Fork 创建自己账号下的副本，不需要原仓库写权限；改完后跨仓库发 PR。

**7、B。** base 是目标分支（要合入哪里），compare 是来源分支（改动来自哪里）。

**8、B。** ``--no-ff`` 强制生成合并提交，即使可以快进；GitHub 的 merge commit 同样保留分支拓扑。

**9、B。** Squash 把多个提交压成一个新提交，原提交不在主线历史中；原分支若保留，提交仍可通过分支或 PR 引用找回。

**10、B。** 草稿 PR 用于早期反馈，不能合并；准备好后点 “Ready for review”。

**11、C。** ``Fixes`` / ``Closes`` / ``Resolves`` 等关键词会在合并到默认分支后自动关闭 Issue；``Refs`` 只引用不关闭。

**12、A。** GitHub 支持 NOTE、TIP、IMPORTANT、WARNING、CAUTION 五种警报，写在引用块内。

**13、B。** workflow 必须位于仓库根目录的 ``.github/workflows/``，子目录中的 YAML 不会被识别。

**14、B。** ``uses`` 引用 Action（如 ``actions/checkout@v6``），``run`` 执行 shell 命令。

**15、B。** ``fail-fast: false`` 让其他矩阵组合继续跑完，便于一次看到所有兼容性问题。

**16、B。** artifact 用于 job 之间传文件；cache 用于加速依赖下载，不保证跨 job 取用。

**17、B。** 项目站地址是 ``https://<owner>.github.io/<repo>``；用户站才是 ``https://<owner>.github.io``。

**18、A。** 单附件上限 2 GiB，单 Release 最多 1000 个附件；删除 Release 会连带删除附件。

**19、B。** 多条 Ruleset 叠加时取最严格组合，而不是覆盖；排查推送失败要看全部命中规则。

**20、B。** Dependabot 只在默认分支扫描并提 PR；归档仓库不扫描。

.. tip::

   做完测验后，回到自己的仓库实际走一遍“分支 → PR → Checks → 合并 → Pages → Release”。能独立跑通这条链路，才算真正掌握了 GitHub 的日常协作。
