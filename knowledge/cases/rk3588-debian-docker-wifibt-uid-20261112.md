# RK3588 Debian Docker 后处理 sudo 无法解析 SDK 属主

## 复现条件

- 2026-11-12 复核 2026-11-11 的 build.log。构建配置为 RK3588 EVB10 V1.0、Linux 6.12 SDK、Debian Trixie arm64、RK_WIFIBT_MODULES=ALL_AP。实物板型、源码提交和运行版本未知。
- 项目构建机当前运行 rk3588-builder:jammy 容器，SDK 按原路径绑定挂载。宿主 SDK 根目录 UID/GID 为 1008:1008，宿主可解析账号和组，容器 stat 显示 UNKNOWN:UNKNOWN，getent passwd 1008 返回 2，getent group 1008 无记录。

## 证据与判断

build.log 第 585 行显示 kernel 构建成功，第 10962 行附近显示 chroot 步骤完成。第 10984–10988 行：

```text
building bcmdhd sdio
sudo: unknown user #1008
ERROR: Running /raid0/<用户>/rk-linux-6.2/device/rockchip/common/post-hooks/00-wifibt.sh - build_wifibt failed!
ERROR: exit code 1 from line 58:
    $KMAKE M=$RKWIFIBT_DIR/drivers/bcmdhd CONFIG_BCMDHD=m CONFIG_BCMDHD_SDIO=y CONFIG_BCMDHD_PCIE=
```

- build.sh 从 SDK 根目录 stat 取得 RK_OWNER_UID。Debian rootfs 后处理以 root 运行时，kernel-helper 给 KMAKE 加上 sudo -u #<SDK UID>。容器内以 root 执行 sudo -n -u '#1008' true，复现相同报错并返回 1。失败发生在 make 启动前。
- mk-image.sh 先执行 post-build，后运行 mkfs.ext4。本轮在前者退出。现场已保留 Debian 基础 tarball 及预期名称的链接。标准 debian 目标可复用基础 tarball，并重新执行定制及后处理。

## 处理及验证状态

拟在构建容器内为挂载 SDK 的 UID/GID 建立同号账号和组，验证 sudo -n -u '#1008' id 后通过 SDK debian 目标重试。容器账号、SDK 均未修改。修复后仍待验证模块编译及安装、rootfs.ext4 和完整固件交付。以同一容器内的 getent 与实际 sudo 切换结果区分宿主身份、容器身份与编译器错误。暂不新增通用 Skill。

## 2026-11-12 重试复核

- 容器 getent passwd 1008 已能解析 xiejihua，UID/GID 为 1008:1008。
- 最新 build.log 对应会话 2026-11-12_09-57-26。模块编译已越过原失败点，bcmdhd.ko 和 bcmdhd_pcie.ko 均列入 rootfs（21401–21402 行）。21859–21861 行确认 Debian rootfs 成功。
- 构建机上 output/debian/images/rootfs.ext4 与 output/firmware/rootfs.img 指向同一产物，字节数 5148508160，时间为 2026-11-12 10:45:42 +0800。boot.img 与 uboot.img 仍为 2026-11-11 产物。本轮日志只覆盖 rootfs 构建，output/firmware 下未见 update.img，完整固件和实机仍待验证。

## 2026-11-16 Z99 V1.0 构建复现

- 会话 output/sessions/2026-11-16_19-40-01 的 final.env 记录 rockchip_rk3588_z99_v10_defconfig、rk3588-z99-v10-linux、Debian Trixie arm64、ALL_AP、RK_OWNER_UID=1008。实物及运行版本未知。
- 30-rootfs-build.log 显示 All chroot steps completed，随后 mk-image.sh 进入 post-build。20:29:14 的 post-rootfs.log 记录首个失败：

```text
building bcmdhd sdio
sudo: unknown user #1008
[...]
ERROR: exit code 1 from line 58:
    $KMAKE M=$RKWIFIBT_DIR/drivers/bcmdhd CONFIG_BCMDHD=m CONFIG_BCMDHD_SDIO=y CONFIG_BCMDHD_PCIE=
```

- 日志 HOSTNAME 与运行中的 reverent_vaughan 容器一致（9517da695127，rk3588-builder:jammy）。SDK 按原路径绑定挂载，容器内 stat 得到 1008:1008。宿主可解析 UID 1008，容器内 getent passwd/group 1008 无记录，root 执行 sudo -n -u '#1008' id 复现同一报错。
- 该会话在 make 启动前失败，mk-image.sh 尚未执行后续 mkfs.ext4。现场未见 debian/rockchip-rootfs.img 和 output/debian/images/rootfs.ext4。本次只读诊断，未修改容器或 SDK，当前会话的重跑结果待验证。历史容器内补齐映射后的成功仅覆盖 2026-11-12 的构建。

