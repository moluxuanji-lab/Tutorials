Git 服务器搭建
==============

.. meta::
   :group: 协作与工具
   :summary: 用裸存储库搭建私有 Git 服务器，配置 SSH 证书登录，并了解 GitLab 的安装与使用流程。

上一章节中我们远程仓库使用了 Github。Github 公开的项目是免费的，2019 年开始 Github 私有存储库也可以无限制使用。

当然我们也可以自己搭建一台 Git 服务器作为私有仓库使用。本章介绍两种方案：最简单的**裸存储库**方式，以及功能完整的 **GitLab**。

一、使用裸存储库（Bare Repository）
------------------------------------

裸存储库没有工作区，只保存版本数据，专门用来被克隆、被推送，是搭建 Git 服务器的最小方案。

**1、安装 Git**

Ubuntu 服务器上安装 Git：

.. code-block:: bash

   sudo apt install git

如果你使用的系统是 CentOS/RedHat 安装命令为：

.. code-block:: bash

   yum -y install git-core

Fedora 安装命令：

.. code-block:: bash

   # yum install git       (Fedora 21 及之前的版本)
   # dnf install git       (Fedora 22 及更高新版本)

接下来我们创建一个 git 用户组和用户，用来运行 git 服务：

.. code-block:: bash

   groupadd git
   useradd git -g git

**2、创建裸存储库**

登录到 Git 用户，然后在其 home 目录下创建一个裸存储库：

.. code-block:: bash

   sudo su - git

首先我们选定一个目录作为 Git 仓库，假定是 ``/home/gitrepo/demo.git``，在 ``/home/gitrepo`` 目录下输入命令：

.. code-block:: bash

   cd /home
   mkdir gitrepo
   chown git:git gitrepo/
   cd gitrepo
   git init --bare demo.git

以上命令 Git 创建一个空仓库，服务器上的 Git 仓库通常都以 ``.git`` 结尾（以下为实际运行验证的输出）：

.. code-block:: text

   Initialized empty Git repository in /home/gitrepo/demo.git/

然后，把仓库所属用户改为 git（如果是其他用户操作，比如 root）：

.. code-block:: bash

   chown -R git:git demo.git

**3、创建证书登录**

将你的公钥添加到 ``~/.ssh/authorized_keys`` 中，允许远程访问。

收集所有需要登录的用户的公钥，公钥位于 ``id_rsa.pub`` 文件中，把我们的公钥导入到 ``/home/git/.ssh/authorized_keys`` 文件里，一行一个。

如果没有该文件创建它：

.. code-block:: bash

   cd /home/git/
   mkdir .ssh
   chmod 755 .ssh
   touch .ssh/authorized_keys
   chmod 644 .ssh/authorized_keys
   # 在文件中添加你的 SSH 公钥

**4、克隆仓库**

.. code-block:: bash

   git clone git@192.168.45.4:/home/gitrepo/demo.git

克隆一个刚建好的空仓库时，Git 会给出提示（实际运行验证）：

.. code-block:: text

   Cloning into 'demo'...
   warning: You appear to have cloned an empty repository.
   done.

192.168.45.4 为 Git 所在服务器 IP，你需要将其修改为你自己的 Git 服务 IP。这样我们的 Git 服务器安装就完成了。

在局域网内用文件路径同样可以直接充当“服务器”，上一章“Git 远程仓库”的全部演示，用的正是这种方式。

.. note::

   本地模拟极简“服务器”只需要两条命令：``git init --bare demo.git`` 在一台机器上建裸仓库，另一台机器 ``git clone demo.git`` 即可协作，团队共享时把它放到 SSH 可达的机器上即可。

二、使用 GitLab
---------------

GitLab 是一个功能强大的 Git 服务管理工具，适合中大型团队，提供了丰富的用户管理、CI/CD、代码审查等功能。

**1、安装 GitLab**

根据 `GitLab 官方文档 <https://about.gitlab.com/install/>`_ 安装 GitLab。例如，在 Ubuntu 上：

.. code-block:: bash

   sudo apt-get update
   sudo apt-get install -y curl openssh-server ca-certificates tzdata perl
   curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ee/script.deb.sh | sudo bash
   sudo EXTERNAL_URL="http://yourdomain" apt-get install gitlab-ee

``EXTERNAL_URL`` 要设置自己的域名，或者公网 IP，比如：

.. code-block:: bash

   sudo EXTERNAL_URL=101.132.XX.XX yum install -y gitlab-ee

**2、配置 GitLab**

安装完成后，打开浏览器访问 ``http://yourdomain``，设置管理员账户。首次登录使用用户名 root，初始密码可以这样获取：

.. code-block:: bash

   sudo cat /etc/gitlab/initial_root_password

**3、创建项目**

登录 GitLab，在主页点击 **Create a project**，选择 **Create blank project**，设置 Project name 和 Project URL，然后点击 **Create project**。本文以 mywork 项目为例进行说明。

**4、生成密钥对文件并获取公钥**

安装 Git 工具（已安装跳过）：

.. code-block:: bash

   sudo apt-get install git

生成密钥对文件 ``id_rsa``：

.. code-block:: bash

   ssh-keygen

生成密钥对的过程中，系统会提示输入密钥对存放目录（默认为当前用户目录下的 ``.ssh/id_rsa``）和密钥对密码，您可以手动输入，也可以按 Enter 保持默认。生成后，查看并复制公钥文件内容：

.. code-block:: bash

   cat .ssh/id_rsa.pub

**5、添加 SSH key**

在当前 project 页面，点击 **Add SSH key**，将公钥文件 ``id_rsa.pub`` 中的内容粘贴到 Key 所在的文本框中，点击 **Add key**。完成后复制 Clone 链接，该链接在进行克隆操作时需要使用。

三、使用 GitLab
---------------

**1、配置使用 Git 仓库的人员信息，包含用户名和邮箱：**

.. code-block:: bash

   git config --global user.name "testname"
   git config --global user.email "abc@example.com"

**2、克隆已创建的项目到本地：**

.. code-block:: bash

   git clone git@101.132.XX.XX:root/mywork.git

**3、上传文件到 GitLab 服务器：**

进入项目目录：

.. code-block:: bash

   cd mywork/

创建需要上传到 GitLab 中的目标文件：

.. code-block:: bash

   echo "test" > test.sh

将目标文件或者目录复制到项目目录下并纳入版本控制：

.. code-block:: bash

   cp test.sh ./
   git add test.sh
   git commit -m "add test.sh"
   git push -u origin main

推送成功后，在网页中就能看到 ``test.sh`` 已经同步到 GitLab 服务器中。

四、推送即部署：post-receive 钩子
--------------------------------

裸存储库没有工作区，只负责保存提交。如果希望服务器一收到推送就把最新代码检出到网站目录，可以在裸仓库里挂一个 ``post-receive`` 钩子，把“push”变成“部署”。

**1、准备裸仓库与部署目录**

.. code-block:: bash

   mkdir -p /home/gitrepo/deploy
   cd /home/gitrepo
   git init --bare server.git

**2、编写钩子脚本**

钩子文件位于 ``server.git/hooks/post-receive``，每次 push 接收完成后由服务端执行：

.. code-block:: bash

   #!/bin/sh
   GIT_WORK_TREE=/home/gitrepo/deploy git checkout -f

给它加上可执行权限：

.. code-block:: bash

   chmod +x server.git/hooks/post-receive

**3、推送并验证部署**

.. code-block:: bash

   git clone server.git local
   cd local
   echo "deployed by hook" > app.txt
   git add app.txt
   git commit -m "add app"
   git push origin master
   ls ../deploy
   cat ../deploy/app.txt

输出结果（以下为实际运行验证，部署目录换成了本机路径）：

.. code-block:: text

   warning: You appear to have cloned an empty repository.
   To ../server.git
    * [new branch]      master -> master
   app.txt
   deployed by hook

推送一完成，``deploy`` 目录里就出现了最新的 ``app.txt``，服务器端的网站目录不需要人工登录更新。

.. warning::

   ``checkout -f`` 会强制覆盖部署目录中的所有改动，所以部署目录只作为“产物出口”，不要在里面手工修改文件。钩子脚本以运行 Git 服务的用户身份执行，``GIT_WORK_TREE`` 指向的目录必须对该用户可写；脚本第一行的解释器路径要正确，Windows 上编辑过钩子后注意不要带入 CRLF，否则会报 ``bad interpreter``。

.. csv-table:: 私有 Git 服务方案对比
   :header: "方案", "适用场景", "特点"

   "裸存储库 + SSH", "小团队、内网、备份", "零依赖，几分钟搭建，只有版本库功能"
   "GitLab CE", "中大型团队、需要评审与 CI/CD", "功能完整，包含 Web 界面、用户权限、流水线"
   "Gitea / Forgejo", "轻量自托管", "单个二进制部署，资源占用小，界面友好"
   "GitHub / Gitee 托管", "开源项目、跨团队协作", "免运维，私有仓库有免费额度"

.. tip::

   自建服务器后一定要做好两件事：把 ``authorized_keys`` 收紧到需要的成员，以及定期 ``git clone --bare`` 备份仓库目录。版本库只有一个副本时，它自己也需要备份。
