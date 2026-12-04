Pull Request：协作的核心
========================

.. meta::
   :group: 日常协作
   :summary: 从分支、提交、推送到创建 PR、评审、Checks 与三种合并方式，完整走通一次代码评审。

Pull Request（PR）是 GitHub 协作的中心：它把“我想把某个分支的改动合进目标分支”变成一件可讨论、可审查、可自动检查、可追溯的事。一次标准的 PR 包含四步：开分支、写提交、推远程、提 PR。

一、准备分支与提交
------------------

不要直接在主分支上改代码。从最新的 ``main`` 拉出功能分支：

.. code-block:: bash

   git switch main
   git pull
   git switch -c feature/login
   # 编辑文件
   git add .
   git commit -m "Add login form"
   git push -u origin feature/login

分支名建议带前缀：``feature/``、``fix/``、``docs/``、``chore/``，让人一眼看出改动性质。一个 PR 只做一件事，提交信息写“做了什么、为什么”，而不是“update”。

二、在网页创建 PR
-----------------

推送后，仓库页面通常会出现 **Compare & pull request** 按钮；也可以进入 **Pull requests → New pull request**，手动选择：

* **base**：目标分支（通常是 ``main``）；
* **compare**：来源分支（你的 ``feature/login``）。

填写标题与描述，然后：

* 点 **Create pull request** 直接进入评审；
* 点下拉箭头选择 **Create draft pull request**，先开草稿。草稿 PR 不能合并，适合“先让人看看方向”。
* 右侧可指定 **Reviewers**、**Assignees**、**Labels**、**Milestone**、**Projects**。

PR 描述模板通常包含：背景、改动点、测试方式、影响范围、关联 Issue（``Closes #12``）。写得清楚，评审者能更快给出有效意见。

三、PR 页面上的四个标签
-----------------------

.. csv-table:: PR 主要标签页
   :header: "标签", "内容", "用法"

   "Conversation", "描述、评论、评审、时间线", "讨论方案、回复意见、查看合并记录"
   "Commits", "本 PR 包含的提交", "检查提交粒度与信息"
   "Checks", "CI 状态（Actions 等）", "失败时点 Details 看日志"
   "Files changed", "逐文件 diff", "行级评论、建议修改、查看变更范围"

在 **Files changed** 里可以针对某一行留评论；评审者可以 **Approve**、**Request changes** 或 **Comment**。作者推送新提交后，PR 会自动更新，评审意见与历史都保留。

四、用命令行创建与查看 PR
-------------------------

GitHub CLI 把常用操作搬到终端：

.. code-block:: bash

   gh pr create --base main --head feature/login \
     --title "Add login form" \
     --body "新增登录表单与校验，附单元测试。"

   gh pr create --fill          # 用提交信息自动填标题与描述
   gh pr create --draft         # 创建草稿 PR
   gh pr list                   # 列出打开的 PR
   gh pr view 7 --web           # 在浏览器打开 7 号 PR
   gh pr checkout 7             # 把 PR 分支拉到本地评审
   gh pr diff 7                 # 查看 diff
   gh pr checks 7               # 查看 CI 状态

``gh pr create`` 常用参数还包括 ``--reviewer``、``--assignee``、``--label``、``--milestone``。参数名以 ``gh pr create --help`` 的输出为准。

五、三种合并方式
----------------

PR 页面的 **Merge pull request** 下拉里有三种方式，选哪种会直接改变历史形状。

.. csv-table:: 合并方式对比
   :header: "方式", "历史形状", "适用场景"

   "Create a merge commit", "保留全部分支提交，另加一个合并提交", "需要完整保留开发过程"
   "Squash and merge", "把 PR 的所有提交压成一个新提交", "功能分支提交较碎，想保持主线整洁"
   "Rebase and merge", "把提交逐个重放到目标分支，不产生合并提交", "追求线性历史，且能接受 SHA 改变"

**Merge commit** 等价于本地的 ``git merge --no-ff``。下面是在本地用裸仓库模拟“Alice 提分支、Reviewer 合并”的真实输出：

.. code-block:: bash

   git switch main
   git merge --no-ff feature/login -m "Merge pull request #1 from alice/feature/login"

.. code-block:: text

   Merge made by the 'ort' strategy.
    login.txt | 1 +
    1 file changed, 1 insertion(+)
   create mode 100644 login.txt

.. code-block:: bash

   git log --oneline --graph -3

.. code-block:: text

   *   2200b9d (HEAD -> main) Merge pull request #1 from alice/feature/login
   |\
   | * 6f1c2ab (origin/feature/login, feature/login) Add login form
   |/
   * 9a0d3e1 Initial commit

合并后 Alice 本地执行 ``git pull --ff-only``，输出 ``Fast-forward``，她的 ``main`` 直接指向合并提交。

**Squash** 会把 ``feature/login`` 上的多个提交压成一个，原提交 SHA 不再出现在主线上；**Rebase** 会重写每个提交的 committer 与 SHA，已在别处引用旧 SHA 的人需要重新同步。两者都属于“改写历史”，团队要提前约定。

六、合并之后
------------

合并完成后，PR 页面会出现 **Delete branch** 按钮。删除的是远程功能分支，本地分支要自己清理：

.. code-block:: bash

   git switch main
   git pull
   git branch -d feature/login          # 已合并时可安全删除
   git push origin --delete feature/login  # 若网页上没删，也可命令行删

如果 PR 关联了 Issue（描述里写 ``Fixes #12``），合并后 Issue 会自动关闭。被拒绝或长期不动的 PR 可以 **Close pull request**，分支保留，之后仍可重新打开。

七、PR 的隐藏引用与合并队列
---------------------------

每个 PR 在 Git 里都有特殊引用，即使分支被删也能取到：

.. code-block:: bash

   git fetch origin pull/7/head:pr-7      # PR 的最新提交
   git fetch origin pull/7/merge:pr-7-merge  # GitHub 预演的合并结果

``pull/7/merge`` 是 GitHub 在服务端试合并产生的引用，CI 常用它验证“合并后是否仍然通过”。

大型仓库可以开启 **Merge queue**：把多个待合并 PR 排成一队，逐个在最新 ``main`` 上验证后再合并，避免“各自通过、合在一起失败”。开启位置在分支规则或 Rulesets 中，要求通过必需检查后才能入队。

.. warning::

   不要在别人正在评审的 PR 分支上强制推送（``git push --force``），除非你确认没有其他人基于它工作。强制推送会让行级评论失去锚点，也让评审者难以看出“这次到底改了什么”。需要整理提交时，优先用 ``--force-with-lease`` 并提前在 PR 里说明。
