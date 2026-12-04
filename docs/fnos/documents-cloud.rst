Paperless-ngx 与 Nextcloud
============================================================

.. meta::
   :group: 运维
   :summary: 用样本文件区分文档 OCR 归档和协作文件共享。

Paperless-ngx 文档归档
--------------------------------

根据 `Paperless-ngx 官方安装仓库 <https://github.com/paperless-ngx/paperless-ngx>`_ 选择适合的 Compose 部署文件。把数据库和应用数据放在专用持久目录，按官方说明配置 OCR 语言，只让可信内网访问。使用一份没有隐私的扫描 PDF 从 Web 界面上传，等待队列完成后搜索已知文字、检查标签，并下载归档时保留的原始文件。

Nextcloud 文件协作
--------------------------------

根据 `Nextcloud 官方安装手册 <https://docs.nextcloud.com/server/latest/admin_manual/installation/>`_ 选择部署方式，配置单独的数据目录和数据库。管理员只做初始化，再创建两个测试账号。从一个账号上传一份小文件，并以只读方式共享给另一个账号。切换账号确认读者可以下载，却不能上传或替换文件。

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
