# Z99 Wi-Fi 无接口而蓝牙可用

2026-11-19，ADB 实机为 Z99 RK3588 V1.0，Debian 13.7，Linux 6.12.81 #19。用户本轮报告 AP6389S，实装料号待核对。SDK 产品 rockchip_rk3588_z99_v10_defconfig、DTS rk3588-z99-v10-linux、ALL_AP。SDIO 02D0:4359 在 SDK wifibt-util.sh 中映射为 AP6398S，运行 DT 也写 ap6398s。

- mmc2/fe2d0000.mmc 已枚举 SDR104 SDIO，三个 function 无 driver，机器无 wlan0 或 phy。wifibt-init 返回 0，但 journal 记录 bcmdhd.ko Invalid module format。
- dmesg：bcmdhd: version magic '6.12.81-g8c3a58d34477-dirty SMP mod_unload aarch64' should be '6.12.81 SMP mod_unload aarch64'。
- UART9 的 hci0 已加载 BCM4359C0 补丁 build 1022，Powered: yes。hci_uart.ko vermagic 匹配。
- 192.168.10.250 的 output/sessions/2026-11-19_07-12-14/build.log 记录 Debian 后处理编译 bcmdhd SDIO/PCIe。15:59 CST 生成的 rootfs.img 内 /usr/lib/modules/bcmdhd.ko 与实机 SHA-256 相同，均为 3d9f07c81a3d7b330d1f8cb305112d15e01becc37a05af16d5f3e96f282d4d41。
- 后续 16:36 和 17:05 的内核构建日志出现 Git dubious ownership。CONFIG_LOCALVERSION_AUTO=y，scripts/setlocalversion 读取 Git HEAD 失败时无 Git 后缀。推断构建身份差异造成 release 后缀丢失。运行内核与服务器 vmlinux Build ID 同为 b1bc5680c98036ec1fbd18530018f584dd32e9a1，服务器当前 kernel.release 为 6.12.81，外置 bcmdhd.ko 仍有旧 Git 后缀。
- 相关案例 2026-11-18-z99-rk182x-m2-install.md 曾记录相同 vermagic 差异阻断 PCIe 外置模块。

用目标内核对应的源码、配置、生成头和 Module.symvers 重编 SDIO 版 bcmdhd，核对 vermagic 后随匹配 rootfs 交付。待验证模块加载、SDIO 绑定、Wi-Fi 固件和 NVRAM、实际扫描和连接。本轮只读诊断，未改 SDK 或设备，未验证修复，无 Skill 晋级。

## 同日临时加载验证

用户通过 ADB 将重编的 SDIO bcmdhd.ko 放到 /tmp 并执行 insmod，接口 wlan0 和 wlan1 随即出现，用户确认 Wi-Fi 可正常使用。复核 /proc/modules 确认 bcmdhd 已加载，/tmp/bcmdhd.ko 的 vermagic 为 6.12.81 SMP mod_unload aarch64，SHA-256 为 9919d17250b300d272f0651dbdb3eb53f949fd983169bdaaf968d9b30945082c。复核时 wlan0 尚未关联，实际功能由用户确认。/lib/modules/bcmdhd.ko 仍保留原不匹配版本，启动持久修复以及新镜像交付未验证。此次复核未修改板上文件。

## 19:50 持久修复开机验证

设备在 19:50:42 CST 启动。journalctl -b -u wifibt-init.service 记录 Installing bcmdhd.ko、Enabling wlan0、Enabling wlan1、Successfully init Wi-Fi for AP6398S。/lib/modules/bcmdhd.ko 的 vermagic 及 SHA-256 均与临时验证通过的模块一致。旧模块备份为 /lib/modules/bcmdhd.ko.bak-20261119-195027。蓝牙 Powered: yes。复核时 wlan0 未关联，本次重启后的 Wi-Fi 连接和联网未验证。此变更在当前板子的 rootfs 上，服务器固件是否更新未核对。

用户随后确认重启后已连上 Wi-Fi。ADB 复核 wlan0 为 Connected，且已分配 IPv4 地址。当前板子的开机自动加载和 Wi-Fi 连接验证通过。本次未额外测试外网访问或重新刷机。

## 2026-11-30 客户 NAS 反馈与 SDK 复核

客户报告启动 Oops、手动启动时 probe 忙等及管理连接异常，已停用 wifibt-init。故障板完整日志及构建身份未知。SDK 当前选择 Z99 V10、ALL_AP。kernel.release 与 utsrelease.h 为 6.12.81-gc719d73e5748，驱动目录 bcmdhd.ko 的 vermagic 为 6.12.81 SMP mod_unload aarch64，SHA-256 为 10b360848db57c8ef5e12876af7a8754c50bb1574d6bc4ae674095d8f59c10a8。该文件不能作为当前内核的配套模块。bcmsdh_sdmmc.c 的 sdioh_set_sdio_params 无直接 linux_pktfree 调用。脚本在 insmod 和 wait_wifi 后并行发起 ifup 和 ifconfig up。原厂 unit 位于 network.target 之前，客户另加 network-online.target 后置约束可形成排序环。以上为静态证据；竞态、忙等位置及 Oops 根因待匹配符号和启动日志验证。本轮未构建、未操作设备，未晋级 Skill。
