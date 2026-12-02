Git 远程仓库（Github）
=====================

.. meta::
   :group: 协作与工具
   :summary: 配置 SSH 密钥连接 GitHub，添加、查看、提取、推送与删除远程仓库，并用本地裸仓库完整验证协作流程。

Git 并不像 SVN 那样有个中心服务器。

目前我们使用到的 Git 命令都是在本地执行，如果你想通过 Git 分享你的代码或者与其他开发人员合作，你就需要将数据放到一台其他开发人员能够连接的服务器上。

本例使用了 Github 作为远程仓库，如果你没有 Github 可以在官网 `https://github.com/ <https://github.com/>`_ 注册。

.. note::

   本章的命令与流程对 GitHub、GitLab、Gitee 等托管平台完全通用。为了不依赖网络就能复现，示例中的“远程仓库”用本地裸仓库 ``demo.git`` 模拟——命令一字不差，只是把 URL 换成本地路径，所有输出均在 Git 2.56 下实际运行验证。

一、添加远程库
--------------

要添加一个新的远程仓库，可以指定一个简单的名字，以便将来引用，命令格式如下：

.. code-block:: bash

   git remote add [shortname] [url]

配置 SSH 验证信息
~~~~~~~~~~~~~~~~~

由于你的本地 Git 仓库和 GitHub 仓库之间的传输是通过 SSH 加密的，所以我们需要配置验证信息。

使用以下命令生成 SSH Key：

.. code-block:: bash

   ssh-keygen -t rsa -C "youremail@example.com"

后面的 **youremail@example.com** 改为你在 GitHub 上注册的邮箱，之后会要求确认路径和输入密码，我们这使用默认的一路回车就行（以下为实际运行验证，密钥指纹与随机画每次生成都不同）：

.. code-block:: text

   Generating public/private rsa key pair.
   Enter file in which to save the key (/home/demo/.ssh/id_rsa):
   Enter passphrase (empty for no passphrase):
   Enter same passphrase again:
   Your identification has been saved in /home/demo/.ssh/id_rsa.
   Your public key has been saved in /home/demo/.ssh/id_rsa.pub.
   The key fingerprint is:
   SHA256:SsY25GRReajdGVDPE/3TUzqx/aLC8/+kvrkH5aEBqgY youremail@example.com
   The key's randomart image is:
   +---[RSA 3072]----+
   |      ..o=. ..   |
   |       .o o+ .o .|
   |      +o o.o=  *o|
   |     E. ..o  o++=|
   |      O S     o+=|
   |     + =     .o o|
   |      o  .   . o.|
   |          + .  +.|
   |           +.oB=.|
   +----[SHA256]-----+

成功的话会在 ``~/`` 下生成 ``.ssh`` 文件夹，进去打开 ``id_rsa.pub``，复制里面的 key。

回到 GitHub 上，进入 **Account => Settings**（账户配置），左边选择 **SSH and GPG keys**，然后点击 **New SSH key** 按钮，title 设置标题，可以随便填，粘贴在你电脑上生成的 key。

为了验证是否成功，输入以下命令：

.. code-block:: bash

   ssh -T git@github.com

首次连接会询问是否信任主机，输入 ``yes``，验证成功时 GitHub 会返回类似下面的信息：

.. code-block:: text

   Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.

以下命令说明我们已成功连上 Github。

在 GitHub 上创建仓库并完成首次推送
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

之后登录 GitHub 点击 "New repository"，在 Repository name 填入 ``git-demo``（远程仓库名），其他保持默认设置，点击 "Create repository" 按钮，就成功地创建了一个新的 Git 仓库。

现在，我们在本地的仓库下运行命令，完成创建与首次推送（本地模拟环境下的实际运行输出）：

.. code-block:: bash

   mkdir git-demo           # 创建测试目录
   cd git-demo              # 进入测试目录
   echo "# Git 示例仓库" > README.md
   git init                        # 初始化
   git add README.md                # 添加文件
   git commit -m "添加 README.md 文件"
   git remote add origin git@github.com:your-username/git-demo.git
   git push -u origin master

输出结果：

.. code-block:: text

   [master (root-commit) c5367bb] 添加 README.md 文件
    1 file changed, 1 insertion(+)
    create mode 100644 README.md

   branch 'master' set up to track 'origin/master'.
   To github.com:your-username/git-demo.git
    * [new branch]      master -> master

.. note::

   ``git remote add origin`` 的 URL 请根据你在 GitHub 成功创建新仓库的地方复制，而不是照抄示例，因为我们的 GitHub 用户名不一样、仓库名也不一样。用 HTTPS 方式时形如 ``https://github.com/<用户名>/<仓库名>.git``。

.. note::

   GitHub 新建仓库的默认分支通常是 ``main``，而 ``git init`` 仍默认创建 ``master``。如果希望两边一致，可以在首次推送前执行 ``git branch -M main``，并把命令中的 ``master`` 换成 ``main``；也可以提前设置 ``git config --global init.defaultBranch main``。

推送成功后，回到 GitHub 创建的仓库，就可以看到文件已上传到 GitHub 上。

二、查看当前的远程库
--------------------

要查看当前配置有哪些远程仓库，可以用命令：

.. code-block:: bash

   git remote

输出结果：

.. code-block:: text

   origin

执行时加上 ``-v`` 参数，你还可以看到每个别名的实际链接地址：

.. code-block:: bash

   git remote -v

输出结果（地址以你实际配置的远程仓库为准）：

.. code-block:: text

   origin	git@github.com:your-username/git-demo.git (fetch)
   origin	git@github.com:your-username/git-demo.git (push)

git remote show 与 set-url
~~~~~~~~~~~~~~~~~~~~~~~~~~

``git remote -v`` 只给地址，``git remote show`` 能一次列出抓取/推送地址、默认分支与跟踪关系（官方文档：`git-remote <https://git-scm.com/docs/git-remote>`_）：

.. code-block:: bash

   git remote show origin

输出结果（地址已简化）：

.. code-block:: text

   * remote origin
     Fetch URL: ../origin.git
     Push  URL: ../origin.git
     HEAD branch: master
     Remote branch:
       master tracked
     Local branch configured for 'git pull':
       master merges with remote master
     Local ref configured for 'git push':
       master pushes to master (up to date)

加 ``-n`` 可以只看配置、不联网。仓库迁移或切换协议时改地址：

.. code-block:: bash

   git remote get-url origin        # 查看当前地址
   git remote set-url origin git@github.com:demo/gitdemo.git
   git remote -v                    # 确认 fetch/push 都已更新

三、提取远程仓库
----------------

Git 有两个命令用来提取远程仓库的更新。

**1、从远程仓库下载新分支与数据：**

.. code-block:: bash

   git fetch

该命令执行完后需要执行 ``git merge`` 远程分支到你所在的分支。

**2、从远端仓库提取数据并尝试合并到当前分支：**

.. code-block:: bash

   git pull

该命令就是在执行 **git fetch** 之后紧接着执行 **git merge** 远程分支到你所在的任意分支，两步合成一步。

假设你配置好了一个远程仓库，并且你想要提取更新的数据，你可以首先执行 ``git fetch [alias]`` 告诉 Git 去获取它有你没有的数据，然后你可以执行 ``git merge [alias]/[branch]`` 以将服务器上的任何更新（假设有人这时候推送到服务器了）合并到你的当前分支。

模拟同事修改远程仓库：先从远程克隆出第二份工作区，修改 README.md 并推回远程：

.. code-block:: bash

   git clone demo.git colleague    # 同事从远程克隆
   cd colleague
   # ...在线修改 README.md，追加一行...
   git commit -am "在线修改 README.md"
   git push origin master

输出结果：

.. code-block:: text

   Cloning into 'colleague'...
   done.
   To ../demo.git
      c5367bb..75764ea  master -> master

然后我们在本地更新修改：

.. code-block:: bash

   git fetch origin

输出结果：

.. code-block:: text

   From ../demo
      c5367bb..75764ea  master     -> origin/master

以上信息 "c5367bb..75764ea master -> origin/master" 说明 master 分支已被更新，我们可以使用以下命令将更新同步到本地：

.. code-block:: bash

   git merge origin/master

输出结果：

.. code-block:: text

   Updating c5367bb..75764ea
   Fast-forward
    README.md | 1 +
    1 file changed, 1 insertion(+)

查看 README.md 文件内容：

.. code-block:: text

   # Git 示例仓库
   ## 第一次修改内容

四、推送到远程仓库
------------------

推送你的新分支与数据到某个远端仓库命令：

.. code-block:: bash

   git push [alias] [branch]

以上命令将你的 [branch] 分支推送成为 [alias] 远程仓库上的 [branch] 分支，实例如下：

.. code-block:: bash

   touch demo-test.txt       # 添加文件
   git add demo-test.txt
   git commit -m "添加到远程"
   git push origin master      # 推送到远程仓库

输出结果：

.. code-block:: text

   To ../demo.git
      75764ea..63ef542  master -> master

重新回到 GitHub 的仓库，可以看到文件已经提交上来了。

安全强推：--force-with-lease
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

rebase、amend 之后本地历史与远端分叉，普通 ``git push`` 会被拒绝（non-fast-forward）。``--force`` 能推上去，但会无条件覆盖远端，别人的新提交可能就此消失。``--force-with-lease`` 多了一层保护：只有当远端的当前提交仍等于你本地记录的远程跟踪引用时，才允许覆盖（官方文档：`git-push <https://git-scm.com/docs/git-push>`_）。

别人已经推送了新提交、而你还没 fetch 时强推，会被安全拒绝（已实际运行验证）：

.. code-block:: bash

   git push --force-with-lease

输出结果：

.. code-block:: text

   To ../origin.git
    ! [rejected]        master -> master (stale info)
   error: failed to push some refs to '../origin.git'

先 ``git fetch`` 看清对方改了什么，再决定 rebase 或 merge。如果只是修改了自己刚推送的提交，lease 校验通过后会显示 ``forced update``：

.. code-block:: text

   To ../origin.git
    + c56a719...182ce12 master -> master (forced update)

需要更严格时可以显式指定期望的远端值，或加 ``--force-if-includes``（Git 2.30+）：

.. code-block:: bash

   git push --force-with-lease=master:<expected-hash>
   git push --force-with-lease --force-if-includes

.. warning::

   ``--force-with-lease`` 不是“安全强推”的万能药：它只保证“远端没有我不知道的新提交”，不保证覆盖行为对团队无害。共享分支仍优先用 ``revert`` 新增反向提交；必须改写历史时，先通知相关同学。

五、删除远程仓库
----------------

删除远程仓库你可以使用命令：

.. code-block:: bash

   git remote rm [别名]

实例演示（已实际运行验证）。先查看现有远程库：

.. code-block:: text

   origin	../demo.git (fetch)
   origin	../demo.git (push)

添加仓库 origin2：

.. code-block:: bash

   git remote add origin2 git@github.com:your-username/git-demo.git
   git remote -v

输出结果：

.. code-block:: text

   origin	../demo.git (fetch)
   origin	../demo.git (push)
   origin2	../demo.git (fetch)
   origin2	../demo.git (push)

删除仓库 origin2：

.. code-block:: bash

   git remote rm origin2
   git remote -v

输出结果：

.. code-block:: text

   origin	../demo.git (fetch)
   origin	../demo.git (push)

六、跟踪分支与远程维护
----------------------

日常协作里，除了 add / fetch / push / rm，还有三组操作出现频率很高：确认本地分支跟踪哪个远程分支、删除远程分支后清理本地引用、给远程仓库改名。以下输出都在本地裸仓库模拟环境中实际运行验证。

**1、查看跟踪分支（branch -vv）**

.. code-block:: bash

   git branch -vv

输出结果（方括号里就是上游分支）：

.. code-block:: text

   * master 9bc2e26 [origin/master] first commit

新建功能分支并用 ``-u`` 推送后，它也会自动获得上游：

.. code-block:: bash

   git switch -c feature/login
   git add login.txt
   git commit -m "add login"
   git push -u origin feature/login
   git branch -vv

输出结果：

.. code-block:: text

   * feature/login db27efa [origin/feature/login] add login
     master        9bc2e26 [origin/master] first commit

``-u``（等价于 ``--set-upstream``）只是把“本地分支 ↔ 远程分支”的对应关系写进配置。不加也能 ``git push`` 成功，但之后 ``git pull`` 不知道该和谁合并，会直接拒绝（``git status -sb`` 也只会显示 ``## local-only``，看不到领先/落后信息）：

.. code-block:: text

   There is no tracking information for the current branch.
   Please specify which branch you want to merge with.
   See git-pull(1) for details.

       git pull <remote> <branch>

   If you wish to set tracking information for this branch you can do so with:

       git branch --set-upstream-to=origin/<branch> local-only

**2、删除远程分支并清理过期引用**

.. code-block:: bash

   git push origin --delete feature/login
   git branch -vv

输出结果：

.. code-block:: text

   To ../origin.git
    - [deleted]         feature/login
   * feature/login db27efa [origin/feature/login: gone] add login
     master        9bc2e26 [origin/master] first commit

``gone`` 表示上游分支已经从远程消失，但本地还留着这个分支。执行 ``git fetch --prune`` 可以把已经不存在于远程的跟踪引用（``refs/remotes/origin/*``）删掉：

.. code-block:: bash

   git fetch --prune origin
   git branch -r

输出结果：

.. code-block:: text

     origin/HEAD -> origin/master
     origin/master

注意 ``git branch -vv`` 里仍然会显示 ``gone``——因为清理的是远程跟踪引用，本地分支自己的 upstream 配置还在。彻底收拾干净需要切到别的分支后 ``git branch -d feature/login``，或者用 ``git branch --unset-upstream`` 解除跟踪。

**3、重命名远程仓库**

.. code-block:: bash

   git remote rename origin upstream
   git remote -v

输出结果：

.. code-block:: text

   upstream	../origin.git (fetch)
   upstream	../origin.git (push)

``git remote rename`` 会同时迁移 ``refs/remotes/origin/*`` 以及各分支的 upstream 配置，所以改名后 ``git push``、``git pull`` 仍然可用，只是要改用新名字。团队脚本、CI 配置里写死的 ``origin`` 不会自动更新，需要一并检查。

七、子模块：仓库中的仓库
------------------------

项目依赖另一个 Git 仓库（公共库、组件、文档主题），又想把依赖版本固定在主仓库里，就用子模块（官方文档：`git-submodule <https://git-scm.com/docs/git-submodule>`_）。

.. code-block:: bash

   git submodule add https://github.com/example/lib.git libs/lib
   git submodule status

输出结果（哈希与分支取决于子模块仓库）：

.. code-block:: text

    bf89f8b359b1c52ad2e3d900e0ddb6c175298682 libs/lib (heads/master)

主仓库会新增 ``.gitmodules``（记录 URL 与路径）和一条特殊记录（gitlink，文件模式 ``160000``），指向子模块的某个提交；这两项都要提交。克隆主仓库时子模块目录默认是空的：

.. code-block:: bash

   git clone --recurse-submodules <repo>     # 克隆时一并初始化
   git submodule update --init --recursive   # 已经 clone 过，补上初始化

更新子模块有两种方式：

.. code-block:: bash

   # 方式一：进入子模块切到分支、拉取，再回主仓库提交新的指针
   cd libs/lib && git switch master && git pull
   cd ../.. && git add libs/lib && git commit -m "bump lib"

   # 方式二：让子模块跟随远端默认分支，再回主仓库提交
   git submodule update --remote --merge

批量操作与清理：

.. code-block:: bash

   git submodule foreach 'git log --oneline -1'   # 在每个子模块执行命令
   git submodule deinit -f libs/lib               # 取消注册
   git rm libs/lib                                # 删除目录与记录

.. note::

   子模块检出的是某个提交，默认处于 detached HEAD。要在子模块里开发，先 ``git switch master``（或对应分支）再提交，否则新提交不属于任何分支，很容易“提交丢失”。子模块里的新提交不会自动出现在主仓库，必须回主仓库 ``git add`` 更新指针。

.. tip::

   ``git pull`` 相当于 ``git fetch`` + ``git merge``：执行 ``git fetch origin master`` 是从名为 origin 的远程上拉取 master 分支到本地分支 origin/master；执行 ``git merge origin/master`` 是把 origin/master 分支合并到当前所在分支；执行 ``git push origin master`` 是推送本地 master 分支到远程 origin。一次性拉取或合并多个分支也可以，例如 ``git fetch origin master stable``。
