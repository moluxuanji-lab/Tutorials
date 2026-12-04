GitHub 账号与安全设置
=====================

.. meta::
   :group: 入门
   :summary: 从注册、邮箱验证到双重认证、SSH 密钥与个人访问令牌，把账号的安全底座打好。

开始协作前，先把账号安全配置好。GitHub 支持密码登录，但**命令行推送并不接受账号密码**，必须使用 SSH 密钥、个人访问令牌（PAT）或 GitHub CLI / Git Credential Manager。本章把这些方式一次讲清。

一、注册与邮箱验证
------------------

1. 打开 `github.com/signup <https://github.com/signup>`_，填写邮箱、密码与用户名。
2. 用户名会成为个人主页地址（``https://github.com/<username>``）和仓库 URL 的一部分，之后可以改，但旧链接不会自动跳转，尽量一次选好。
3. 到邮箱里点击验证链接。未验证邮箱无法创建 Actions、无法使用某些协作功能。
4. 在 **Settings → Public profile** 完善姓名、简介、头像与所在地；这些信息会显示在提交记录与 PR 中。

.. tip::

   想放一张个人主页 README？创建一个与用户名同名的仓库（例如 ``octocat/octocat``），在其中写 ``README.md``，它会自动显示在你的个人主页顶部。

二、启用双重认证（2FA）
-----------------------

GitHub 支持 TOTP 应用、Passkey、安全密钥三种第二因素。开启位置：**Settings → Password and authentication → Two-factor authentication → Enable**。

1. 选择验证方式。最通用的是 TOTP：用 1Password、Authy、Google Authenticator 等扫描二维码，保存生成的密钥。
2. 输入应用显示的 6 位验证码完成绑定。
3. **下载恢复码并离线保存**。手机丢失时，恢复码是最后的登录手段；每个恢复码只能使用一次。
4. 在同一页面检查 **Sessions**，退出不再使用的设备；**Security log** 可以看到登录与敏感操作记录。

组织可以强制成员开启 2FA。若你经常向开源组织贡献代码，提前开启可以避免被权限策略挡在门外。

三、配置 SSH 密钥
-----------------

SSH 方式推送不需要每次输入令牌，适合日常开发。密钥是“私钥留在本机、公钥交给 GitHub”的非对称凭据。

**1、生成密钥**

.. code-block:: bash

   ssh-keygen -t ed25519 -C "you@example.com"

按提示选择保存路径（默认 ``~/.ssh/id_ed25519``），可以设置一个口令（passphrase）。Ed25519 是当前推荐的算法；老系统若不支持，可用 ``-t rsa -b 4096``。

**2、把私钥交给 ssh-agent 管理**

macOS / Linux：

.. code-block:: bash

   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519

Windows（管理员 PowerShell 中启动服务，只需一次）：

.. code-block:: powershell

   Get-Service ssh-agent | Set-Service -StartupType Automatic
   Start-Service ssh-agent
   ssh-add $env:USERPROFILE\.ssh\id_ed25519

**3、把公钥添加到 GitHub**

复制公钥内容：

.. code-block:: bash

   cat ~/.ssh/id_ed25519.pub

在 GitHub 的 **Settings → SSH and GPG keys → New SSH key**，Title 填机器名（如“Office PC”），Key type 选 **Authentication Key**，粘贴以 ``ssh-ed25519`` 开头的整行内容并保存。

**4、测试连接**

.. code-block:: bash

   ssh -T git@github.com

首次连接会询问是否信任 ``github.com`` 的主机指纹，输入 ``yes``。成功时显示（官方示例，用户名会替换成你自己的）：

.. code-block:: text

   Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.

之后克隆仓库时选 SSH 地址：

.. code-block:: bash

   git clone git@github.com:USERNAME/REPO.git

.. warning::

   私钥（没有 ``.pub`` 后缀的那个文件）永远不要发给任何人，也不要提交进仓库。一台机器一把密钥，丢失后到 GitHub 删除旧公钥并重新生成。

四、个人访问令牌（PAT）
-----------------------

需要 HTTPS 访问、调用 API 或在没有 SSH 的环境里推送时，用 PAT 代替密码。GitHub 目前有两种：

* **Fine-grained token（细粒度）**：推荐。可限定资源所有者、仓库范围与具体权限，安全性更好。
* **Tokens (classic)**：按 scope 授权，一次可能拿到整个账号的读写权限；只在细粒度令牌不支持的场景使用。

创建位置：**Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**。

1. 填 Token name，选择 Expiration（建议 30～90 天，按需最短）。
2. Resource owner 选择个人账号或组织。
3. Repository access 选 “Only select repositories”，只勾选需要的仓库。
4. Permissions 按最小权限勾选，例如只读代码选 **Contents: Read**；要推送到仓库才给 **Contents: Read and write**。
5. 生成后立刻复制保存——页面关闭后就再也看不到明文。

命令行使用令牌时，把它当作密码：

.. code-block:: bash

   git clone https://github.com/USERNAME/REPO.git
   # Username: 你的用户名
   # Password: 粘贴 PAT，而不是账号密码

更省事的方式是交给凭据助手保存，或者直接用 GitHub CLI 登录：

.. code-block:: bash

   gh auth login        # 按提示选择 GitHub.com、HTTPS/SSH、浏览器或令牌登录
   gh auth status       # 查看当前登录账号与令牌权限

.. csv-table:: 三种认证方式怎么选
   :header: "方式", "适用场景", "注意点"

   "SSH 密钥", "日常开发、频繁推送", "一机一钥，私钥不外泄"
   "PAT", "HTTPS、API、CI 或无 SSH 环境", "最小权限、设置过期、丢失即吊销"
   "GitHub CLI / GCM", "不想手工管理令牌", "令牌交给系统钥匙串保管"

五、账号安全清单
----------------

* 开启 2FA，并把恢复码离线保存。
* 定期检查 **Settings → Sessions** 与 **Security log**。
* PAT 设最短有效期与最小权限；不再使用的令牌立即删除。
* 提交前用 ``git status`` 与 ``git diff --cached`` 确认没有 ``.env``、私钥、令牌。
* 公开仓库默认全网可见；敏感项目使用私有仓库，并谨慎添加协作者。
* 组织所有者可开启 IP 允许列表、强制 2FA、限制 PAT 类型，把个人习惯变成团队策略。

.. note::

   本节涉及 GitHub 网页的操作步骤来自 GitHub Docs；SSH 命令与 ``gh auth`` 的语法在本机核对过。真正的 SSH 握手与令牌登录需要你自己的账号，教程不代替你完成登录。
