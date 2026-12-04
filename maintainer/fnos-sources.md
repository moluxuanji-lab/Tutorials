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
