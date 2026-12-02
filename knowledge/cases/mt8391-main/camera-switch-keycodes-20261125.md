# P2 摄像头遮挡开关的 301 / 302 按键方案

- project_id: `mt8391-main`
- 日期：2026-11-25
- 源码基线：`u-V7/kernel` HEAD `81cf9322`，`b/frameworks/base` HEAD `d67b7df65`。结论来自当前工作树。板型为 MT8391 P2，SoC 平台名 MT8189，system 为 Android 16/API 36，vendor 基线为 Android 14/API 34，ACK/GKI 源码版本 6.1.145。本次设备身份和运行版本未知。

用户要求先看怎么改，让遮挡上报十进制 301，未遮挡上报 302。当前 `drivers/input/keyboard/mt8391-camera-switch.c` 在去抖后上报 `EV_MSC/MSC_RAW`，GPIO128 接地为 0、断开上拉为 1。按原板级状态约定，拟将 1 映射到遮挡，0 映射到未遮挡，实际机构方向仍需设备确认。

Android system 的 `frameworks/base/data/keyboards/Generic.kl` 把 Linux 扫描码 301/302 映射成 `BUTTON_14`/`BUTTON_15`，`KeyEvent.java` 对应键码 201/202。Java 键码 301/302 已分配给 `KEYCODE_DEMO_APP_1/2`，`PhoneWindowManager.java` 对未由专用键逻辑拦截的这两类事件清除 `ACTION_PASS_TO_USER`。因此应用要识别 Linux 301/302 时，应区分 `getScanCode()` 与 `getKeyCode()`，并按实际输入设备匹配。

建议在驱动 probe 声明两个 `EV_KEY` 能力，稳定变化后按目标码依次发送按下、`SYN_REPORT`、松开、`SYN_REPORT`。初始状态仍由 sysfs 提供。未修改驱动或键布局，未构建、未操作设备。待用 `getevent` 验证两种方向各一对按下/松开，并由实际消费端确认收到的键码和扫描码。

## 实施

初版提交 `82291f4d` 改用 `EV_KEY`，但将 `BTN_BASE6` 和 `BTN_DEAD` 误当作 301 和 302。

2026-11-30 用户提供的 `getevent` 日志显示 `/dev/input/event5` 上报 `0001 012b` 与 `0001 012f`，两种码均有按下、松开及同步帧。实机身份、运行镜像和实际拨动方向未由日志独立确认。当前 kernel HEAD `45447d6f` 的头文件确认这两个宏为十六进制 0x012b/0x012f，即十进制 299/303。问题为扫描码值错误，旧版实机验证未通过目标编号要求。

修正工作树用显式的板级扫描码 301/302 同时注册能力并上报，更新板级文档。驱动通过 `checkpatch.pl`（0 errors、0 warnings）和 `git diff --check`。修正版未编译、未上机，待确认 `state=1` 上报 `012d`、`state=0` 上报 `012e`。后续按十进制要求定义事件时，应对照目标内核头文件核算宏值，再用 `getevent` 原始十六进制输出逐项验收。Skill 无更新。
