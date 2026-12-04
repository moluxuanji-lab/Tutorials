Paperless-ngx 与 Nextcloud
============================================================

.. meta::
   :group: 运维
   :summary: 用样本文件区分文档 OCR 归档和协作文件共享。

Paperless-ngx 文档归档
--------------------------------

根据 `Paperless-ngx 官方安装仓库 <https://github.com/paperless-ngx/paperless-ngx>`_ 选择适合的 Compose 部署文件。把数据库和应用数据放在专用持久目录，按官方说明配置 OCR 语言，只让可信内网访问。先选一份没有隐私、带清晰文字的扫描 PDF。进入 Web 文档列表上传，等处理队列结束再搜索 PDF 正文中的一句话，而不是搜文件名。打一个测试标签，再下载原件做回读。可参考 `什么值得买作者的 Paperless 实用场景 <https://post.smzdm.com/p/al3xm738/>`_ 理解 OCR 后如何检索；其为作者自己的 NAS 实例，不视为 fnOS 同版本的部署保证，也不照搬作者改动过的 Compose。若只见等待或识别不出文字，分别查处理任务日志和 OCR 语言设置。

Nextcloud 文件协作
--------------------------------

根据 `Nextcloud 官方安装手册 <https://docs.nextcloud.com/server/latest/admin_manual/installation/>`_ 选择部署方式，先把配置、数据库和用户文件的存储位置区分开。可对照 `晓虎的飞牛 Nextcloud 文件布局 <https://blog.private-cloud.site/2026/02/05/%E9%A3%9E%E7%89%9BNas%E3%80%81Linux%E6%9C%8D%E5%8A%A1%E5%99%A8%E9%83%A8%E7%BD%B2Nextcloud%E6%8C%87%E5%8D%97/>`_ 理解数据分层；文章使用第三方镜像，不把它的容器路径、账号或密码套到官方部署。管理员只做初始化，再创建两个测试账号。在「文件」上传一份小文件，文件行打开共享面板，选择另一个本地测试用户，取消编辑等额外权限再保存。切换账号确认读者可以下载，却不能上传或替换文件。

验收和更新
--------------------------------

若使用官方 Compose 项目，在对应项目目录可用以下命令查看配置解析与运行状态；不要把包含密码的配置输出贴到公开讨论里：

.. code-block:: bash

   docker compose config --quiet
   docker compose ps

核对回读文件应使用原件，而不是 OCR 生成的衍生 PDF。Windows 上比较本地原件和回读件可用：

.. code-block:: powershell

   $before = Get-FileHash -LiteralPath 'C:\NAS-Test\probe.pdf' -Algorithm SHA256
   $after = Get-FileHash -LiteralPath 'C:\NAS-Readback\probe.pdf' -Algorithm SHA256
   $before.Hash -eq $after.Hash

预期 ``True``。更新前备份数据目录、配置和数据库；哈希通过只代表本次样本完整，仍要单独验证恢复。

本章步骤按项目文档整理，未在本课程的 fnOS 虚拟机部署。
