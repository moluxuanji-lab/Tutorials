Git 工作流程
============

.. meta::
   :group: 核心概念
   :summary: 用“写作业交给老师”的类比理解工作区、暂存区、本地仓库与远程仓库四个部分，并走一遍完整的协作流程。

本章节介绍 Git 的工作流程。可以把 Git 的日常工作想象成一个**写作业并交给老师**的过程，整个流程分为四个主要部分：

一、四个主要部分
----------------

工作区（Working Directory）——你的书桌
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

这是你**实际修改文件**的地方。你在这里写代码、删删改改。

* **动作**：你在这里编写了新功能或修复了 Bug。

暂存区（Staging Area）——你的待邮寄篮子
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

当你觉得作业写得差不多了，你会把它放进一个篮子里，准备打包。

* **关键指令**：``git add``
* **意义**：告诉 Git，这些改动我确认要提交了，先帮我记着。

本地仓库（Local Repository）——你的个人保险箱
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

你把篮子里的东西打包好，贴上标签（提交信息），锁进自己的保险箱。

* **关键指令**：``git commit``
* **意义**：改动正式成为了项目历史的一部分。即便你之后改乱了，也可以随时从这里找回。

远程仓库（Remote）——老师的收件箱
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

最后，你把保险箱里的代码通过网络发送给远程服务器（如 GitHub/GitLab），方便其他人查看或合作。

* **关键指令**：``git push``
* **意义**：备份代码，并与团队共享进度。

知识点说明
~~~~~~~~~~~

* **git stash（贮藏）**：作业写了一半，突然要改另一个急活，但又不想把没写完的作业提交。这时可以先用 ``stash`` 把代码藏进抽屉，等忙完再拿出来继续写（``pop``）。
* **git pull（拉取）**：看看老师（远程仓库）那里有没有别人交的新作业，直接同步到你的书桌上。
* **git fetch & merge**：先看看远程有什么更新（``fetch``），确认没问题后再合并（``merge``）到自己的代码里。

**简单总结：** 修改代码 → **add**（放进篮子）→ **commit**（存入箱子）→ **push**（寄给远方）。

二、命令说明
------------

以下是参与一个已有项目时，从克隆到合并的完整步骤。

1、克隆仓库
~~~~~~~~~~

如果你要参与一个已有的项目，首先需要将远程仓库克隆到本地：

.. code-block:: bash

   git clone https://github.com/username/repo.git
   cd repo

2、创建新分支
~~~~~~~~~~~~

为了避免直接在 main 或 master 分支上进行开发，通常会创建一个新的分支：

.. code-block:: bash

   git checkout -b new-feature

输出结果：

.. code-block:: text

   Switched to a new branch 'new-feature'

3、工作目录
~~~~~~~~~~

在工作目录中进行代码编辑、添加新文件或删除不需要的文件。

4、暂存文件
~~~~~~~~~~

将修改过的文件添加到暂存区，以便进行下一步的提交操作：

.. code-block:: bash

   git add filename
   # 或者添加所有修改的文件
   git add .

5、提交更改
~~~~~~~~~~

将暂存区的更改提交到本地仓库，并添加提交信息：

.. code-block:: bash

   git commit -m "Add new feature"

6、拉取最新更改
~~~~~~~~~~~~~~

在推送本地更改之前，最好从远程仓库拉取最新的更改，以避免冲突：

.. code-block:: bash

   git pull origin main
   # 或者如果在新的分支上工作
   git pull origin new-feature

7、推送更改
~~~~~~~~~~

将本地的提交推送到远程仓库：

.. code-block:: bash

   git push origin new-feature

8、创建 Pull Request（PR）
~~~~~~~~~~~~~~~~~~~~~~~~~

在 GitHub 或其他托管平台上创建 Pull Request，邀请团队成员进行代码审查。PR 合并后，你的更改就会合并到主分支。

9、合并更改
~~~~~~~~~~

在 PR 审核通过并合并后，可以将远程仓库的主分支合并到本地分支：

.. code-block:: bash

   git checkout main
   git pull origin main
   git merge new-feature

10、删除分支
~~~~~~~~~~~~

如果不再需要新功能分支，可以将其删除：

.. code-block:: bash

   git branch -d new-feature

或者从远程仓库删除分支：

.. code-block:: bash

   git push origin --delete new-feature

三、完整流程验证
----------------

把上面的流程串起来跑一遍（在 Git 2.56 下实际运行验证）。从初始化到推送远程仓库：

.. code-block:: bash

   git init
   echo "first line" > file.txt
   git add file.txt
   git commit -m "Init file.txt"

输出结果：

.. code-block:: text

   Initialized empty Git repository in ~/threewoods/.git/
   [master (root-commit) 3cdab9c] Init file.txt
    1 file changed, 1 insertion(+)
    create mode 100644 file.txt

接着修改文件，体会“工作区 → 暂存区 → 版本库”的搬运过程：

.. code-block:: bash

   echo "second line" >> file.txt   # 工作区：修改文件
   git status                       # 看到修改还未暂存
   git add file.txt                 # 暂存区：确认要提交
   git commit -m "Update file.txt"  # 版本库：正式入库

输出结果：

.. code-block:: text

   On branch master
   Changes not staged for commit:
   	(use "git add <file>..." to update what will be committed)
   	(use "git restore <file>..." to discard changes in working directory)
   	modified:   file.txt

   no changes added to commit (use "git add" and/or "git commit -a")
   On branch master
   Changes to be committed:
   	(use "git restore --staged <file>..." to unstage)
   	modified:   file.txt

   [master 2c3acc9] Update file.txt
    1 file changed, 1 insertion(+)

最后查看提交历史，两个版本已经完整记录在本地仓库：

.. code-block:: bash

   git log --oneline

输出结果：

.. code-block:: text

   2c3acc9 Update file.txt
   3cdab9c Init file.txt

如果配置了远程仓库（详见“Git 远程仓库”一章），再执行 ``git push -u origin master`` 即可把这两个提交寄到“老师的收件箱”。

.. tip::

   新手常见的问题是“我已经 commit 了，为什么 GitHub 上看不到？”，原因就是少了最后一步 ``git push``。记住：``commit`` 只存进你自己的保险箱，``push`` 才寄给远方。
