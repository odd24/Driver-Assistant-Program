# P2 机身与底座 DC 插拔 input 事件方案

- project_id: mt8391-main
- 日期：2026-11-27
- 平台：MT8391 P2 / MT8189。源码为 Android 16/API 36 system、Android 14/API 34 vendor、ACK/GKI 6.1.145。未查询实机，运行版本和设备身份未核对。
- 源码基线：kernel `d1ce4f57`、device `b66a42d6`、vendor `2043d4428`、system frameworks/base `d67b7df65`。本次核对的驱动、P2 dtsi 与 Generic.kl 路径 Git status 无改动。

## 源码证据

- `u-V7/kernel/kernel_device_modules-6.1/arch/arm64/boot/dts/mediatek/aiot8391p2_64_bsp_board_io.dtsi`：机身 GPIO126、底座 GPIO121，均为低有效。`drivers/misc/mediatek/board_power/aiot8391-board-power.c` 已独占 GPIO，并提供状态 sysfs；底座为可选。
- device kernel 的 `drivers/pinctrl/mediatek/pinctrl-mtk-mt8189.h` 将 GPIO126/121 映射到对应 EINT；`mtk-eint.c` 有双沿处理。仅核对实现，未验证设备 IRQ。
- `u-V7/kernel-6.1/include/uapi/linux/input-event-codes.h` 将 313/314/315/316 定义为 BTN_TR2/BTN_SELECT/BTN_START/BTN_MODE。`b/frameworks/base/data/keyboards/Generic.kl` 默认映射为 BUTTON_R2/BUTTON_SELECT/BUTTON_START/BUTTON_MODE。原始 EV_KEY code、Android scanCode 和 Android keyCode 应分别验证。

## 设计与验证边界

在现有板级驱动增设独立 input device，复用 GPIO descriptor，通过双沿 IRQ 和防抖后采样识别稳定状态。每个稳定变化上报对应的按下/松开脉冲，现有 sysfs 用于读取状态。首次探测建立基线，默认不发插拔脉冲；默认无唤醒，resume 比较最终状态。保持旧设备树兼容。GPIO 和输入 API 的相关符号见 `u-V7/kernel-6.1/android/abi_gki_aarch64_mtk`，最终模块仍须验证 modpost。

本轮仅完成源码核对，未修改 SDK、构建、刷写或执行实机测试。四路事件、Android 消费方式、抖动阈值、休眠语义及原电源接口回归均待验证。后续复用时先确认数字所在接口层，再核对 GPIO 占用和中断能力，最后分层验证 evdev 与 Android 路由。该方法未单独晋级为 Skill。

## 2026-11-27 实施与模块验证

- 按用户要求只修改 SDK 中的 `aiot8391-board-power.c`。在 kernel `d1ce4f57` 工作树加入 `aiot8391-dc-events`，每路由双边沿线程化 IRQ 调度 30 ms 防抖，按下/松开脉冲通过同一互斥锁串行上报。机身接入/拔出 313/314，底座接入/拔出 315/316。休眠后重新采样最终状态。
- `git diff --check` 通过，`checkpatch.pl` 为 0 错误、0 告警。P2 Kleaf 目标 `//kernel_device_modules-6.1:mgk_64_k61_modules.userdebug` 构建成功，在 `kernel/bazel-bin/kernel_device_modules-6.1/mgk_64_k61_modules.userdebug/drivers/misc/mediatek/board_power/` 生成 `aiot8391-board-power.ko`。构建日志在 Linux 服务器 `/tmp/mt8391-dc-input-20261127.log`。
- 产物 vermagic 为 `6.1.145-android14-11-gde1f86d44945 SMP preempt mod_unload modversions aarch64`，SHA-256 为 `1a377eb3bbda324438145d1467b7de2cdd29ac7d614bb64a46d4ffd81f3f6f14`。确认模块包含 input 设备名称及 input/IRQ 符号引用。
- 本轮未重新打包镜像，未确定实机身份或加载模块。真实 GPIO 插拔的 EV_KEY 事件和休眠行为仍待上板验证。无新增或晋级 Skill。

## 2026-11-27 内核侧镜像验证

- 用户要求驱动进入镜像。P2 userdebug 依次执行 `make krn_images -j16` 与 `make vendorbootimage -j16`，分别成功耗时 17:17、01:06。远程日志 `/tmp/mt8391-dc-krn-images.WddOrr.log` 和 `/tmp/mt8391-dc-vendorboot.blCJ5Q.log`。
- `krn_images` 生成 `u-V7/out/target/product/aiot8391p2_64_bsp/images/krn.target_files.zip`。`vendorbootimage` 生成同一产品目录下的 `vendor_boot.img`。解包镜像确认普通启动片段 `vendor_ramdisk00` 中的模块与 ZIP 内 `VENDOR_BOOT/RAMDISK/lib/modules/aiot8391-board-power.ko` 逐字节一致，含 `aiot8391-dc-events`。两者的 `modules.load` 都把模块放在 `pinctrl-mt8189.ko` 后。
- 镜像 SHA-256 `b61e72b1cfba392a7352c965b771040d2e03e2cc8c68753418d33264de8390de`，包内模块 SHA-256 `b45c5582e894ebfb710b106f4f2bae1317c550bfdd5b4781741df9c8f366f4ef`。模块构建、split 内核 ZIP 和独立 vendor_boot 是不同产物。验收驱动是否进镜像，应以解包普通启动片段的内容为证。
- 未运行最终 split 合包、刷写或实机插拔。未新增或晋级 Skill。
