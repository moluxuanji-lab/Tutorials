Immich 照片管理
============================================================

.. meta::
   :group: 运维
   :summary: 配置 Immich 的上传目录、数据库和账号，上传样本后回读原图。

准备 Compose 项目
--------------------------------

先打开 fnOS 桌面的「Docker」确认能进入 Compose 项目列表。用「文件管理」建一个空的项目目录，再分别建上传目录和数据库目录。右击目录看「详细信息」，有「复制原始路径」时复制本机绝对路径；不同版本菜单文字可能不同。不要把博主演示的存储池号或 UID 当成自己的路径。按 `Immich 官方 Compose 安装说明 <https://docs.immich.app/install/docker-compose/>`_ 下载同一发行版本的 Compose 文件和环境示例。在新项目目录放好两个文件，把环境示例保存为 ``.env``（不是 ``.env.txt``）。看不到它时，先在文件管理器打开隐藏文件显示。可对照 `Slarker 的飞牛 Compose 图文 <https://wiki.slarker.me/fnos/immich.html#通过-compose-安装-immich>`_ 确认界面入口；文章截图的镜像标签、默认密码和路径只用于识别界面，本章仍按同一当前官方发布的配置填写。保留官方文件的其他变量，按这几项填写：

.. code-block:: text

   UPLOAD_LOCATION=/example/immich/library
   DB_DATA_LOCATION=/example/immich/postgres
   DB_PASSWORD=REPLACE_WITH_LONG_RANDOM_ALPHANUMERIC_PASSWORD

把路径换成 NAS 上分开的可写目录。数据库目录必须在本地文件系统上，不放到 SMB/NFS。把示例密码替换为单独生成的长随机字母数字串，不提交 ``.env``。保留同一版本官方 Compose 的服务、镜像与数据库配置，不自行删减。

启动和登录
--------------------------------

如官方文件的端口映射包含 ``2283:2283``，改成只绑定可信内网接口的 ``192.0.2.10:2283:2283``，左侧 IP 换成 NAS 的实际地址。不要转发到公网。网页操作用「Docker → Compose → 新增项目」，选择存放两个文件的项目文件夹并从现有配置创建，再在项目列表打开项目查看容器和日志。以下是已具备受控命令行访问时的等价步骤；两种操作选一种，不创建第二个重名项目：

.. code-block:: bash

   docker compose config --quiet
   docker compose up -d
   docker compose ps
   docker compose logs --tail 50 immich-server

第一条无报错只说明 Compose 配置能解析。使用可信网络打开 NAS 的 2283 端口，完成初始化并创建普通测试账号。预期能打开 Immich 登录页，数据库、缓存及主服务没有持续重启。如果容器一直重启，先进项目里找最先失败的服务：主服务报连不上数据库，先核对数据库日志、目录权限和同版本的两个配置文件；不要先删除数据库目录。若页面可用但人脸识别失败，先查机器学习容器日志，不要把整个照片库重建。

上传和回读
--------------------------------

用普通账号上传两张测试图，下载其中一张原图并核对哈希，不能只看相册缩略图。还原时需要媒体文件和数据库，两者应该一起备份。一次上传成功不代表备份已验证；备份与恢复按 `Immich 官方维护手册 <https://docs.immich.app/administration/backup-and-restore/>`_ 在独立测试环境演练，不覆盖在用数据库。

本章步骤按项目文档整理，未在本课程的 fnOS 虚拟机部署。
