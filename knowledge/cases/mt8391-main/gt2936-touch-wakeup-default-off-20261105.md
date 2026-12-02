# MT8391 P2 GT2936 单击触摸唤醒默认关闭

- project_id：mt8391-main；日期：2026-11-05。
- 请求：单击 TP 唤醒默认关闭，需要时通过节点开启。
- 源码：Y:/mt8391；服务器 /raid0/xiejihua/mt8391/u-V7。kernel Git HEAD：a663b8619a50e0ddef85fac8a51578a2c63706ae。
- 基线：P2/MT8189，Android 16/API 36 system（b）+ Android 14/API 34 vendor（u-V7），ACK/GKI 6.1.145。构建 lunch：vnd_aiot8391p2_64_bsp-userdebug。
- 设备：adb devices -l 为空；本次未确认运行设备、fingerprint、实机版本或源码/镜像对应关系。

## 事实与证据

- P2 overlay aiot8391p2_64_bsp.dts 包含 cust_mt8189_touch_gt2936_3840x2160_i2c.dtsi；I2C6/0x5d，compatible 为 goodix,brl-b，声明 wakeup-source，未声明 goodix,sleep-enable。
- CONFIG_TOUCHSCREEN_GT2936=m；touchscreen Makefile/Kconfig 引入 gt2936；mgk_64_k61.bzl 声明 gt2936.ko；P2 ko_order_table.csv 将模块放入 vendor 并加载，init.insmod.mt8189.cfg 通过 modprobe 集合加载。
- goodix_ts_core.c 原始全局初值 touch_wakeup_flag=true；touch_wakeup_store 原已支持写 0/1；节点权限 0664；show 返回 state:enabled/disabled。
- suspend 在 board wakeup_enable、touch_wakeup_flag、device_may_wakeup 同时满足时 enable_irq_wake；否则根据 sleep_enable 选择 IC suspend 或 power_off。threaded IRQ 的唤醒分支也检查 touch_wakeup_flag，在 I2C 访问前报告 KEY_WAKEUP。
- 本次在 P2 与 MT8189 的 rc/cfg/ueventd 文件中未检索到 touch_wakeup 自动写入项。

## 修改与回退

1. u-V7/kernel/kernel_device_modules-6.1/drivers/input/touchscreen/gt2936/goodix_ts_core.c：初始值改为 false，保留 GOODIX_TOUCH_WAKEUP_ENABLE=1 和原节点功能。
2. u-V7/device/mediateksample/aiot8391p2_64_bsp/docs/GT2936_TP_MAINTENANCE.md：说明默认关闭、亮屏时写 1、下次休眠生效、重启或重载模块后恢复关闭。

回退仅将该初始值恢复为 true 并同步文档，不覆盖其他项目改动。

## 验证与未验证项

- 服务器所属 kernel project 的 git diff --check 通过；驱动 diff 仅初始值与注释变化。device/docs 原为未跟踪目录，已保留其他文档内容。
- 实际执行 make krn_images -j16 成功，耗时 12:39。日志：Y:/mt8391/u-V7/build_tp_wakeup_default_off_20261105.log（对应服务器同名路径）。未执行 vnd_images、完整 split build 或 out_load 合并。
- 产物：u-V7/out/target/product/aiot8391p2_64_bsp/obj/KLEAF_OBJ/dist/kernel_device_modules-6.1/mgk_64_k61_customer_modules_install.userdebug/gt2936.ko；SHA256 ceca6cbb38bd03a94d6938e5fe5404858573650c0a8be29005a777ff8ced5345。
- vendor_dlkm/lib/modules/gt2936.ko 与 images/krn.target_files.zip 的 VENDOR_DLKM/lib/modules/gt2936.ko SHA256 均为 50ec5502ac463d958390e6bc9e5a627d147464d8a393837da69a099cc9439f10。两者经过 strip 后与 dist 模块哈希不同；已直接核对打包使用的模块符号：touch_wakeup_flag 位于 section 30 .bss/NOBITS，符合零初始化 false。
- 未刷写、未操作设备节点、未做实际唤醒/触摸回归。不能将静态路径核对或构建通过视为实机验证。

关键原始输出：

```text
[100% 1080/1080] krn_images: out/target/product/aiot8391p2_64_bsp/images/krn.target_files.zip out/target/product/aiot8391p2_64_bsp/images/krn.dist_files.zip out/target/product/aiot8391p2_64_bsp/images/krn.rsc.xml check-kernel-config check-kernel-dotconfig check-fbe-kernel-config _dist_krn_images
#### build completed successfully (12:39 (mm:ss)) ####
    74: 0000000000000004     1 OBJECT  LOCAL  DEFAULT   30 touch_wakeup_flag
  [30] .bss              NOBITS          0000000000000000 01d610 003819 00  WA  0   0  8
```

## 最小实机复验（尚未执行）

记录 system/vendor release、SDK、fingerprint、uname 后，在 root shell 定位 /sys/bus/platform/devices/goodix_ts.*/touch_wakeup（单 TP 场景）。

1. 冷启动读取应为 state:disabled；灭屏后单击不唤醒，使用电源键唤醒，检查正常触摸与供电恢复。
2. 保持亮屏写入 1 并读回 state:enabled，再次休眠后单击应唤醒，核对 touch wakeup armed / reported touch wakeup event / Resume end 日志。
3. 亮屏写入 0 后再次休眠，单击应不唤醒；电源键恢复后触摸正常；重启再次读回 state:disabled。

## 可复用方法与 Skill 状态

先区分功能编译开关、DTS 唤醒能力、PM power/wakeup 资格和驱动运行时策略。默认关闭应修改运行时初值，保留启用能力；核对 suspend、IRQ、resume 及自动写节点者，并说明设置是否跨重启保留。本例为现有接口默认策略调整，记录案例，不新增/晋级 Skill；尚无跨平台或实机通过证据。
