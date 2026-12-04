Immich 照片管理
============================================================

.. meta::
   :group: 运维
   :summary: 配置 Immich 的上传目录、数据库和账号，上传样本后回读原图。

准备 Compose 项目
--------------------------------

先确认 fnOS 的 Docker 和 Compose 可用。按 `Immich 官方 Compose 安装说明 <https://docs.immich.app/install/docker-compose/>`_ 下载同一发行版本的 Compose 文件和环境示例。在一个新项目目录里把环境示例保存为 ``.env``；保留官方文件的其他变量，按这几项填写：

.. code-block:: text

   UPLOAD_LOCATION=/example/immich/library
   DB_DATA_LOCATION=/example/immich/postgres
   DB_PASSWORD=REPLACE_WITH_LONG_RANDOM_ALPHANUMERIC_PASSWORD

把路径换成 NAS 上分开的可写目录。数据库目录必须在本地文件系统上，不放到 SMB/NFS。把示例密码替换为单独生成的长随机字母数字串，不提交 ``.env``。保留同一版本官方 Compose 的服务、镜像与数据库配置，不自行删减。

启动和登录
--------------------------------

如官方文件的端口映射包含 ``2283:2283``，改成只绑定可信内网接口的 ``192.0.2.10:2283:2283``，左侧 IP 换成 NAS 的实际地址。不要转发到公网。在该项目目录执行：

.. code-block:: bash

   docker compose config --quiet
   docker compose up -d
   docker compose ps
   docker compose logs --tail 50 immich-server

第一条无报错只说明 Compose 配置能解析。使用可信网络打开 NAS 的 2283 端口，完成初始化并创建普通测试账号。如果页面打不开，先核对地址、监听配置和服务日志。

上传和回读
--------------------------------

用普通账号上传两张测试图，下载其中一张原图并核对哈希，不能只看相册缩略图。还原时需要媒体文件和数据库，两者应该一起备份；一次上传成功不代表备份已验证；备份与恢复按 `Immich 官方维护手册 <https://docs.immich.app/administration/backup-and-restore/>`_ 在独立测试环境演练，不覆盖在用数据库。

本章步骤按项目文档整理，未在本课程的 fnOS 虚拟机部署。
