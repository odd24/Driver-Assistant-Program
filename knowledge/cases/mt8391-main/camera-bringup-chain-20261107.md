# 案例：MT8391 P2 Camera 模组 bring-up 全链路梳理（只读）

- project_id: `mt8391-main`
- 记录日期：2026-11-07
- 案例类型：源码/提交历史取证 + 方法整理（非实机验证）
- 交付物：[mt8391-camera-bringup-guide.md](../../mt8391-camera-bringup-guide.md)

## 1. 基线

| 项 | 值 |
|---|---|
| SDK | `Y:\mt8391`（Windows 映射盘，仅只读检索） |
| 产品 | `aiot8391p2_64_bsp`（P2），platform 名 `mt8189` |
| system | Android 16 / API 36（`b/`） |
| vendor | Android 14 / API 34（`u-V7/`） |
| kernel | ACK/GKI 6.1（6.1.145），imgsensor `common/v1_1` + `isp6s`/`seninf_gem` |
| 设备 | 本轮未连接设备；项目档案中 2026-11-02 的历史观察不作为本次设备身份 |

## 2. 触发与范围

用户要求"参考这份 SDK 添加 camera 模组的记录整理 bring-up 指南"，并明确 **禁止修改、移动、新增、删除 SDK 中任何文件**。本轮仅执行只读 Git 检索与源码阅读，指南与案例均写在 SDK 之外的公共知识目录。

## 3. 新证据（本轮首次形成的结构化链路映射）

camera 模组添加在本 SDK 中横跨 **三个独立 Git project**：`u-V7/device`、`u-V7/kernel`、`u-V7/vendor`。以 ov13b10（2026-09-28 添加）为主线、ov16880/hi846/lt6911 为辅，确认完整链路：

1. **kernel**：`common/v1_1/<sensor>/` 驱动三件套 → `kd_imgsensor.h` ID/drvname → `imgsensor_sensor_list.c/.h` 注册（顺序敏感）→ `imgsensor_pwr_seq.c` 上电时序 → `camera_hw/imgsensor_cfg_table.c` + `gpio.c` pin 映射 → `cam_cal_list.c` 校准 → `cust_mt8189_p2_camera.dtsi` / product DTS → `mgk_64_k61_defconfig` → `mgk_64_k61.bzl`（仅独立 ko）。
2. **关键编译机制**：`isp6s/Makefile` 的 `FILTER_DRV` 按 `CONFIG_CUSTOM_KERNEL_IMGSENSOR` 把各 sensor `.o` 汇入 **单个 `imgsensor_isp6s.ko`**；因此新增 sensor 通常不改 `ko_order_table.csv`，只有新增独立 ko（如 `mt8391-camera-switch.ko`）才需 Kleaf 清单 + ko 表 + 加载顺序。构建日志中的 `unknown_drv` 是第一排查点。
3. **vendor HAL**：`sensorlist.cpp` → `cfg_setting_imgsensor.cpp`（sensorIdx/port/orientation/FOV）→ common + mt8189 两层 static metadata → `hal/imgsensor/ver1/<sensor>/` tuning 参数包 → `scripts/soong/mtkcam/mtkcamvars.go` 模块登记 → lens/cam_cal/request metadata。
4. **device**：`ProjectConfig.mk`、`CameraConfig.mk`、`device-camera.mk`、`mgk_64_k61_defconfig` 四处 sensor 名单必须一致；`MTK_CAM_MAX_NUMBER_OF_CAMERA`、MAIN/MAIN2/SUB 角色、feature XML、横屏 property 单独核对。
5. **典型故障链**（均有提交证据）：新增 sensor 挤掉 HDMI-in（sensor_list 注释 lt6911 + MAIN2 未归类 + CSI port 冲突）→ 10-07 三侧同时修复；方向/色彩由 kernel `RAW_R/mirror` 与 HAL `orientation` 两层共同决定 → 10-27 两层同改；CTS/ITS 问题集中在 metadata 与 AE PLineTable，而非驱动。

## 4. 证据位置

- 提交索引（可用 `git -c safe.directory=<exact path> log/show` 只读复现）：
  - device：`8eb14883`、`d594c69e`、`5dc13815`、`b66a42d6`、`7181cacc`、`d96e2c76`
  - kernel：`89fb02dd`、`e369ed65`、`dc9c412f`、`94092343`、`ee65e9e8`、`ed432b91`、`fef58e17`、`672a1af0`
  - vendor：`a209b5bde`、`191f6552d`、`b715fdde6`、`a26355ff5`、`bff3c2559`、`39a1dd59f`、`5c99968c7`、`e97853bd9`
- 源码：`imgsensor/src/isp6s/Makefile`、`imgsensor_sensor_list.c`、`imgsensor_pwr_seq.c`、`cust_mt8189_p2_camera.dtsi`、`CameraConfig.mk`、`device-camera.mk`、`cfg_setting_imgsensor.cpp`、`mtkcamvars.go`、`ko_order_table.csv`、`android.hardware.camera.xml`。
- 板级文档：`u-V7/device/mediateksample/aiot8391p2_64_bsp/docs/CAMERA_SWITCH.md` 等（仅引用）。

## 5. 实际验证结果

- **未执行**：编译、打包、split 合并、刷机、ADB 实机验证、CTS/ITS。
- **已执行**：三个 project 的 Git 历史与 diff 只读检索；当前源码关键文件值核对。
- 因此本案例只能证明"源码与提交历史中存在该链路"，**不能证明按指南操作可在设备上点亮**。

## 6. 未验证项 / 待核对

1. `sensorlist.cpp` 中 `LT6911_MIPI_YUV` 的 `YUV_INFO_M` 当前仍为注释，而 kernel/device 侧已启用 lt6911；是否影响 HDMI-in 需镜像与实机核对。
2. `mgvi_aiot_64_wifi_armv82/android.hardware.camera.xml` 仍声明 `capability.raw` 等，与 2026-03 的 CTS 修复提交是否一致需核对。
3. 最终 DTBO 内 `camN_enable_sensor` / pinctrl / i2c 节点、`imgsensor_isp6s.ko` 内符号、镜像内 tuning 库均未核对。
4. 2026-10-27 方向/色彩修复的实际画质、横屏 property 的实际效果未经实机确认。

## 7. 方法沉淀状态

- 案例：本文件（已写入 `cases/mt8391-main/`）。
- 候选 Skill / 正式 Skill：**未新建、未更新**。理由：本轮为单平台只读整理，流程未经实机验证，不具备晋级条件；按 `android-engineering-learning` 的三级状态保持为"案例"。
- evals：**未登记**（无实际执行的验证结果）。
- 下一条最小验证动作（需用户授权后在 Linux 构建环境执行）：`make vnd_images krn_images`，检查构建日志无 `unknown_drv`，反编译本次 DTBO 并核对 `imgsensor_isp6s.ko` 符号表。

## 2026-11-26 P2 sentest 枚举补证

用户在 aiot8391p2_64_bsp shell 无参数执行 sentest，本次聊天提供原始终端输出。设备侧 fingerprint、system/vendor 版本及内核版本未随日志提供，无法确认与本案例源码基线的精确对应。

枚举共两项，OV13B10 RAW 为 index 0、SensorDevIdx 2（Sub），LT6911 MIPI YUV 为 index 1、SensorDevIdx 4（Main2）。帮助文本把 4 定义为 sentest 的 sensorDev 参数。Android CameraService/Camera2 ID 应通过框架枚举和实际打开的 sensor 对照确认；历史 LT6911 案例记录过框架 camera ID 1，但本次输出未验证框架映射。此次只观察到枚举，无出图验证。方法保留在案例级。
