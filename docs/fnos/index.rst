飞牛 fnOS
=========

.. meta::
   :group: 部署
   :summary: 在 Windows 上用 Hyper-V 安装 fnOS，保留宿主系统和原有磁盘。

在一台 Windows 电脑里先搭一套家用 NAS。Windows 继续正常使用，
fnOS 从自己的虚拟系统盘启动，文件放在另一块虚拟数据盘上。
第一次只从宿主访问，不改路由器，也不共享原有物理盘。

.. toctree::
   :maxdepth: 2

   hyper-v-install
   web-storage
   local-access
   shared-files
   phone-photos
   backup-restore
   fn-connect
   app-center
   jellyfin
   media-servers
   immich
   syncthing
   qbittorrent
   restic
   uptime-kuma
   home-assistant
   documents-cloud
