# RK3588 Z99 Jammy 构建容器缺少内核工具和头文件

## 环境和原始证据

- 2026-11-19，构建机 192.168.10.250，SDK 路径 /raid0/xiejihua/rk-linux-6.2，容器 fd967c87b4fc，Ubuntu 22.04.5 amd64。工作树选中 rockchip_rk3588_z99_v10_defconfig，DTS 为 rk3588-z99-v10-linux，rootfs 配置为 Debian arm64。本次未采集设备证据。
- Kernel HEAD 8c3a58d34477，device/rockchip HEAD 02abe346。实际编译器来自 SDK Arm GNU 14.3.rel1。
- 用户给出的全量构建日志首先报 check-kernel.sh 第 93 行 lz4: command not found。脚本以 lz4 -h 的 favor-decSpeed 为门槛，缺命令也会进入版本过旧提示。

## 处理和验证

- 在原容器安装 Jammy lz4 1.9.3-2build2，确认支持 --favor-decSpeed。随后 SDK 检查到 gmp.h 缺失。包查询也确认 libmpc-dev 缺失，补装 libgmp-dev 和 libmpc-dev。
- 构建镜像追加这三个依赖并更新 rk3588-builder:jammy，镜像 ID sha256:0da2b00f092807d965cbe490926f78b4e1d5acee900725278f89aa8be8ab5a18。旧镜像保存在 jammy-pre-lz4。新容器通过 LZ4 压缩解压及 GCC 头文件预处理。SDK 快速编译指南的 Dockerfile 配方已补齐依赖。
- 第一轮验证日志 output/kernel-lz4-recheck-xWaUc7.log 显示已通过 LZ4 检查，卡在 gmp.h。第二轮日志 output/kernel-lz4-recheck-p7Ltow.log 显示在原容器执行 ./build.sh kernel 返回 0，执行了 LZ4C 并生成 Z99 DTB 和 FIT boot.img。kernel release 6.12.81。
- kernel/boot.img SHA-256 为 93ea8e1c3169d9d95d51dd1cedf5dd2149ab8a8cc6065b2fc74f166dc9a52ab2，DTB SHA-256 为 28be9028f7437baa39c7b81b9964da827fd149f5e9b38e6e6201139f6e2eac9e。output/firmware/boot.img 指向此次内核 FIT。
- 日志另出现 Git dubious ownership 和 io-domains 提示，内核目标仍成功退出。本次验证范围为内核目标和镜像依赖，Debian rootfs、整包和设备运行未验证。

下次遇到厂商脚本的版本告警，先在实际构建容器中确认命令是否可执行，再用脚本要求的选项检验发行版软件包。确认后同时更新运行容器和镜像配方。
