Git 安装配置
============

.. meta::
   :group: 入门
   :summary: 在 Linux、Windows、macOS 上安装 Git，配置用户信息、编辑器、合并工具与 SSH 密钥，并学会查看与验证配置。

在使用 Git 前我们需要先安装 Git。

Git 目前支持 Linux/Unix、Solaris、Mac 和 Windows 平台上运行。

Git 各平台安装包下载地址为：`http://git-scm.com/downloads <http://git-scm.com/downloads>`_。

一、Linux 平台上安装
-------------------

各大 Linux 平台可以使用包管理器（apt-get、yum 等）进行安装。

Debian/Ubuntu 安装最新稳定版本命令为：

.. code-block:: bash

   sudo apt-get install git

CentOS/RedHat 安装命令为：

.. code-block:: bash

   sudo yum -y install git-core

Fedora 安装命令：

.. code-block:: bash

   # yum install git       (Fedora 21 及之前的版本)
   # dnf install git       (Fedora 22 及更高新版本)

FreeBSD 安装命令：

.. code-block:: bash

   pkg install git

OpenBSD 安装命令：

.. code-block:: bash

   pkg_add git

Alpine 安装命令：

.. code-block:: bash

   apk add git

源码安装
~~~~~~~~

我们也可以在官网下载源码包来安装，最新源码包下载地址：`https://mirrors.edge.kernel.org/pub/software/scm/git/ <https://mirrors.edge.kernel.org/pub/software/scm/git/>`_，也可以在 GitHub 上克隆源码：

.. code-block:: bash

   git clone https://github.com/git/git

解压安装下载的源码包：

.. code-block:: bash

   tar -zxf git-2.56.0.tar.gz
   cd git-2.56.0
   make prefix=/usr/local all
   sudo make prefix=/usr/local install

二、Windows 平台上安装
---------------------

在 Windows 平台上安装 Git 同样轻松，可以直接从官网下载 exe 安装包并运行：

安装包下载地址：`https://gitforwindows.org/ <https://gitforwindows.org/>`_

直接官网下载也可以：`https://git-scm.com/download/win <https://git-scm.com/download/win>`_。

下载后，双击安装包，按提示点击 "Next" 开始安装。完成安装之后，就可以使用命令行的 git 工具（已经自带了 ssh 客户端）了，另外还有一个图形界面的 Git 项目管理工具。

在开始菜单里找到 **"Git" -> "Git Bash"**，会弹出 Git 命令窗口，你可以在该窗口进行 Git 操作。

使用 winget 工具
~~~~~~~~~~~~~~~~

如果你已经安装了 winget，可以使用以下命令来安装：

.. code-block:: powershell

   winget install --id Git.Git -e --source winget

三、Mac 平台上安装
------------------

通过 Homebrew 安装：

.. code-block:: bash

   brew install git

如果您想要安装 git-gui 和 gitk（git 的提交 GUI 和交互式历史记录浏览器），可以使用 Homebrew 进行安装：

.. code-block:: bash

   brew install git-gui

也可以使用图形化的 Git 安装工具，下载地址为：`https://sourceforge.net/projects/git-osx-installer/ <https://sourceforge.net/projects/git-osx-installer/>`_。

四、Git 配置
------------

Git 提供了一个叫做 ``git config`` 的命令，用来配置或读取相应的工作环境变量。这些环境变量决定了 Git 在各个环节的具体工作方式和行为。

这些变量可以存放在以下三个不同的地方：

* ``/etc/gitconfig`` 文件：系统中对所有用户都普遍适用的配置。若使用 ``git config`` 时用 ``--system`` 选项，读写的就是这个文件。
* ``~/.gitconfig`` 文件：用户目录下的配置文件只适用于该用户。若使用 ``git config`` 时用 ``--global`` 选项，读写的就是这个文件。
* 当前项目的 Git 目录中的配置文件（也就是工作目录中的 ``.git/config`` 文件）：这里的配置仅仅针对当前项目有效。

每一个级别的配置都会覆盖上层的相同配置，所以 ``.git/config`` 里的配置会覆盖 ``/etc/gitconfig`` 中的同名变量。

.. note::

   在 Windows 系统上，Git 会找寻用户主目录下的 ``.gitconfig`` 文件。主目录即 ``%USERPROFILE%`` 变量指定的目录，一般都是 ``C:\Users\<用户名>``。此外，Git 还会尝试找寻 Git 安装目录下的系统级配置文件。

用户信息
~~~~~~~~

配置个人的用户名称和电子邮件地址，这是为了在每次提交代码时记录提交者的信息：

.. code-block:: bash

   git config --global user.name "demo"
   git config --global user.email "you@example.com"

如果用了 **--global** 选项，那么更改的配置文件就是位于你用户主目录下的那个，以后你所有的项目都会默认使用这里配置的用户信息。

如果要在某个特定的项目中使用其他名字或者电邮，只要去掉 ``--global`` 选项重新配置即可，新的设定保存在当前项目的 ``.git/config`` 文件里。

文本编辑器
~~~~~~~~~~

设置 Git 默认使用的文本编辑器，一般可能会是 Vi 或者 Vim，如果你有其他偏好，比如 VS Code 的话，可以重新设置：

.. code-block:: bash

   git config --global core.editor "code --wait"

差异分析工具
~~~~~~~~~~~~

还有一个比较常用的是，在解决合并冲突时使用哪种差异分析工具。比如要改用 vimdiff 的话：

.. code-block:: bash

   git config --global merge.tool vimdiff

Git 可以理解 kdiff3、tkdiff、meld、xxdiff、emerge、vimdiff、gvimdiff、ecmerge 和 opendiff 等合并工具的输出信息，当然，你也可以指定使用自己开发的工具。

查看配置信息
~~~~~~~~~~~~

要检查已有的配置信息，可以使用 ``git config --list`` 命令：

.. code-block:: bash

   git config --list

输出结果类似如下：

.. code-block:: text

   user.name=demo
   user.email=you@example.com
   core.editor=code --wait
   merge.tool=vimdiff
   core.autocrlf=false

有时候会看到重复的变量名，那就说明它们来自不同的配置文件（比如 ``/etc/gitconfig`` 和 ``~/.gitconfig``），不过最终 Git 实际采用的是最后一个。

也可以直接查阅某个环境变量的设定，只要把特定的名字跟在后面即可，像这样：

.. code-block:: bash

   git config user.name

输出结果：

.. code-block:: text

   demo

增删改配置
~~~~~~~~~~

``git config`` 不只能读，也能增、改、删。以给 ``git status`` 配一个别名 ``st`` 为例（已实际运行验证）：

.. code-block:: bash

   git config --global --add alias.st status
   git config --global --list
   git config --global --get alias.st

输出结果：

.. code-block:: text

   user.name=demo
   user.email=you@example.com
   alias.st=status
   status

之后敲 ``git st`` 就等价于 ``git status``。删除这个配置用 ``--unset``：

.. code-block:: bash

   git config --global --unset alias.st
   git config --global --list

输出结果：

.. code-block:: text

   user.name=demo
   user.email=you@example.com

三种写法各有分工：``--add`` 追加（同一个键可以有多条值，例如多个 ``remote.origin.fetch``）、``git config key value`` 直接覆盖、``--unset`` 删除。``--list`` 只显示键值；若想知道每条配置来自哪个文件，加上 ``--show-origin``，每行前面会带上 ``file:/home/demo/.gitconfig`` 这样的来源路径。

配置分层与条件包含
~~~~~~~~~~~~~~~~~~

Git 配置分为三层，优先级从低到高（官方文档：`git-config <https://git-scm.com/docs/git-config>`_）：

.. csv-table::
   :header: "层级", "位置", "作用范围"

   "系统级", "``/etc/gitconfig``（Windows 在 Git 安装目录的 ``etc`` 下）", "本机所有用户"
   "全局级", "``~/.gitconfig`` 或 ``~/.config/git/config``", "当前用户的所有仓库"
   "仓库级", "``.git/config``", "仅当前仓库"

工作与个人身份分开时，不必每次手动改配置，用 ``includeIf`` 按目录自动加载：

.. code-block:: bash

   git config --global includeIf."gitdir:~/work/".path ~/.gitconfig-work

``~/.gitconfig-work`` 里可以再写一套 ``user.name`` / ``user.email`` / ``credential.helper``。``gitdir:`` 匹配仓库的 ``.git`` 目录，末尾的 ``/`` 表示该目录下的所有仓库；还有 ``gitdir/i:``（忽略大小写）等变体。想确认某条配置最终来自哪个文件：

.. code-block:: bash

   git config --list --show-origin

凭据存储：不必每次输入密码
~~~~~~~~~~~~~~~~~~~~~~~~~~

通过 HTTPS 访问远端时，每次 ``fetch`` / ``push`` 都要输入用户名和令牌。``credential.helper`` 可以让 Git 记住凭据（官方文档：`gitcredentials <https://git-scm.com/docs/gitcredentials>`_）：

.. code-block:: bash

   git config --global credential.helper cache                    # 内存缓存，默认 15 分钟
   git config --global credential.helper 'cache --timeout=3600'   # 改为 1 小时
   git config --global credential.helper store                    # 明文保存到 ~/.git-credentials

常见 helper 的区别：

* ``cache``：只存在内存里，超时或进程结束即失效，适合公用机器。
* ``store``：明文写入 ``~/.git-credentials``，方便，但任何能读该文件的程序都能拿到密码。
* Windows 的 Git for Windows 自带 ``manager``（Git Credential Manager）；macOS 用 ``osxkeychain``；Linux 桌面可用 ``libsecret``。它们把密码交给系统钥匙串，比明文安全。
* 配置多个 helper 时 Git 会依次尝试，直到拿到用户名和密码为止；把某个 helper 设为空字符串可以清空列表。

.. warning::

   ``store`` 保存的是明文。共享电脑或服务器上建议用 ``cache`` 或系统钥匙串；使用 Personal Access Token 时，令牌一旦泄露要立刻到托管平台吊销。凭据按主机（甚至协议）匹配，``https://example.com/a.git`` 的凭据也会用于同一主机下的其他仓库。

换行符：core.autocrlf 与 .gitattributes
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Windows 使用 CRLF，Linux/macOS 使用 LF。Git 可以在提交与检出时自动转换（官方文档：`git-config <https://git-scm.com/docs/git-config>`_ 中的 ``core.autocrlf``）：

.. code-block:: bash

   git config --global core.autocrlf true    # Windows：提交转 LF，检出转 CRLF
   git config --global core.autocrlf input   # Linux/macOS：提交转 LF，检出保持 LF
   git config --global core.autocrlf false   # 完全不转换

团队协作更推荐在仓库里放一个 ``.gitattributes``，让规则随代码一起分发：

.. code-block:: text

   * text=auto
   *.sh  text eol=lf
   *.bat text eol=crlf
   *.png binary

已经提交的文件不会被新规则自动改写，需要重新规范化后再提交：

.. code-block:: bash

   git add --renormalize .
   git status

.. tip::

   换行符配置不统一时，最常见的事故是“只改了一行，diff 却显示整个文件都变了”。提交前先确认 ``core.autocrlf`` 与 ``.gitattributes`` 是否一致。

生成 SSH 密钥（可选）
~~~~~~~~~~~~~~~~~~~~

如果你需要通过 SSH 进行 Git 操作，可以生成 SSH 密钥并添加到你的 Git 托管服务（如 GitHub、GitLab 等）上：

.. code-block:: bash

   ssh-keygen -t rsa -b 4096 -C "you@example.com"

按提示完成生成过程，一路回车使用默认值即可：

.. code-block:: text

   Generating public/private rsa key pair.
   Enter file in which to save the key (/home/demo/.ssh/id_rsa):
   Enter passphrase (empty for no passphrase):
   Enter same passphrase again:
   Your identification has been saved in /home/demo/.ssh/id_rsa.
   Your public key has been saved in /home/demo/.ssh/id_rsa.pub.
   The key fingerprint is:
   SHA256:o4bsEqtQMteFJQv4MPKd9Rmm7CxYldvRhWI2J9pdiZw you@example.com
   The key's randomart image is:
   +---[RSA 4096]----+
   | .. . .. o =..   |
   |=  . =+ X E o    |
   |.= .o=.@ X .     |
   |  o.+.= = .      |
   |o oo.o  S        |
   | =o...o. .       |
   |.  oo.o          |
   |. o. .           |
   |.. ..            |
   +----[SHA256]-----+

成功的话会在 ``~/`` 下生成 ``.ssh`` 文件夹，进去打开 ``id_rsa.pub``，复制里面的 key，添加到相应托管平台的 SSH Keys 设置中。

生成的公钥（``~/.ssh/id_rsa.pub``）内容形如一行长字符串，开头是密钥类型，结尾是备注（密钥内容每次生成都不同）：

.. code-block:: text

   ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDkFjOBKrjbcFhPvb4zzSvrM2u8... you@example.com

验证安装
~~~~~~~~

在终端或命令行中运行以下命令，确保 Git 已正确安装并配置：

.. code-block:: bash

   git --version
   git config --list

输出结果：

.. code-block:: text

   git version 2.56.0.windows.4
   user.name=demo
   user.email=you@example.com

.. tip::

   ``git config`` 支持完整的增删改查：用 ``git config --global --add user.name xxx`` 追加、``git config --global user.name xxx`` 修改、``git config --global --unset user.name`` 删除，以及 ``git config -e [--global]`` 直接用编辑器打开配置文件。
