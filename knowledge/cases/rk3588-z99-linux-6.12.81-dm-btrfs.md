# RK3588 Z99 固件的 Device Mapper、Btrfs、md 与 loop

2026-11-19 在构建服务器 192.168.10.250 上只读核对 SDK。有效 output/.config 选择 rockchip_rk3588_z99_v10_defconfig、rk3588-z99-v10-linux、Debian arm64。客户板型和刷入镜像未确认。

- kernel-6.12/.config 与 scripts/extract-ikconfig 从 arm64 Image 提取的 Linux 6.12.81 配置一致。CONFIG_BLK_DEV_DM、CONFIG_BTRFS_FS、CONFIG_BLK_DEV_MD 均关闭，CONFIG_MD=y，CONFIG_BLK_DEV_LOOP=y。
- drivers/md/Kconfig 定义 CONFIG_MD 为父菜单开关，CONFIG_BLK_DEV_MD 决定 md RAID 驱动。判断 md RAID 可用性时核对后者。
- output/firmware/boot.img 为 FIT。用 fdtget 读取 /images/kernel 的 data-position 和 data-size，对该数据范围计算 SHA-256，结果与 Image 一致，均为 e672180e0ff339d36f12b5ebd5f75b6d9d26ef87b67488171080dc5ad88f257a。
- 对当前 output/firmware/rootfs.img 以 debugfs 只读查看 /var/lib/dpkg/status，未找到 lvm2、btrfs-progs；常见路径 /usr/sbin/lvm、/usr/bin/btrfs、/usr/sbin/btrfs 均未找到。客户板上的后装情况待确认。
- 实机使用 uname -r、/proc/config.gz、/proc/filesystems、/proc/devices 和包数据库核对。/proc/filesystems 只列当前注册的文件系统，单独缺少条目不足以判定内核配置关闭。
- 本次没有修改 SDK、重编译或操作实机。未新建或更新 Skill。

## NAS 配置选型补充

- 2026-11-19 从当前 Image 提取配置，EXT4_FS、XFS_FS、BLK_DEV_NVME、USB_STORAGE、USB_UAS、SATA_AHCI、AHCI_DWC、DWMAC_ROCKCHIP 内置，NFSD、SMB_SERVER、CIFS 关闭，NFS_FS 已内置。RK3588 SoC SATA 节点带 snps,dwc-ahci 回退 compatible，源码匹配 ahci_dwc。客户盘位接法、运行 DTB 及枚举待验证。
- 当前 Debian rootfs 包数据库有 e2fsprogs，未见 samba、nfs-kernel-server、mdadm、lvm2、btrfs-progs、xfsprogs。Samba 用户态 SMB 服务可使用现有 ext4；内核 NFS 服务需按协议启用 NFSD 和相应版本。mdadm RAID1 需 BLK_DEV_MD 和 MD_RAID1；LVM 和 Btrfs 按存储方案启用。配置选定后写入 Z99 专用 kernel fragment。

## NAS 固件源配置落实

- 2026-11-19 用户确认采用 mdadm RAID1、ext4 和 Samba。在构建服务器 192.168.10.250 的 Z99 专用内核片段加入 CONFIG_BLK_DEV_MD=y、CONFIG_MD_RAID1=y。Debian Trixie 构建脚本仅针对 arm64 Z99 产品加入 mdadm 和 samba，保留原有 RKNN 定制。
- 用 SDK aarch64 GNU 14.3 交叉工具链，在独立临时目录合并基础 defconfig、RK3588 fragment 与 Z99 fragment，Kconfig olddefconfig 后确认两个新增项及 ext4 均为内置。Debian 外层及 chroot 脚本语法检查通过，模拟包安装调用验证了产品标志开关。未重建镜像，未操作实机，阵列、挂载、权限和共享需按实机信息配置。
