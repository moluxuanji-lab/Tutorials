Fork 与开源贡献
===============

.. meta::
   :group: 日常协作
   :summary: 没有仓库写权限时，如何 Fork、配置 upstream、同步原项目，并向原仓库发起 Pull Request。

你想给一个开源项目提改动，但你不是它的协作者，没有推送权限。GitHub 的标准解法是 **Fork**：把项目复制一份到你自己的账号下，在副本里改，再向上游原仓库发 PR。

一、Fork 与 Branch 的区别
-------------------------

.. csv-table:: Fork 与 Branch
   :header: "对比", "Branch", "Fork"

   "位置", "同一个仓库内", "你自己的账号下，独立仓库"
   "权限", "需要对原仓库有写权限", "不需要原仓库写权限"
   "用途", "团队内部功能开发", "外部贡献、个人实验、派生项目"
   "同步", "直接 merge/rebase 原分支", "需手动配置 upstream 并 fetch"
   "PR", "仓库内 PR", "跨仓库 PR（head 是你的 fork）"

一句话：**分支是“同一仓库内的平行线”，Fork 是“另一个账号下的副本”**。团队内协作用分支，给别人的项目贡献用 Fork。

二、Fork 并克隆到本地
---------------------

在目标仓库页面点 **Fork**，选择 Owner 与仓库名，确认创建。完成后你有了 ``https://github.com/YOURNAME/REPO``。

命令行方式更省事：

.. code-block:: bash

   gh repo fork OWNER/REPO --clone        # Fork 并直接克隆到当前目录
   gh repo fork OWNER/REPO --clone=false  # 只 Fork，不克隆

克隆后进入目录，查看远程：

.. code-block:: bash

   git remote -v

本地模拟 Fork 流程时，``origin`` 指向自己的 fork、``upstream`` 指向原项目，输出如下：

.. code-block:: text

   origin  ../fork.git (fetch)
   origin  ../fork.git (push)
   upstream        ../upstream.git (fetch)
   upstream        ../upstream.git (push)

真实环境里通常长这样：

.. code-block:: bash

   git remote add upstream https://github.com/OWNER/REPO.git
   git remote -v
   # origin    git@github.com:YOURNAME/REPO.git
   # upstream  https://github.com/OWNER/REPO.git

三、从 fork 发起 PR
------------------

.. code-block:: bash

   git switch -c fix/typo
   # 修改文件
   git add .
   git commit -m "Fix typo in README"
   git push -u origin fix/typo

推送后到**原仓库**页面创建 PR。base 是原仓库的 ``main``，compare 选 ``YOURNAME:fix/typo``。GitHub 会自动识别跨仓库来源；若是首次贡献，页面会提示 “Compare across forks”。

PR 描述里写清楚动机、改动与验证方式。维护者可能会要求你 rebase 到最新 ``main``、补测试或调整提交信息，按评审意见继续在同一分支提交即可，PR 会自动更新。

四、同步上游的改动
------------------

原项目在你 Fork 之后继续前进，你的副本会落后。推荐保持 ``main`` 与 upstream 一致：

.. code-block:: bash

   git fetch upstream
   git switch main
   git merge upstream/main
   git push origin main

本地模拟中，upstream 新增 ``NOTES.md`` 后，同步产生了一个合并提交：

.. code-block:: text

   db9ce4b Merge remote-tracking branch 'upstream/main' into fix/typo

如果想让历史保持线性，也可以用 rebase：

.. code-block:: bash

   git fetch upstream
   git rebase upstream/main
   git push --force-with-lease origin fix/typo

网页上也有 **Sync fork** 按钮，适合只同步 ``main``、不做本地操作的场景。注意：同步按钮只更新你的 fork，不会反向影响原仓库。

五、request-pull：PR 的本质
---------------------------

Git 本身没有“Pull Request”这个概念，最接近的原始工具是 ``git request-pull``：它生成一段摘要，告诉对方“我的改动在哪个仓库、哪个分支，基于哪个提交”。

真实环境里把地址换成你的 fork：

.. code-block:: bash

   git request-pull upstream/main https://github.com/YOURNAME/REPO.git fix/typo

本地模拟时用裸仓库路径，输出（节选）：

.. code-block:: text

   The following changes since commit 9a0d3e1...:

     Initial commit (2026-12-03)

   are available in the Git repository at:

     ../fork.git fix/typo

   for you to fetch changes up to db9ce4b...:

     Merge remote-tracking branch 'upstream/main' into fix/typo

这段输出说明：改动基于 upstream 的某个提交，可从 ``../fork.git`` 的 ``fix/typo`` 分支取得。GitHub 的 PR 页面就是把这件事做成了带界面、评论与 CI 的版本。

.. warning::

   第一次运行 ``git request-pull`` 时，如果合并后的分支还没推到远程，会出现 “No match for commit …” 的警告——它找不到你声称的提交。先 ``git push origin fix/typo``，再重新生成摘要即可。

六、保持 Fork 整洁
------------------

* **一个 PR 一个分支**：不要把所有改动堆在 ``main`` 上再发 PR，维护者无法只合并其中一部分。
* **定期同步 upstream**：PR 停留时间越长，冲突越多；合并前至少 fetch 一次。
* **不要删除 fork**：PR 合并后 fork 可以保留，作为你的贡献记录；不再需要时再归档或删除。
* **遵守项目的贡献指南**：``CONTRIBUTING.md``、``CODE_OF_CONDUCT.md``、Issue 模板、提交信息规范都要看。
* **签名与 DCO**：部分项目要求 ``Signed-off-by``（``git commit -s``）或 GPG/SSH 签名，提前配置好。

.. tip::

   Fork 不是“抄一份私用”的借口。开源许可证允许你派生，但保留版权声明与许可证文本是基本义务；把别人的项目 Fork 后闭源商用，是否合规要看具体许可证。
