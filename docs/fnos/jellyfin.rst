Docker 与第三方 Jellyfin
========================

.. meta::
   :group: 运维
   :summary: 在 fnOS 的 Docker 应用中用官方镜像搭建局域网媒体服务器。

Docker 项目
-----------

在 fnOS 桌面打开「Docker」；若尚未安装，先到「应用中心」安装。使用 Docker 中的 Compose 项目入口创建项目，或导入 Compose 文件。不同版本的按钮名称可能不同。本例使用 `Jellyfin 官方容器镜像 <https://jellyfin.org/docs/general/installation/container/>`_。先在 Docker 的容器列表看是否已有影视服务占用 8096；如有，先改新项目的宿主端口（例如 18096），不停止正在用的旧服务。

先在飞牛「文件管理」建配置、缓存和测试媒体三个目录，媒体目录里只放一部有权使用的视频。打开目录详情，记录 NAS 的本地路径，不用 Windows 盘符、SMB 网络路径或容器路径来填 YAML 左侧。目录规划可对照 `Voiddd 的飞牛影视库目录示例 <https://ld000.space/posts/2026-4-fnos-docker-media-stack/>`_；本章只借用区分应用数据与媒体的做法，不安装其自动下载栈。用实际 NAS 本机路径替换 YAML 中的路径，用实际只读媒体账号的数字 UID/GID 替换 ``1000:1000``；确认该账号可写入配置和缓存、可读取和遍历测试媒体目录，但没有 NAS 管理权限。不要用全盘授权来解决权限问题。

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

在 Docker 的「Compose」点新增项目，选择存放 Compose 文件的目录，使用已有文件创建，或把示例保存为项目的 Compose 文件。确认端口、目录权限和容器用户后再启动。若 Docker 组件本身打不开，先从应用中心查看安装状态；没有 Docker 日志时，不要把错误归到 Jellyfin。

验收与更新
----------

1. 启动项目并检查容器状态、日志。用前面选定的主机端口访问，默认是 ``http://NAS实际地址:8096/``；改用 18096 时，浏览器地址也用 18096。完成 Jellyfin 首次设置。首次需要创建 Jellyfin 自身管理员；它不是 fnOS 管理员，之后日常播放另建普通用户。
2. 管理后台进入「媒体库」新增一个测试库，先选实际内容类型，再在文件夹选择里填容器内的 ``/media``。等扫描完成，用普通用户打开授权媒体库播放测试文件，检查进度能走、声音和字幕正常；不相关目录不应显示。容器没有特权、没有挂载 Docker 套接字、没有挂载宿主系统目录；媒体挂载保持只读。
3. 更新前先备份配置目录，记下旧镜像版本；更新后重查登录、媒体库和播放。重新创建容器时复用配置目录，不要删除卷来排查一般播放问题。

如果容器未启动，先看日志是否提示端口占用、挂载不存在或配置目录无写权限。容器运行但媒体库为空时，先核对文件在宿主目录里确实存在，再看 Jellyfin 是否能读取容器内的 ``/media``。该作者的实作还记录了 `自动发现端口冲突 <https://ld000.space/posts/2026-4-fnos-docker-media-stack/>`_；本章手工输地址，不依赖 7359/UDP，也不要求开启 host 网络。

此处只检查了 Compose 示例的 YAML 语法，未在本教程的 fnOS 虚拟机上部署或验证播放。该例不启用 GPU 或硬件转码。虚拟机内的 Docker 不能默认使用 Windows 宿主的显卡。
