# G520 P2 MMI 硬件接口静态盘点

- project_id: mt8391-main；日期：2026-11-24；MT8391/MT8189 P2。
- 源码基线：Android 16 / API 36 system，Android 14 / API 34 vendor，kernel 6.1.145；device HEAD b66a42d6b963e67625ce88f7ecbcbdd126fb9f10，kernel HEAD 81cf9322e12f5da272a51ab551b44df913738794；当时 P2 DTS、LT6911、PWM 驱动及产品配置存在本地改动。工作树关键文件摘要在交付文档末尾。
- 事实（源码）：`lt6911.c` 的 `lt6911_ctrl_store()`直接返回 `count`，旧 RW ABI 不能用于控电；sysfs `LT6911_VIDEO` 输出原始类型，通知中同名字段为二值并附 `H_active/V_active`。MMI 把事件作为取快照的触发，Camera2 实际首帧才证明采集成功。既有 `lt6911-hdmi-in-chip-id-20261110.md` 处理的是历史芯片 ID 故障，不由本次静态复核覆盖。
- 事实（源码）：`aiot8391-board-power.c` 休眠中 DC 读和写入返回 `EBUSY`，电源输出读缓存；DC 读数是 GPIO 描述符的逻辑值。`init.project.rc` 中 `chown/chmod` 只证明 DAC 配置，尚未证明目标服务的 SELinux 许可。P2 板级 include 覆盖禁用 `mmc1`，不能从较早段落和相邻板型继承 SD 能力。
- 验证：比对 P2 产品 DTS、模块和 init、驱动回调及参考 UART 实现；检查文档和 HTML 结构、目录跳转与 UART 查询示例校验和。无设备连接、构建、刷机或当前镜像验证；设备身份、最终 DTBO、权限、物理功能仍待目标镜像验收。
- 交付：`E:/Users/Administrator/Documents/ChatGPT/G520外设操作节点/20261124/G520外设操作节点与MMI接入规范.md`，同目录有 HTML。沿用现有工程技能，不新增或晋级通用 Skill。

## 2026-11-26 HDMI IN 通知链路复核

- 基线为当前 Y:/mt8391 P2 工作树，Android 16/API 36 system、Android 14/API 34 vendor、6.1.145 kernel。P2 DTBO 源 `aiot8391p2_64_bsp.dts:966` 的 `lt,lt6911` 节点用低有效 GPIO6；`lt6911.c:294` 的检测工作只调度上下电。`lt6911.c:85-135` 的视频采样成功且类型或尺寸变化后才发 `KOBJ_CHANGE`，单纯插线无有效视频可无事件。拔线、失去信号或休眠断电都可让此前有效状态变为零；零值不能用于判定物理插拔。
- 已确认的使用者包括内核 `mt8189-mt6359p.c:343` 注册的音频 keepalive notifier，以及 `lt6911mipiyuv_Sensor.c:363` 的 imgsensor 缓存读取。Android framework `HdmiCecController.java:1652` 的标准 HDMI hotplug 入口来自 HDMI HAL 回调。P2 配置及检查的 Android HDMI/TV 服务源码未发现 LT6911 uevent 转接。核查时应分别验证 GPIO 检测、视频 uevent 和目标进程是否订阅该事件。
- 静态源码复核通过。`adb devices -l` 无连接设备，未经目标镜像插拔、uevent 收包、系统广播或 Camera2 回调实测。沿用现有 Skill。

### ADB 抓包验证补记

- 当次 ADB 在线设备报告 `aiot8391p2_64_bsp`、Android 16 system / Android 14 vendor、kernel `6.1.145-android14-11-gde1f86d44945`、fingerprint `alps/vnd_aiot8391p2_64_bsp/aiot8391p2_64_bsp:16/BP2A.250605.031.A3/202611252116:userdebug/test-keys`，SELinux Enforcing，物理板身份未单独核验。shell 直读 sysfs 返回 Permission denied，`su 0 cat /sys/class/lt6911_ctrl/lt6911_ctrl` 得到 `LT6911_VIDEO=0x03, LT6911_SIZE=3840x2160, LT6911_MUSIC=0x01`。
- 实测 `su 0 timeout 2 strace -f -s 4096 -e trace=recvmsg,recvfrom -p $(pidof ueventd)` 能附加并在超时后脱离。system 源码 `system/core/init/uevent_listener.cpp:107` 与 `system/core/libcutils/uevent.cpp:63` 证实接收路径使用 `recvmsg`。未操作物理插拔，窗口内未收到 `lt6911_info`，未验证 MMI 收包。沿用现有 Skill。

### Android arm64 独立监听工具

- 交付 `Y:/mt8391/outputs/lt6911_uevent_monitor/lt6911_uevent_monitor` 及同目录 C 源码。Android NDK 26.1.10909125、`aarch64-linux-android21` 编译通过（`-Wall -Wextra -Werror`），产物 SHA256 为 `71dbc2376922485c7a8afea3afeebceb6a0a8365ee3402a38be9b21fe738610b`。工具订阅 `NETLINK_KOBJECT_UEVENT` 组 1，仅处理内核来源，默认匹配 `ACTION=change` 与 `NAME=lt6911_info`，`--all` 打印全部内核消息。
- 已推到同一 fingerprint 的 ADB 测试设备 `/data/local/tmp/lt6911_uevent_monitor`。SELinux Enforcing 下，普通 shell 创建 socket 返回 Permission denied；`su 0` 下两种模式均绑定并进入监听，4 秒超时正常退出。未做物理插拔，未验证实际 LT6911 报文到达。沿用现有 Skill。

### 2026-11-27 Android system 接入复核

- 当前 P2 的 Android 16 system / Android 14 vendor / kernel 6.1.145 工作树中，`b/frameworks/base/core/java/android/os/UEventObserver.java:40` 是隐藏的平台 API。`android_os_UEventObserver.cpp:65` 通过 native 事件接收接口直接读取内核消息，并按字段子串过滤；`WiredAccessoryManager.java:390` 提供 system_server 的现有用例。
- `b/system/sepolicy/private/system_server.te:161` 允许 system_server 创建接收 socket，`app_neverallows.te:20` 禁止 untrusted app 域访问该 socket。`b/system/core/init/uevent_listener.cpp:97` 显示 ueventd 独立订阅。LT6911 可在平台服务注册 `NAME=lt6911_info`，回调精确核对 `NAME`/`ACTION` 后读取状态，并通过受权限保护的 Binder 或显式广播交付 MMI；sysfs 读取权限单独核对。静态核对，未新增服务或实机验证 framework 回调。沿用现有 Skill。
