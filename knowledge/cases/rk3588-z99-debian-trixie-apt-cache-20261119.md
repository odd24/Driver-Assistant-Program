# RK3588 Z99 V1.0 Debian Trixie APT 下载缓存

## 现场与原因

- 2026-11-19，项目服务器 192.168.10.250，SDK 工作树配置为 rockchip_rk3588_z99_v10_defconfig、Debian Trixie arm64。实物版本和运行版本未知。当前 APT 镜像为 TUNA。
- 用户截图显示 apt-get update 下载 44.6 MB（24 秒），随后升级 libopenexr-3-1-30 和 linux-libc-dev，下载 3999 kB（7 秒）。
- SDK 已有有效的 rockchip-trixie-arm64-desktop.tar.gz 链接，标准 debian 目标会复用基础包。重复下载发生在定制阶段。脚本每次重建 binary，末尾又清空索引和软件包缓存。
- 定制阶段挂载 output/.debian-apt-cache/trixie-<arch> 下的 lists 与 archives，复用索引及 .deb，每次照常 update 和 upgrade。构建时跳过翻译索引。成功后卸载两个目录再清理待打包树，失败路径通过 EXIT 清理挂载。

## 验证

- 容器镜像 rk3588-builder:jammy，ID sha256:0da2b00f092807d965cbe490926f78b4e1d5acee900725278f89aa8be8ab5a18。基础包 rockchip-debian-trixie-20261111-1.tar.gz，SHA-256 75ac2fdd14286cfcf4f71ae411c7fab455e575be69adf9ec36c7f868327c047b。
- 测试使用两个独立容器和两份 fresh rootfs，针对标准 APT 更新、系统包升级与解挂清理。测试使用独立目录以避开已在同一 SDK 上运行的用户构建。第二轮仅为验证下载缓存，在测试副本里跳过 AppStream refresh 钩子，不能用两轮总耗时比较完整构建速度。
- bash -n 和 git diff --check 通过。人为退出 42 的隔离测试确认两处 APT 目录及 proc/sys/dev 挂载均释放，两个缓存标记文件留存。
- 冷缓存索引 37.7 MB（24 秒），升级包 3999 kB（2 秒）。第二次四个 InRelease 均为 Hit，无索引下载，升级显示 Need to get 0 B/3999 kB，两包安装版本一致，缓存文件大小及时间戳一致。两轮完成后检查待打包树的 APT 索引和软件包缓存均无文件。
- 已用验证后的索引和两份 .deb 初始化项目的 arm64 缓存，并逐文件比较副本。缓存约 149 MiB。保留测试日志 /raid0/xiejihua/.trixie-apt-test.wh96O79r/{run1,run2,failure}.log。完整镜像构建耗时、armhf 和实机待验证。此案例未新增正式 Skill。

