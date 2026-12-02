Sourcetree 使用教程
==================

.. meta::
   :group: 协作与工具
   :summary: 认识 Sourcetree 这款图形化 Git 客户端：安装、连接 GitHub 账户、创建与添加本地仓库，以及界面操作与命令的对照。

一、Sourcetree 简介
-------------------

Git 有很多图形界面工具（GUI），比如 Sourcetree、GitHub Desktop、TortoiseGit 等。

Sourcetree 是一个 Git 客户端管理工具，适用于 Windows 和 Mac 系统。

Sourcetree 简化了开发者与代码仓库之间的 Git 操作方式，我们可以通过界面菜单很方便地处理 Git 操作，而不需要通过命令。

通过 Sourcetree，我们可以管理所有的 Git 库，无论是远程还是本地的。Sourcetree 支持 Bitbucket、GitHub 以及 GitLab 等远程仓库。

它特别适合这些场景：

* 不熟悉命令行的新手，先把“工作区、暂存区、提交、分支”这些概念通过可视化界面建立直觉。
* 复杂的分支合并与冲突解决，图形化的差异对比比纯文本更容易看清。
* 提交历史、分支拓扑图的浏览与检索。

二、Sourcetree 安装
-------------------

我们可以在 Sourcetree 官网 `https://www.sourcetreeapp.com/ <https://www.sourcetreeapp.com/>`_ 直接点击下载按钮来下载，历史版本可以查看 `https://www.sourcetreeapp.com/download-archives <https://www.sourcetreeapp.com/download-archives>`_。

下载完成后，解压 ZIP 文件，双击应用程序文件（Windows 为 EXE 或 Mac 为 DMG）进行安装。

安装过程中，我们只需要同意 Atlassian 客户协议并点击 Continue 即可。创建 Bitbucket 账户可跳过初始设置，加载 SSH 密钥时如果有会默认加载进来，也可以后面再设置。按照提示操作，直到您完成设置。如果您还没有准备好克隆存储库，请单击 Skip Setup。

三、连接 Github 账户
--------------------

如果你还没有 Github 账户需要创建一个，可以参考“Git 远程仓库（Github）”一章。

接下来我们将介绍使用 Sourcetree 管理我们的 Github 账户。

我们可以将多个帐户添加到 Sourcetree：

* 单击右上角的按钮并选择**帐户**。
* 通过添加账户按钮添加 Github 账户，按提示完成 OAuth 授权。

Github 账户添加完成后，就可以直接克隆我们自己的账户下的仓库，也可以克隆其他远程仓库。

克隆完成后，我们就可以在图形界面里直接进行提交、拉取、合并等操作：选中变更的文件勾选“已暂存”，填写提交说明点击“提交”，再点“推送”按钮同步到远程。

四、创建本地仓库
----------------

单击**新建**，然后选择**创建本地仓库**。

输入您的目标路径和存储库名称，然后点击**创建**。创建完成后就会显示在本地的仓库列表中。

如果我们本地已经存在一个仓库，可以直接添加它：点击**新建**，然后点击**添加已经存在的本地仓库**，选择包含 ``.git`` 目录的文件夹即可。

五、界面操作与命令对照
----------------------

Sourcetree 的每个按钮背后都是一条 git 命令。理解这层对应关系，就能在“图形界面”与“命令行”之间自由切换：

.. csv-table:: Sourcetree 常用操作与 Git 命令对照
   :header: "Sourcetree 操作", "对应命令", "说明"

   "克隆（Clone）", "``git clone <url>``", "从远程仓库下载完整副本"
   "暂存文件（勾选“已暂存”）", "``git add <file>``", "把修改登记到暂存区"
   "提交（Commit）", "``git commit -m "..."``", "把暂存区快照写入版本库"
   "拉取（Pull）", "``git pull``", "取回远程更新并合并"
   "推送（Push）", "``git push``", "把本地提交发送到远程"
   "获取（Fetch）", "``git fetch``", "只取回远程更新，不自动合并"
   "分支（Branch）", "``git branch`` / ``git switch -c``", "创建、切换分支"
   "合并（Merge）", "``git merge <branch>``", "把指定分支合并进当前分支"
   "贮藏（Stash）", "``git stash``", "把未完成的改动临时收起"
   "丢弃变更（Discard）", "``git restore <file>``", "撤销工作区未暂存的修改"
   "标签（Tag）", "``git tag -a <name>``", "给当前提交打上版本标签"
   "在终端中打开", "—", "Sourcetree 自带 Git Bash 入口，随时切回命令行"

.. note::

   图形工具能掩盖 Git 的运行细节，但无法替代对模型的理解。建议初学者先用命令行完成几轮完整的 add → commit → push 流程，再使用 Sourcetree 提升效率——出问题时，你才知道界面背后到底执行了什么。

.. tip::

   Sourcetree 官方支持 Windows 与 macOS。Linux 用户可以选择功能类似的 GitKraken、Gittyup，或 VS Code 内置的源代码管理面板。
