# fnOS 教程维护记录

核对：2026-12-04。以下资料不进入课程站点输出。

| 依据 | 关联内容 |
| --- | --- |
| [飞牛官方下载](https://fnnas.com/download) | x86 镜像与发布信息 |
| [fnOS 虚拟机安装说明](https://help.fnnas.com/articles/v1/start/install-virtual) | 官方虚拟化指引；本课的 Hyper-V 参数以本次实验为准 |
| [fnOS 安装和初始化](https://help.fnnas.com/articles/v1/start/install-os) | 启动安装、首次 Web 初始化 |
| [fnOS 创建存储空间](https://help.fnnas.com/articles/v1/volume/create) | 文件系统、磁盘选择、存储模式 |
| [飞牛 App 与连接](https://help.fnnas.com/articles/v1/start/install-app) | 默认 HTTP 5666 |
| [Microsoft：创建 Hyper-V 虚拟机](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-machine-in-hyper-v) | Hyper-V 管理器与安装介质 |
| [Microsoft：Hyper-V NAT](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/setup-nat-network) | NAT 的能力与访问范围 |

Windows 10 Pro x64 实验：第 1 代、2 vCPU、4 GiB、64 GiB 动态系统 VHDX、Default Switch，fnOS 1.2.1011 构建 3121。客体从系统盘启动并在宿主返回 HTTP 200；另挂 100 GiB 动态 SCSI VHDX，创建单盘 Basic/ext4，Web 文件上传与下载 SHA-256 一致。原实验通过 SCSI 热加；正文提供更保守的关机添加流程，未另外重跑。没有验证跨局域网、断电恢复或多盘冗余。

## 日常使用章节

| 依据 | 关联内容 |
| --- | --- |
| [团队文件共享](https://help.fnnas.com/articles/v1/file/team) | 成员权限和 SMB 挂载许可 |
| [文件权限](https://help.fnnas.com/articles/v1/file/acl) | SMB 沿用 fnOS 文件权限、继承与权限排查 |
| [飞牛 App 连接](https://help.fnnas.com/articles/v1/start/install-app) | 同网发现、地址和 FN ID |
| [手机照片备份](https://help.fnnas.com/articles/v1/photo/photo-backup) | 相册与手机权限、只备份新照片与历史照片 |
| [系统配置的备份与还原](https://help.fnnas.com/articles/v1/settings/sysrestore) | 配置备份与文件备份区别 |
| [文件版本与独立备份](https://help.fnnas.com/articles/v1/file-versoning/faq) | NAS 内历史数据不能代替独立备份 |
| [远程访问方式](https://help.fnnas.com/articles/v1/access/how-access) | FN ID、自动连接与中继 |
| [本地账号与飞牛账号](https://help.fnnas.com/articles/v1/contact/account-diff) | 本地凭据和云账号的职责 |

新增章节没有在装机实验开启 SMB、照片备份或 FN Connect；备份恢复是操作练习，不声称为实测记录。Windows UNC、Get-FileHash 是客户端通用操作。安装实验的实测边界不变。

## 应用章节

| 依据 | 关联内容 |
| --- | --- |
| [飞牛影视安装与媒体库](https://help.fnnas.com/articles/v1/media/media_install) | 应用中心安装、媒体库与元数据 |
| [飞牛影视媒体目录权限](https://help.fnnas.com/articles/v1/media/filepath) | 应用目录授权和账户边界 |
| [飞牛影视账户](https://help.fnnas.com/articles/v1/media/create_users) | 影视普通账号和媒体库权限 |
| [Jellyfin 容器安装](https://jellyfin.org/docs/general/installation/container/) | 官方镜像、UID/GID、端口和只读媒体 |

## 第三方软件专题

- Plex、Emby 与媒体客户端：https://github.com/plexinc/pms-docker https://emby.media/support/articles/Quick-Start.html
- Immich 照片管理：https://docs.immich.app/install/docker-compose/
- Syncthing 文件同步：https://docs.syncthing.net/
- qBittorrent 下载任务：https://github.com/qbittorrent/docker-qbittorrent-nox https://www.debian.org/CD/torrent-cd/
- restic 备份与恢复：https://restic.readthedocs.io/en/stable/040_backup.html
- Uptime Kuma 服务监控：https://github.com/louislam/uptime-kuma
- Home Assistant 部署方式：https://www.home-assistant.io/installation/
- Paperless-ngx 与 Nextcloud：https://github.com/paperless-ngx/paperless-ngx https://docs.nextcloud.com/server/latest/admin_manual/installation/
