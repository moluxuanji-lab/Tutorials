Docker 与第三方 Jellyfin
========================

.. meta::
   :group: 运维
   :summary: 在 fnOS 的 Docker 应用中用官方镜像搭建局域网媒体服务器。

Docker 项目
-----------

在 fnOS 桌面打开「Docker」；若尚未安装，先到「应用中心」安装。使用 Docker 中的 Compose 项目入口创建项目，或导入 Compose 文件。不同版本的按钮名称可能不同。本例使用 Jellyfin 项目发布的官方镜像，不使用不明一键脚本。

准备三个独立目录：配置、缓存、测试媒体。用实际 NAS 本机路径替换 YAML 中的路径，用实际只读媒体账号的数字 UID/GID 替换 ``1000:1000``；确认该账号可写入配置和缓存、可读取和遍历测试媒体目录，但没有 NAS 管理权限。不要用全盘授权来解决权限问题。

.. code-block:: yaml

   services:
     jellyfin:
       image: jellyfin/jellyfin:latest
       user: "1000:1000"
       ports:
         - "192.0.2.10:8096:8096"
       volumes:
         - "/example/jellyfin/config:/config"
         - "/example/jellyfin/cache:/cache"
         - "/example/jellyfin/media:/media:ro"

``192.0.2.10`` 是文档占位地址，换成 NAS 实际持有、且仅在可信网络可达的地址；如果使用 Hyper-V Default Switch，就填来宾地址，从 Windows 宿主访问。不要把端口绑定到错误的 Windows 地址，也不要在路由器转发 8096。首次试用完成后记录镜像版本，日常部署可选择官方明确的版本标签，以免每次重新拉取都切换版本。

验收与更新
----------

1. 启动项目并检查容器状态、日志。访问 ``http://NAS实际地址:8096/``，完成 Jellyfin 首次设置。首次需要创建 Jellyfin 自身管理员；它不是 fnOS 管理员，之后日常播放另建普通用户。
2. 建立一个媒体库，选择容器内的 ``/media``。等扫描完成，用普通用户播放测试文件，并确认不相关目录不会显示。容器没有特权、没有挂载 Docker 套接字、没有挂载宿主系统目录；媒体挂载保持只读。
3. 更新前先备份配置目录，记下旧镜像版本；更新后重查登录、媒体库和播放。重新创建容器时复用配置目录，不要删除卷来排查一般播放问题。

此处只检查了 Compose 示例的 YAML 语法，未在本教程的 fnOS 虚拟机上部署或验证播放。该例不启用 GPU 或硬件转码。虚拟机内的 Docker 不能默认使用 Windows 宿主的显卡。
