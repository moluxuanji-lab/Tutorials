本地与远程：克隆、推送、拉取
=============================

.. meta::
   :group: 日常协作
   :summary: 掌握 clone、remote、push、pull 的日常循环，理解 origin、upstream 与认证方式。

GitHub 上的仓库是“远程”，你电脑上的副本是“本地”。日常开发就是在这两者之间来回同步：``clone`` 取下来，``commit`` 记录改动，``push`` 送上去，``pull`` 把别人的改动拿回来。

一、克隆仓库
------------

在仓库页面点击 **Code**，可以复制三种地址：

.. code-block:: bash

   git clone https://github.com/USERNAME/REPO.git          # HTTPS
   git clone git@github.com:USERNAME/REPO.git              # SSH
   gh repo clone USERNAME/REPO                             # GitHub CLI

HTTPS 需要 PAT 或凭据助手，SSH 需要提前配置公钥。克隆完成后，``origin`` 会自动指向来源仓库，默认分支自动检出。

.. code-block:: text

   Cloning into 'REPO'...
   remote: Enumerating objects: 128, done.
   remote: Counting objects: 100% (128/128), done.
   remote: Compressing objects: 100% (86/86), done.
   remote: Total 128 (delta 39), reused 110 (delta 30), pack-reused 0
   Receiving objects: 100% (128/128), 24.31 KiB | 1.21 MiB/s, done.
   Resolving deltas: 100% (39/39), done.

上面的进度输出是 Git 的标准格式，对象数量与速率因仓库而异。克隆只取当前分支的完整历史；想同时拿所有分支，用 ``git clone --mirror``（裸镜像）或之后 ``git fetch --all``。

二、查看与修改远程地址
----------------------

.. code-block:: bash

   git remote -v
   git remote show origin
   git remote get-url origin
   git remote set-url origin git@github.com:USERNAME/REPO.git

``git remote -v`` 输出两行：fetch 与 push 地址。切换 HTTPS ↔ SSH 时用 ``set-url``，改完再 ``git remote -v`` 确认。一个本地仓库可以配置多个远程，例如 ``origin`` 指向自己的 fork、``upstream`` 指向原项目（详见“Fork 与开源贡献”一章）。

三、日常循环：add、commit、push
-------------------------------

.. code-block:: bash

   git status                       # 看看改了什么
   git add .
   git commit -m "Add login page"
   git push                         # 已设置 upstream 时可直接推
   git push -u origin feature/login # 新分支首次推送，建立跟踪

首次推送新分支必须带 ``-u``（等价于 ``--set-upstream``），否则 Git 不知道本地分支对应哪个远程分支，之后 ``git push`` 会提示没有上游。

如果远程在你推送前已经有了新提交，push 会被拒绝：

.. code-block:: text

   To https://github.com/USERNAME/REPO.git
    ! [rejected]        main -> main (fetch first)
   error: failed to push some refs to 'https://github.com/USERNAME/REPO.git'

这时不要直接 ``--force``。先 ``git pull``（或 ``git fetch`` 后手动 merge/rebase），解决差异再推。

四、拉取：fetch 与 pull
------------------------

.. code-block:: bash

   git fetch origin           # 只下载远程更新，不动工作区
   git log origin/main --oneline -3
   git merge origin/main      # 手动合并
   # 或者一步到位
   git pull origin main

``git pull`` 默认相当于 ``fetch + merge``；也可以配置成 rebase：

.. code-block:: bash

   git config --global pull.rebase true   # 拉取时优先变基，保持线性历史
   git pull --rebase origin main          # 本次强制用 rebase

团队约定通常二选一：要么统一 merge，要么统一 rebase。混用会让历史出现无意义的合并节点。

五、认证方式与常见报错
----------------------

.. csv-table:: 常见报错与处理
   :header: "报错", "原因", "处理"

   "``Support for password authentication was removed``", "用账号密码走 HTTPS", "改用 PAT、SSH 或 gh auth login"
   "``Permission denied (publickey)``", "SSH 公钥未添加或 agent 未加载", "检查 ``ssh -T git@github.com``、``ssh-add -l``"
   "``remote: Permission to ... denied``", "当前账号没有该仓库写权限", "确认登录账号，或改用 Fork + PR"
   "``fatal: repository not found``", "地址拼错、仓库私有但未授权", "检查 URL、账号权限与仓库可见性"
   "``Updates were rejected``", "远程有你本地没有的提交", "先 pull/rebase，再 push"

HTTPS 认证提示输入密码时，粘贴的是 **PAT**，不是 GitHub 账号密码。Windows 与 macOS 上 Git 通常会自动调用 Git Credential Manager，第一次登录后凭据保存在系统钥匙串；Linux 可配置 ``credential.helper``（见“Git 安装配置”一章）。

六、默认分支与同步习惯
----------------------

GitHub 新仓库默认分支是 ``main``，老仓库可能仍是 ``master``。本地与远程名字不一致时：

.. code-block:: bash

   git branch -m master main                 # 本地改名
   git push -u origin main                   # 推新分支
   # 再到 GitHub Settings → Branches 把默认分支切到 main
   git push origin --delete master           # 确认无误后删远程旧分支

.. tip::

   一个健康的同步节奏是：**开始工作前先 pull，提交前看 diff，推送前再 pull 一次**。不要把一整天的改动堆成一次巨大的提交，也不要让本地分支长期落后于远程。
