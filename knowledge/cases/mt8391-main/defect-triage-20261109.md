# MT8391 P2 整机测试问题清单：驱动 / 系统应用分层（只读分类）

- project_id: `mt8391-main`
- 日期：2026-11-09（Asia/Shanghai）
- 任务：用户提交 19 条实机测试反馈，要求区分驱动问题与系统/应用问题。
- 基线（沿用工作区规则与历史实机观察，本次未重新绑定设备）：`Y:/mt8391`；system `b/` Android 16 / API 36（BP2A.250605.031.A3），vendor `u-V7/` Android 14 / API 34，kernel 6.1.145-android14-11-gde1f86d44945；system 产品 `sys_mssi_aiot_64_cn_armv82_wifi(-next)`，vendor 产品 `vnd_aiot8391p2_64_bsp`，板级 P2 / MT8189。
- 本轮操作：只读源码检索 + 既有案例核对。**未连接设备、未逐项复现、未取新日志、未修改 SDK、未构建、未刷机**。
- 证据级别：用户反馈的现象清单为事实；下列归类是基于源码链路与既有案例的**初步判断**，不是已定位的根因。

## 一、归类定义与结论摘要

| 层 | 定义 | 对应问题 |
|---|---|---|
| 驱动 / BSP | kernel 驱动、DTS/DTBO、preloader/LK、power_supply / input / uevent 事件源、vendor HAL 数据源 | **1、3、4、5**（4 条） |
| 系统 / 产品配置 | framework 服务、feature xml、包裁剪、overlay、资源、Intent 解析、构建配置 | 2、10、11、12、14、15、17、19 |
| 应用 | 具体 APK 的 UI、生命周期、编辑逻辑 | 6、7、8、9、13、16、18 |
| 跨界（需日志定界） | 表层在系统，根因可能在驱动/HAL | 3、4、7、11、13、17 |

统计：**驱动/BSP 4 条，系统/应用 15 条**；其中 6 条需按判别规则进一步定界。重要前提：本机为 Android 16 system + Android 14 vendor 跨版本 split build，所有 HAL↔framework 接口（health / audio / camera / VINTF、VNDK `libtinyalsa.so` 耦合点）都要单独核对，不能按同版本单树处理。

## 二、逐条分层表

| # | 现象 | 归类 | 依据与责任层 | 最小验证动作 |
|---|---|---|---|---|
| 1 | 两台中一台充电指示灯不亮 | 驱动 / 硬件（含单台装配差异） | LED / GPIO / PMIC 与 charger 事件触发链；本机 `&charger` 已 `status="disabled"`、`disable-charger`、`disable-mtkbattery=<1>`，指示灯可能根本没有充电事件源 | 单台差异优先查 LED 物料/焊接/板级 DTS 差异；对比两台 `/sys/class/leds/`、`/sys/class/power_supply/` 与 DTBO |
| 2 | 两台 WiFi 均"已连接，网络受限制" | 系统（framework / 环境） | NetworkMonitor captive portal + 设备时间。既有案例证实：错误日期下 HTTP 204 成功但 HTTPS `Chain validation failed`，`time_detector` 自动校时后两个 HTTPS 探测恢复 204、网络 VALIDATED | `adb shell date`、`dumpsys time_detector`、`dumpsys connectivity \| grep VALIDATED`；冷启动复发时对齐 RTC 与校时时间线；不要用关闭 captive portal 检测掩盖 |
| 3 | 关机插适配器、点按 power 卡在安卓机器人界面，长按才恢复 | 驱动 / 引导（BSP），需 system 侧配合核对 | KPOC / off-mode charge 状态机：`MTK_KERNEL_POWER_OFF_CHARGING=no`、`&charger status="disabled"`，但 `init.mt8189.rc` 仍保留 `on charger`、KPOC 低电压残留分支未清理；既有案例已指出"配置关闭 ≠ 流程代码移除" | 串口观察关机插电启动模式；核对最终 preloader/LK/DTBO；进 Android 后读 `getprop ro.bootmode`；对照 LK `mtk_charger_kpoc_check` 与 init charger 段 |
| 4 | 电池图标问号、开机充电无充电图标 | 驱动 / HAL（数据源缺失），framework 只是显示结果 | BatteryService 依赖 health HAL 与 `/sys/class/power_supply/battery`；本机无充电 IC、外部电源模组未确认接入 Android，既有实机快照为 `mBatteryLevel 0 / mIsPowered true / mPlugType 0`，`fuelgauged` 反复退出 | `dumpsys battery`、`dumpsys health`、`ls /sys/class/power_supply/` 及各节点 `uevent`；核对 health HAL 版本与 A16/A14 兼容性；确认外部模组是否有电量/状态接口需上报 |
| 5 | 手指悬浮在应用上产生报点 | 驱动（input / 触摸固件） | GT2936 驱动存在 `POINT_TYPE_STYLUS_HOVER`、`is_hover`、`BTN_TOUCH` 上报路径（`goodix_brl_hw.c:1261`、`goodix_ts_core.c:1113`）；手指接近被误判为接触属阈值/固件/上报策略 | `getevent -il` 观察悬浮时的 `ABS_MT_TRACKING_ID` / `BTN_TOUCH`；核对固件 cfg bin 的 proximity/阈值；再排除 InputReader hover 策略 |
| 6 | WiFi 输密码时"隐藏眼睛"显示为打开 | 应用 / SystemUI | Settings 密码可见性切换的图标 state 与资源，纯 UI 状态 | 查看 Settings WiFi 密码框的 `showPassword` 状态与图标 selector；`dumpsys activity` 确认页面 |
| 7 | 横竖屏相机界面显示不全 | 应用 / 系统 UI（跨界） | Camera2 布局、旋转、window insets、预览比例；仅相机异常归 App/HAL preview size，若所有应用横屏都异常则下沉到 display framework / `ro.sf.hwrotation` | 对照 Settings 横屏是否也裁切；`dumpsys display`、`dumpsys window`；核对 camera HAL preview size 表与 sensor orientation |
| 8 | 图库选照片点铅笔编辑报错并闪退 | 应用 | Gallery2 `filtershow` 编辑器组件 / `ACTION_EDIT` 解析；A16 与 MediaProvider、native 图形库兼容性 | `logcat` 抓 `FATAL EXCEPTION` / `AndroidRuntime` 栈与 tombstone；`cmd package resolve-activity -a android.intent.action.EDIT -t image/*` |
| 9 | 图片"向左/右旋转"无作用 | 应用 / 系统媒体框架 | 与 #8 同源，旋转依赖 FilterShow 写回 Exif / MediaStore；若写入失败则查 MediaProvider、SELinux 与存储权限 | 查看旋转后文件 Exif `Orientation` 与 MediaStore 行；`logcat` 查 `MediaProvider`、`ExifInterface` 异常 |
| 10 | 去掉通话相关菜单 | 系统 / 产品配置 | 产品 mk 的 telephony 包继承、`PRODUCT_POLICY := android.policy_phone`、feature xml 与 Settings 菜单 gate | `cmd package features`、`pm list package \| grep -i -E "dialer|telephony"`；核对实际 lunch 目标继承链 |
| 11 | 闹钟无声音 | 系统 / 应用（跨界到 audio HAL） | `STREAM_ALARM` 音量、勿扰、默认铃声 URI；与 #12/#13/#17 同簇。若所有 stream 均无声，则下沉 audio HAL / 功放（本机已有 HDMI/功放 keepalive 修改案例） | `dumpsys audio` 看 STREAM_ALARM 音量与静音；`tinyplay` 或本地音频对照 HAL 之下是否通 |
| 12 | 默认闹钟提示音→添加闹钟进入"文档"界面 | 系统 / 应用 | RingtonePicker / `RingtoneManager` 的 Intent 解析落到 DocumentsUI，说明铃声选择器或 MediaProvider 铃声资源/组件缺失 | `settings get system alarm_alert`、`content query --uri content://media/internal/audio/media`；核对 picker 是否在镜像内 |
| 13 | 提示音中滑动音量图标无声音 | 系统 / 应用（跨界到 audio HAL） | 铃声预览播放、`STREAM_RING/NOTIFICATION` 音量、铃声 URI 有效性；与 #11/#12 同因 | `dumpsys audio`、`dumpsys media.audio_flinger`；确认 `/product/media/audio/ui/` 与铃声资源存在 |
| 14 | 不支持 FM，去掉相关菜单 | 系统 / 产品配置 | `SystemConfig.mk:88 MSSI_MTK_FM_SUPPORT = yes` 与硬件不支持 FM 矛盾；vendor `ProjectConfig.mk:142-143` 的 FM 相关项为 no | 关闭 FM feature / 裁剪 FM APK 与 Settings 菜单；用最终镜像包清单核对 |
| 15 | 文件管理播放视频没有"图库"选项 | 系统 / 应用（Intent 解析） | `ResolverActivity` 可选项取决于是否有应用声明 video VIEW intent-filter，Gallery/播放器被裁剪或未声明 | `cmd package query-activities -a android.intent.action.VIEW -d "content://.../video.mp4" -t video/*`；核对 Gallery2 与视频播放器是否在 product 分区 |
| 16 | 分屏报错（日历、DebugLoggerUI） | 应用 / framework 多窗口 | `resizeableActivity`、configChanges、configuration change 生命周期；DebugLoggerUI 为 MTK 应用但仍属应用层 | `logcat -b events` 抓分屏时的 Activity 崩溃/ANR 栈；`dumpsys activity` 查 multi-window 配置 |
| 17 | 均无屏幕锁定音和充电提示音 | 系统资源（跨界到电源事件） | `defaults.xml:78-83` 默认指向 `/product/media/audio/ui/{Lock,Unlock,ChargingStarted}.ogg`，`AllAudio.mk:220-230` 负责打包；`Notifier.java:931-935,1130-1164` 用 `RingtoneManager` 播放充电音。**充电提示音还依赖 #4 的 wired charging 事件** | `ls -l /product/media/audio/ui/`；`settings get system lockscreen_sounds_enabled`、`settings get global charging_started_sound`；`dumpsys battery` 确认插拔事件是否上报 |
| 18 | "纸"无法设置成功（按"壁纸"理解，字面待确认） | 系统 / 应用 | WallpaperPicker2 / WallpaperManager / SystemUI，权限、存储或壁纸服务；`b/packages/apps/WallpaperPicker2` 存在 | 请用户确认字面；`logcat` 抓 `WallpaperManagerService` 异常；检查壁纸 APK 与静态壁纸资源 |
| 19 | 部分菜单显示为"手机" | 系统 / 产品配置 | 设备形态仍按 phone 配置：`PRODUCT_POLICY := android.policy_phone`、`handheld_system.mk`；`sys_...mk:16-20` 有 telephony 继承分支（仅在 `MTK_TB_WIFI_3G_MODE` 未定义时生效，当前 `SystemConfig.mk:89` 为 `WIFI_ONLY` 故应跳过），`b/frameworks/native/data/etc/android.hardware.telephony.*.xml` 存在 | 核对最终镜像 `cmd package features` 与 `/system/etc/permissions/`、`ro.build.characteristics`、Settings overlay 中的设备类型文案 |

## 三、19 条可压缩为 6 个根因簇（按杠杆排序）

1. **电源 / 充电事件链（#4 → #1、#3、#17 充电音）**：无充电 IC + charger 节点禁用 + 外部模组未接入 Android，导致 health 无有效 battery/plug 上报，一串 UI 异常同时出现。这是最高杠杆的一簇，属驱动 / HAL。
2. **音频与铃声资源链（#11、#12、#13、#17 锁屏音）**：RingtonePicker → MediaProvider/DocumentsUI、铃声 URI、`/product/media/audio/ui/` 音效资源、`STREAM_ALARM` 音量。属系统资源/应用；仅当所有音频流都无声时才下沉 audio HAL / 功放驱动。
3. **产品形态裁剪（#10、#14、#19）**：FM 开关、telephony 包、phone policy 一次改完即可，属系统产品配置，与驱动无关。
4. **图库编辑器（#8、#9）**：FilterShow 编辑链与 MediaStore/Exif 写回，属应用/媒体框架。
5. **UI 与适配（#2、#6、#7、#15、#16、#18）**：网络验证/时间、密码图标、相机布局、Intent 解析、多窗口、壁纸，全部在系统与应用层。
6. **触摸与单台硬件（#5、#1）**：GT2936 悬浮阈值属驱动；单台指示灯差异优先查装配/板级差异。

## 四、三条判别规则

1. **同现象跨两台 → 软件/配置；仅单台 → 硬件/装配/板级差异**（#1 与 #2 的对照最能说明）。
2. **是否依赖 kernel 事件源**：依赖 `power_supply` / `input` / uevent / ALSA → 驱动或 HAL；只涉及 UI、Resources、Intent、包清单 → 系统/应用。
3. **跨版本 split build 单独核对接口**：A16 system 与 A14 vendor 之间的 health、audio、camera、VINTF、VNDK 必须逐项确认，不能默认同版本行为；`libtinyalsa.so` 兼容耦合点是已知风险位。

## 五、关键源码 / 证据位置（本轮只读核对）

- `b/device/mediatek/system/mssi_aiot_64_cn_armv82_wifi/SystemConfig.mk:88`（FM=yes）、`:89`（WIFI_ONLY）
- `b/device/mediatek/system/mssi_aiot_64_cn_armv82_wifi/sys_mssi_aiot_64_cn_armv82_wifi.mk:16-20`（telephony 条件继承）、`:28`（android.policy_phone）
- `b/frameworks/base/packages/SettingsProvider/res/values/defaults.xml:78-83`（锁屏音/充电音默认路径）
- `b/frameworks/base/data/sounds/AllAudio.mk:220-230`（Lock/Unlock/ChargingStarted 打包到 product 分区）
- `b/frameworks/base/services/core/java/com/android/server/power/Notifier.java:931-935,1130-1164`（wired/wireless 充电反馈 + RingtoneManager）
- `u-V7/kernel/kernel_device_modules-6.1/drivers/input/touchscreen/gt2936/goodix_brl_hw.c:1261-1262`、`goodix_ts_core.c:1113`（hover / BTN_TOUCH）
- `u-V7/device/mediateksample/aiot8391p2_64_bsp/ProjectConfig.mk:142-143`（FM 相关 no）
- `b/packages/apps/`（Camera2、Gallery2、DeskClock、DocumentsUI、WallpaperPicker2、Settings 均存在）；`b/frameworks/native/data/etc/android.hardware.telephony.*.xml`
- 既有案例：`offmode-charging-audit-20261109.md`、`charger-wakelock-suspend-20261104.md`、`wifi-time-validation-20261109.md`、`gt2936-touch-wakeup-default-off-20261105.md`、`mt8391-p2-hdmi-audio-20261103/case.md`、`camera-bringup-chain-20261107.md`

## 六、只读验证命令清单（未在设备执行）

```text
adb shell getprop ro.build.version.release; getprop ro.vendor.build.version.sdk; getprop ro.bootmode; getprop ro.build.fingerprint
adb shell dumpsys battery; dumpsys health; ls /sys/class/power_supply/
adb shell ls -l /product/media/audio/ui/; dumpsys audio
adb shell settings get system lockscreen_sounds_enabled; settings get global charging_started_sound
adb shell cmd package features; pm list package | grep -i -E "dialer|telephony|fm|gallery|documentsui|deskclock"
adb shell date; dumpsys time_detector; dumpsys connectivity | grep -i VALIDATED
adb logcat | grep -i -E "FATAL|AndroidRuntime|filtershow|Wallpaper|Ringtone|MediaProvider"
```

## 七、待确认与未验证项

1. #18「纸」字面不明，本报告按「壁纸」理解；若指其他功能需重新分层。
2. 用户提到两台机器，#1 需分别记录序列号、fingerprint、DTBO 才能判定是硬件差异还是镜像差异。
3. 工作区规则中的产品名为 `sys_mssi_aiot_64_cn_armv82_wifi-next`，本轮实际检索到 `..._wifi` 目录（无 `-next`）；产品继承链结论需用实际 lunch 目标与最终镜像复核。
4. #3/#4/#7/#11/#13/#17 为跨界项，必须用日志或对照实验定界，本报告不宣称根因已确认。
5. 所有 19 条均未在本轮逐项复现；没有新日志、没有构建/刷机、没有设备配置变更。

## 八、知识沉淀状态

- 案例：本文件（记录用户反馈清单、分层判断、源码证据位置与未验证项）。
- 候选 Skill / 正式 Skill：**未新建、未更新、未晋级**。理由：本轮只有只读分类，没有实机复验结果，不满足晋级条件。
- evals：未登记（无实际执行的验证结果）。
- 下一条最小人工动作：按第六节在故障机上取一份只读快照，优先确认 `/sys/class/power_supply/`、`/product/media/audio/ui/` 与 `cmd package features`，即可把跨界项收敛到具体层。
