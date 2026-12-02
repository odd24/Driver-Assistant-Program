# MT8391 / MT8189 P2 Camera 模组 Bring-up 指南

> 文档性质：基于 `Y:\mt8391` SDK 内 **只读检索** 到的 Git 提交历史与当前源码，整理出的可复用 bring-up 流程。
> 本轮 **没有修改、移动、新增或删除 SDK 内任何文件**，也没有执行编译、打包、刷机或实机验证。
> 文档本身存放在 SDK 之外：`E:/Users/Administrator/Documents/ChatGPT/驱动助理计划/mt8391-camera-bringup-guide.md`。
> 整理日期：2026-11-07。所有"当前值"均为 2026-11-07 的源码快照，使用前请重新核对。

---

## 0. 适用范围与基线

| 项目 | 值 | 说明 |
|---|---|---|
| 项目 / 产品 | `mt8391-main` / `aiot8391p2_64_bsp`（P2 默认目标） | 底层 platform 名为 `mt8189`，搜索代码两个名字都要查 |
| 目标 lunch | `vnd_aiot8391p2_64_bsp-userdebug` | vendor/kernel 侧 |
| 工程结构 | split build | `b/` = Android 16 system（API 36）；`u-V7/` = Android 14 vendor（API 34）+ ACK/GKI 6.1 kernel（6.1.145） |
| camera 驱动版本 | imgsensor `common/v1_1`，平台 `isp6s` / `seninf_gem` | `COMMON_VERSION := v1_1` |
| HAL 版本 | `MTK_CAM_HAL_VERSION = 3` | Cam3 / HIDL-AIDL 混合，metadata 走 static metadata |
| 涉及 Git project | `u-V7/device`、`u-V7/kernel`、`u-V7/vendor` | **三个独立 Git 仓库**，一次模组添加必须三侧同时落地 |
| 交叉版本注意 | system API 36 / vendor API 34 | camera feature XML、VINTF、sepolicy、权限改动要分别在 split 两侧验证 |

### 0.1 证据来源

- 三个 Git project 的 camera 相关提交（`git log --grep`、`git show --stat`、`git show -- <path>`），全部为只读操作。
- 当前源码文件：`ProjectConfig.mk`、`CameraConfig.mk`、`device-camera.mk`、`cust_mt8189_p2_camera.dtsi`、`imgsensor_sensor_list.c/.h`、`imgsensor_pwr_seq.c`、`imgsensor_cfg_table.c`、`isp6s/Makefile`、`kd_imgsensor.h`、`ko_order_table.csv`、`cfg_setting_imgsensor.cpp`、`sensorlist.cpp`、`mtkcamvars.go`、`android.hardware.camera.xml` 等。
- 板级既有文档：`u-V7/device/mediateksample/aiot8391p2_64_bsp/docs/CAMERA_SWITCH.md`、`EDP_BRINGUP.md`、`TYPEC_HUSB311_BRINGUP.md`、`TP_DRIVER_INTEGRATION_GUIDE.md`（仅作格式与验证强度参考，未修改）。
- 项目规则：`Y:\mt8391\AGENTS.md`、`u-V7/vendor/AGENTS.md`（该文件中的 "camera/audio/display bring-up 要同时追踪 DTS、kernel module、firmware/parameter、HAL 配置和 device 安装规则" 即本指南的核心依据）。

只读复现方式（Windows 网络盘需一次性 `safe.directory`，不要写全局 Git 配置）：

```bash
S='//192.168.10.250/xiejihua/mt8391/u-V7/device'
git -C "Y:/mt8391/u-V7/device" -c safe.directory="$S" log --oneline --all --grep="camera\|ov13b10\|ov16880" -i
git -C "Y:/mt8391/u-V7/device" -c safe.directory="$S" show --stat <commit>
# kernel / vendor 两个 project 把路径与 safe.directory 换成对应的 u-V7/kernel、u-V7/vendor
```

### 0.2 P2 当前 camera 配置快照（源码，2026-11-07）

| sensor 名 | 类型 | 角色 | 主要落位 |
|---|---|---|---|
| `ov16880_mipi_raw` | RAW | MAIN 主摄 | cam0，i2c8 相关节点，带 EEPROM/AF 校准 |
| `hi846_mipi_raw` | RAW | SUB 前摄 | cam1 |
| `ov13b10_mipi_raw` | RAW | SUB 同路第二颗（2026-09-28 新增） | cam1，i2c7 @ 0x36 |
| `lt6911_mipi_yuv` | YUV | MAIN2，HDMI-in 转 MIPI | cam2，i2c8 @ 0x3a |

- `ProjectConfig.mk` / `CameraConfig.mk` / `device-camera.mk` / `mgk_64_k61_defconfig` 四处均声明这 4 个 sensor。
- `MTK_CAM_MAX_NUMBER_OF_CAMERA = 3`。
- `kd_camera_hw1`：`cam0_enable_sensor = "ov16880_mipi_raw"`、`cam1_enable_sensor = "hi846_mipi_raw ov13b10_mipi_raw"`、`cam2_enable_sensor = "lt6911_mipi_yuv"`。

---

## 1. 本 SDK 的 camera 模组添加时间线（真实提交）

这张表是本指南最核心的依据：**一次"能点亮"的 bring-up 从来不是一次提交完成的**，而是「新增 → 冲突修复 → 方向/色彩 → CTS/ITS → 上层适配」的连续过程。

| 日期 | project | commit | 主题 | 关键内容 |
|---|---|---|---|---|
| 2026-01-31 | kernel / vendor | `672a1af0` / `e97853bd9` | ov16880、ov8856 首版 | sensor 驱动、DTS P1 基线、上电时序、tuning/metadata 全量导入 |
| 2026-02-27 | kernel | `fef58e17` | P1 → P2 DTS 切换 + flash | `cust_mt8189_p2_camera.dtsi`、aw36515 flash 驱动、Kleaf 登记 |
| 2026-03-13 | vendor | `5c99968c7` | camera 上下电顺序 | `mtkcam3/.../device/3.x/device/Android.mk` 链接/初始化顺序 |
| 2026-03-17 | device | `d96e2c76` | CTS remove camera raw | 4 个 `android.hardware.camera.xml` 删除 raw 相关声明 |
| 2026-03-18 | vendor | `39a1dd59f` | CTS 帧率 / RAW | 增加 (15,30) fps、移除 raw capability，改 `config_request_metadata__.h` 等 8 个文件 |
| 2026-08-27 | vendor | `bff3c2559` | add camera ov16880 | tuning 场景库、static metadata、calibration、sensorlist、mtkcamvars |
| 2026-08-29 | device / kernel / vendor | `8eb14883` / `89fb02dd` / `a209b5bde` | camera ov16880 ok（P2 双摄成型） | 三侧同改：产品配置、defconfig、DTS/pwr_seq/cam_cal/gpio、dws、cfg_setting、lenslist |
| 2026-09-28 | device / kernel / vendor | `d594c69e` / `e369ed65` / `191f6552d` | **添加 ov13b10**（方向/色彩待调） | 见第 4~6 节完整清单；同批把 sensor 列表首位移给 ov13b10 |
| 2026-10-07 | device / kernel / vendor | `5dc13815` / `dc9c412f` / `b715fdde6` | 合入 ov13b10 后 **HDMI-in 失效** | 恢复 `lt6911` sensor_list 项、补 `cam2_enable_sensor` 与 i2c8 节点、MAIN2→lt6911、CSI port 与 orientation 重排、MAX_CAMERA 2→3 |
| 2026-10-09 | device / kernel | `7181cacc` / `ee65e9e8` | 摄像头遮挡开关节点 | 新增 `mt8391-camera-switch.ko` + DTS + defconfig + Kleaf + `ko_order_table.csv` |
| 2026-10-27 | device / kernel / vendor | `b66a42d6` / `94092343` / `a26355ff5` | 方向、色彩、横屏 | `RAW_R→RAW_B` / `IMAGE_HV_MIRROR→IMAGE_NORMAL`；HAL `orientation` 改为 0；横屏 property |
| 2026-11-03 | kernel | `ed432b91` | 遮挡开关事件协议调整 | 不再上报 `EV_SW`，改用 `MSC_RAW` 避免触发 Android 摄像头隐私控制 |
| 2026 上半年（日期未逐一核对） | vendor / kernel | `f9ee322e`、`2c63eea6`、`83a0eef6`、`44b8544e6`、`4d710d91c`、`4ed108783`、`6406b0d82`、`13f1fe36e`、`c91790bed`、`4d7f5ba19` | GMS / ITS / CTS 调优 | 方向、上电时序、预览帧率 15/30fps、FOV、AE PLineTable、分辨率、参数合入 |

> **方法性结论**：本 SDK 的每次"新增 sensor"都至少动 3 个 Git project、10~20 个文件；随后的 1~4 周内必然出现方向/色彩、共存、CTS 三类修复。排期与验证必须按这个节奏预留，不能把"驱动编过 + 预览出图"当成完成。

---

## 2. 完整链路总览

```mermaid
flowchart LR
    A[硬件/原理图<br/>I2C · MIPI lane · MCLK<br/>AVDD/DVDD/DOVDD/AFVDD<br/>PDN/RST · EEPROM · AF] --> B[Kernel 侧<br/>u-V7/kernel]
    B --> C[Vendor HAL 侧<br/>u-V7/vendor]
    C --> D[Device 产品侧<br/>u-V7/device]
    B --> E[DTS / DTBO<br/>pinctrl · kd_camera_hw1 · i2c]
    D --> F[构建 vnd_images krn_images<br/>Kleaf dist · DTBO · vendor 镜像]
    C --> F
    E --> F
    F --> G[split 合并 out_load/]
    G --> H[设备验证<br/>枚举 → 出图 → 画质 → 稳定性 → CTS/ITS]
```

**四条硬规则**（来自 `AGENTS.md` 与本 SDK 的实际踩坑）：

1. **同名变量四处一致**：`CUSTOM_HAL_IMGSENSOR` / `CUSTOM_KERNEL_IMGSENSOR` 在 `ProjectConfig.mk`、`CameraConfig.mk`、`device-camera.mk`、`mgk_64_k61_defconfig` 必须同步；任一处漏改，现象是「编过了但枚举不到」或「HAL 找不到 tuning」。
2. **sensor 驱动不是独立 .ko**：本平台 `isp6s/Makefile` 用 `FILTER_DRV` 按 `CONFIG_CUSTOM_KERNEL_IMGSENSOR` 把各 sensor 目录的 `.o` 汇入 **单个 `imgsensor_isp6s.ko`**。新增 sensor 一般**不需要**改 `ko_order_table.csv`；只有新增独立驱动（如遮挡开关 `mt8391-camera-switch.ko`）才要动 Kleaf 清单、ko 表、加载顺序。
3. **DTS 两层 + 生成源**：base `mt8189.dts` 与 P2 product `aiot8391p2_64_bsp.dts` / `cust_mt8189_p2_camera.dtsi`；涉及 pinmux/EINT 时还要核对 DrvGen `codegen.dws` / `aiot8391p2_64_bsp.dws`，并反编译最终 DTBO 验证。
4. **方向/色彩是两层参数**：kernel 侧 Bayer 顺序 + mirror，HAL 侧 `cfg_setting_imgsensor.cpp` 的 `orientation/FOV/dir/port`。只改一层会继续异常（本 SDK 2026-10-27 的修复正是两层同时改）。

---

## 3. Step 0：先锁定硬件参数（以 ov13b10 实际落地值为样本）

在动任何代码前，把下表填满；缺一项就先补原理图/规格书/模组厂资料，**不要靠猜或加延时试**。

| 参数 | ov13b10 在本 SDK 的值 | 落位 |
|---|---|---|
| Sensor ID / drvname | `0x560d42` / `ov13b10_mipi_raw` | `inc/kd_imgsensor.h:396,694` |
| I2C bus / 7-bit addr / 速率 | `i2c7` / `0x36`（驱动表 `0x6c` 为 8-bit 形式）/ 400 kHz | DTS `&i2c7`、`i2c_addr_table`、`i2c_speed` |
| MIPI | 4 lane，`MIPI_OPHY_NCSI2`，settle delay mode 1 | `imgsensor_info` |
| MCLK | 24 MHz | `imgsensor_info.mclk` |
| Bayer / mirror | `SENSOR_OUTPUT_FORMAT_RAW_B` / `IMAGE_NORMAL` | 2026-10-27 由 `RAW_R` / `IMAGE_HV_MIRROR` 修正 |
| 供电 | DOVDD 1.8 V（PMIC regulator）、DVDD 1.2 V（GPIO LDO）、AVDD 2.8 V（GPIO LDO）、AFVDD 2.8 V（`mt6359p_vfe28_reg`） | `imgsensor_cfg_table.c`、`imgsensor_pwr_seq.c`、DTS `cam1-*-supply` |
| PDN / RST / pinctrl | cam1 的 `vcama`/`vcamd` GPIO 由 122/134 改为 **72/73**；i2c7 SDA/SCL = GPIO66/65 | `cust_mt8189_p2_camera.dtsi`、DrvGen DWS |
| EEPROM / AF / flash | `camera-eeprom@50`（i2c7）；主摄 AF `DW9714AF`；flash `aw36515@63` | DTS、`cam_cal_list.c`、`lenslist.cpp` |
| CSI port / 角色 | 与 HAL `IMGSENSOR_SENSOR_IDX_*` 绑定，本例挂 SUB | `cfg_setting_imgsensor.cpp` |

**最小验证动作**：用万用表/示波器确认上电顺序与电压实际到达 sensor 引脚，并在 `i2cdetect`（或 kernel log 的 I2C probe）确认 0x36 有应答；这一步不做，后面所有"枚举失败"都无法收敛。

---

## 4. Step 1：kernel 侧（`u-V7/kernel`）

### 4.1 先理解编译机制

`kernel_device_modules-6.1/drivers/misc/mediatek/imgsensor/src/isp6s/Makefile`：

- `obj-$(CONFIG_MTK_IMGSENSOR) += imgsensor_isp6s.o`，公共对象包含 `imgsensor.o`、`imgsensor_hw.o`、`imgsensor_i2c.o`、`imgsensor_legacy.o`、`imgsensor_proc.o`、`imgsensor_pwr_seq.o`、`imgsensor_sensor_list.o`、`seninf*.o`。
- `FILTER_DRV` 把 `CONFIG_CUSTOM_KERNEL_IMGSENSOR` 里的每个名字解析到 `common/v1_1/<name>/`（或 platform/project 目录），再 `include` 该目录的 `Makefile` 追加 `.o`。
- 找不到目录时打印 `unknown_drv: <name>` —— **构建日志里出现这行 = sensor 名字拼错或目录没放对**，是第一条该查的线索。
- 输出为 `imgsensor_isp6s.ko`，已在 `kernel/kleaf/mgk_64_k61.bzl:207` 登记，并在 `ko_order_table.csv:229` 以 `vendor,Y,N,user/userdebug/eng` 加载。

新 sensor 目录的 `Makefile` 模板（ov13b10 实际内容）：

```makefile
# SPDX-License-Identifier: GPL-2.0

imgsensor_isp6s-objs += \
	$(subdrv-rpath)/ov13b10mipi_Sensor.o
```

### 4.2 kernel 侧文件清单

| # | 路径（相对 `kernel_device_modules-6.1/`） | 必须做的事 | 证据 |
|---|---|---|---|
| 1 | `drivers/misc/mediatek/imgsensor/src/common/v1_1/<sensor>_mipi_raw/` | 放入 `*_Sensor.c`、`*_Sensor.h`、`Makefile`；实现 `open/get_imgsensor_id/...`、`imgsensor_info`、`i2c_addr_table` | `e369ed65` 新增 2641+150 行 |
| 2 | `drivers/misc/mediatek/imgsensor/inc/kd_imgsensor.h` | 定义 `<SENSOR>_SENSOR_ID`、`SENSOR_DRVNAME_<SENSOR>_MIPI_RAW` | 现有 `OV13B10_SENSOR_ID 0x560d42` |
| 3 | `.../common/v1_1/imgsensor_sensor_list.c` + `.h` | 注册 `{ID, DRVNAME, SensorInit}`，声明 init 函数；**顺序敏感**，`MAX_NUM_OF_SUPPORT_SENSOR = 32` | `e369ed65`、`dc9c412f` |
| 4 | `.../common/v1_1/imgsensor_pwr_seq.c` | 按 datasheet 写 `sensor_power_sequence[]`，宏由 defconfig 中的 sensor 名生成 | `e369ed65` 重写 ov13b10 时序 |
| 5 | `.../common/v1_1/camera_hw/imgsensor_cfg_table.c` | 每路 sensor 的 pin → HW ID 映射（GPIO / REGULATOR / MCLK） | `e369ed65` 把 DOVDD 改 regulator、加 AFVDD |
| 6 | `.../common/v1_1/camera_hw/gpio/gpio.c`、`imgsensor_hw.c` | 自定义 GPIO 控制函数、pin 名称表（注意历史把 `pdn` 改为 `pnd`） | `89fb02dd` |
| 7 | `drivers/misc/mediatek/cam_cal/src/custom/cam_cal_list.c` | 有 EEPROM 校准时登记 `{SENSOR_ID, 0xA0, Common_read_region}` | `89fb02dd` |
| 8 | `arch/arm64/boot/dts/mediatek/cust_mt8189_p2_camera.dtsi` | pinctrl、i2c bus、sensor/eeprom 子节点、`kd_camera_hw1` 供电与 `camN_enable_sensor` | `e369ed65`、`dc9c412f` |
| 9 | `arch/arm64/boot/dts/mediatek/aiot8391p2_64_bsp.dts` | include 顺序、base DTB 与 product DTBO 归属 | `89fb02dd`、`ee65e9e8` |
| 10 | `arch/arm64/configs/mgk_64_k61_defconfig` | `CONFIG_CUSTOM_KERNEL_IMGSENSOR="..."`、`CONFIG_MTK_IMGSENSOR=m`（新增独立 ko 时另加 Kconfig 项） | `e369ed65`、`ee65e9e8` |
| 11 | `kernel/kleaf/mgk_64_k61.bzl` | 仅当新增独立 `.ko` 时登记（如 `mt8391-camera-switch.ko`） | `ee65e9e8`、`fef58e17` |
| 12 | DrvGen：`vendor/.../custom/aiot8391p2_64_bsp/dct/dct/codegen.dws`、`.../tools/dct/dws/mt8189/aiot8391p2_64_bsp.dws` | 改 pinmux/EINT 后走生成流程并审查生成差异 | `a209b5bde` |

### 4.3 三个必须抄对的关键片段

**上电时序**（`imgsensor_pwr_seq.c`，ov13b10 最终值）：

```c
#if defined(OV13B10_MIPI_RAW)
	{
		SENSOR_DRVNAME_OV13B10_MIPI_RAW,
		{
			{PDN, Vol_Low, 1},
			{RST, Vol_Low, 2},
			{DOVDD, Vol_1800, 1},
			{DVDD, Vol_1200, 1},
			{AVDD, Vol_2800, 1},
			{AFVDD, Vol_2800, 1},
			{SensorMCLK, Vol_High, 1},
			{PDN, Vol_High, 1},
			{RST, Vol_High, 5},
		},
	},
#endif
```

顺序含义：先拉低 PDN/RST → 依次上 IO/核/模拟/AF 电 → 给 MCLK → 释放 PDN → 最后释放 RST。改这里必须与 `imgsensor_cfg_table.c` 的 GPIO/REGULATOR 映射成组修改，否则电压根本没走到对应 pin。

**sensor 列表顺序**（`imgsensor_sensor_list.c`）：ov13b10 添加时被放到数组最前，同时把 `lt6911` 项注释掉；这一步直接导致 HDMI-in 失效，10-07 又恢复 `lt6911` 并靠 `cam2_enable_sensor` + MAIN2 归类解决。**结论：数组顺序 = 枚举/匹配优先级，新增 sensor 不要靠"注释掉别人"来腾位置。**

**DTS `kd_camera_hw1` 当前值**：

```dts
cam0-vcamio-supply = <&mt6359p_vcamio_reg>;
cam1-vcamio-supply = <&mt6359p_vcamio_reg>;
cam1-vcamaf-supply = <&mt6359p_vfe28_reg>;
cam1-pin-vcamio = "regulator";
cam1-pin-vcamaf = "regulator";
cam0_enable_sensor = "ov16880_mipi_raw";
cam1_enable_sensor = "hi846_mipi_raw ov13b10_mipi_raw";
cam2_enable_sensor = "lt6911_mipi_yuv";
status = "okay";
```

`&i2c7` 另外需要 `status = "okay"`、`pinctrl-0 = <&i2c7_pins>`、`clock-frequency = <400000>`，以及 `camera-sub@36`、`camera-eeprom@50` 子节点。

---

## 5. Step 2：vendor HAL 侧（`u-V7/vendor`）

### 5.1 文件清单

| # | 路径（相对 `u-V7/vendor/`） | 作用 | 证据 |
|---|---|---|---|
| 1 | `mediatek/proprietary/custom/common/hal/imgsensor_src/sensorlist.cpp` | `SensorList[]`：`RAW_INFO_M` / `YUV_INFO_M` 注册，顺序需与 kernel 列表对应；带校准的 sensor 传 `CAM_CALGetCalData` | `191f6552d`、`bff3c2559` |
| 2 | `mediatek/proprietary/custom/mt8189/hal/imgsensor_src/cfg_setting_imgsensor.cpp` | `gCustomCfg[]`：每个 `sensorIdx` 的 mclk / CSI port / dir / bitOrder / **orientation** / FOV / secure；`getCustomConfig()` 的 DTBO 分支 | `191f6552d`、`b715fdde6`、`a26355ff5`、`a209b5bde` |
| 3 | `mediatek/proprietary/custom/common/hal/imgsensor_metadata/sensor/<sensor>/config_static_metadata.sensor.<...>.h` | sensor 级 static metadata（尺寸、帧率、RAW/minDuration 等） | `bff3c2559`、`39a1dd59f` |
| 4 | `mediatek/proprietary/custom/mt8189/hal/imgsensor_metadata/<sensor>/` | 平台级 6~7 个头文件：`project.h`、`vendor.h`、`lens.*.h`、`module.*.h`、`availableKeys.h`、`custom.h`、`request_metadata__.h` | `191f6552d` |
| 5 | `mediatek/proprietary/custom/mt8189/hal/imgsensor/ver1/<sensor>/` | **模组厂 tuning 参数包**：`Android.mk` + 20 余个场景目录（E2EHDR/HDR/N3D/Scene/Video/Flash/Face ...）+ `camera_3A_param_*`、`camera_AE_PLineTable_*`、`camera_AWB_*` 等 | `191f6552d`（ov13b10 新增约 240 个文件） |
| 6 | `mediatek/proprietary/scripts/soong/mtkcam/mtkcamvars.go` | `MtkcamModulelist()` 登记 `<sensor>_tuning`、`<sensor>_IdxMgr`、`libCamera_<sensor>_*`、`ISP_mapping_<sensor>`、`ISP_param_<sensor>`；漏登记则 tuning 库不进镜像 | `191f6552d` |
| 7 | `mediatek/proprietary/custom/mt8189/hal/lens/src/lenslist.cpp` | AF 镜头驱动与 sensor ID 绑定（ov16880 → `DW9714AF`） | `a209b5bde` |
| 8 | `mediatek/proprietary/custom/common/hal/imgsensor_src/camera_calibration_cam_cal.cpp` | EEPROM 校准数据解析 | `bff3c2559` |
| 9 | `mediatek/proprietary/custom/common/hal/imgsensor_metadata/common/config_request_metadata__.h` 等 | request keys / feature / AE / vendor metadata，CTS 帧率与 RAW 能力在这里声明 | `39a1dd59f`、`bff3c2559` |
| 10 | `mediatek/proprietary/hardware/mtkcam3/main/hal/device/3.x/device/Android.mk` | camera device HAL 依赖顺序（历史上修过上下电顺序） | `5c99968c7` |
| 11 | `mediatek/proprietary/custom/aiot8391p2_64_bsp/dct/dct/codegen.dws` | 板级 DrvGen 生成源 | `a209b5bde` |

### 5.2 `cfg_setting_imgsensor.cpp` 的字段含义

| 字段 | 说明 | 本 SDK 的教训 |
|---|---|---|
| `sensorIdx` | `MAIN / SUB / MAIN2 / SUB2 ...`，决定 Android camera ID 与 facing | 合入 ov13b10 后把 lt6911 从 MAIN 挪到 **MAIN2** 才恢复 HDMI-in |
| `mclk` / `port` | MCLK 编号与 CSI 端口 | MAIN2 的 port 由 `CSI_PORT_2` 改为 `CSI_PORT_1` |
| `dir` / `bitOrder` | 前后摄方向、数据位序 | 与 DTS camN 分组保持一致 |
| `orientation` | 送 Android 的旋转角 | 2026-10-27 主摄 0→270、MAIN2 90→0、SUB 90→0，最终 SUB 归 0 |
| `horizontalFov` / `verticalFov` | FOV，CTS/ITS 会校验 | ov13b10 添加时 SUB 由 63/40 改为 82/66；另有 `6406b0d82` 把 FOV 改到 65 的记录 |
| `secure` | 安全通路标记 | SUB 使用 `CUSTOM_CFG_SECURE_M0` |

> 注意：当前 `sensorlist.cpp` 中 `LT6911_MIPI_YUV` 的 `YUV_INFO_M` 行仍是**注释状态**（`110~112` 行），而 kernel 侧与 device 侧都已启用 lt6911。这是源码中可见的不一致，**是否影响 HDMI-in 需要实机/镜像核对**，不能仅凭源码判定；若 HDMI-in 作为 camera 使用异常，这是第一处要查的地方。

### 5.3 metadata 与 CTS/ITS 的耦合

本 SDK 的 CTS/ITS 修复几乎都落在 metadata，不在驱动：

- 增加 `(15, 30)` fps 范围、修正 `min frame duration`、移除 RAW capability → `39a1dd59f`、`d96e2c76`。
- 预览帧率 16.65fps 不满足 15fps 期望 → 改 `camera_AE_PLineTable_ov16880mipiraw.h`（`44b8544e6`、`d6bd404ea`）。
- 最低预览帧率、FOV、`test_flip_mirror` 方向 → `4ed108783`、`13f1fe36e`、`4d710d91c`、`f9ee322e`。
- device 侧 feature XML：`u-V7/device/mediatek/vendor/<HAL_TARGET_PROJECT>/android.hardware.camera.xml`；当前 `mgvi_aiot_64_wifi_armv82` 版本仍声明 `capability.manual_sensor`、`capability.manual_post_processing`、`capability.raw`。**声明必须与实际 HAL 能力一致**，跑 CTS 前先核对，不要照抄别的项目。

---

## 6. Step 3：device 产品侧（`u-V7/device`）

### 6.1 四处同名变量（必须同批修改）

| 文件 | 变量 | 当前值 |
|---|---|---|
| `mediateksample/aiot8391p2_64_bsp/ProjectConfig.mk` | `CUSTOM_HAL_IMGSENSOR`、`CUSTOM_KERNEL_IMGSENSOR` | `ov16880_mipi_raw hi846_mipi_raw lt6911_mipi_yuv ov13b10_mipi_raw` |
| `mediatek/mt8189/CameraConfig.mk` | 上述两组 + `CUSTOM_HAL/KERNEL_MAIN*`、`SUB*` | MAIN=`ov16880_mipi_raw`，MAIN2=`lt6911_mipi_yuv`，SUB=`hi846_mipi_raw ov13b10_mipi_raw` |
| `mediatek/mt8189/device-camera.mk` | `CUSTOM_HAL_IMGSENSOR` | 同上 4 个；它决定 `ALL_SENSOR_LIST` → `<sensor>_tuning` 是否安装进镜像 |
| `kernel_device_modules-6.1/arch/arm64/configs/mgk_64_k61_defconfig` | `CONFIG_CUSTOM_KERNEL_IMGSENSOR` | 同上 4 个（kernel project，但属于同一份"名单"） |

### 6.2 其他 device 侧开关

| 项 | 位置 | 值 / 说明 |
|---|---|---|
| 最大 camera 数 | `CameraConfig.mk` | `MTK_CAM_MAX_NUMBER_OF_CAMERA = 3`（合入 lt6911 作为 MAIN2 时由 2 改 3） |
| 横屏适配 | `mediateksample/aiot8391p2_64_bsp/device-vext.mk` | `PRODUCT_VENDOR_PROPERTIES += vendor.mtk.camera.app.platform.landscape=1` |
| 独立 ko 加载 | `ko_order_table.csv` | `imgsensor_isp6s.ko` 在第 229 行；`mt8391-camera-switch.ko` 在第 276 行；`gki_ko.mk` 自动读表，`init.insmod.mt8189.cfg` 用 `modprobe|*` 加载，**不要手改这两个生成链** |
| feature XML | `mediatek/vendor/<project>/android.hardware.camera.xml` | CTS 相关声明 |
| HAL 集合 | `HAL_TARGET_PROJECT=mgvi_aiot_64_wifi_armv82` | 决定 vendor HAL 与 feature XML 走哪一套 |
| 预览黑屏历史项 | `MTK_MEM_AUTH_POLICY_SUPPORT` 等宏 | 别的板型曾因 svp 宏导致预览黑屏（`b9bd5364`）；本板若出现黑屏，先查这类安全/内存策略宏，不要直接关权限 |

---

## 7. Step 4：构建与产物校验

在大小写敏感、支持 symlink 的 **Linux/bash** 环境（服务器 `/raid0/xiejihua/mt8391/u-V7`）执行；Windows 映射盘只适合检索/编辑。

```bash
cd /raid0/xiejihua/mt8391/u-V7
source build/envsetup.sh
export OUT_DIR=out
lunch vnd_aiot8391p2_64_bsp-userdebug
make vnd_images krn_images -j"$(nproc)" 2>&1 | tee build_camera.log

# 已有 system 镜像时，在 SDK 根目录只做合并（不重编 system）
# ./zbuild_8391.sh -b pac -j 1 -t userdebug
```

产物位置：`u-V7/out/target/product/aiot8391p2_64_bsp/images/`、`.../obj/KLEAF_OBJ/dist/kernel_device_modules-6.1/`，合并发布目录 `out_load/`。

| 校验点 | 做法 | 失败含义 |
|---|---|---|
| sensor 名单生效 | `grep CONFIG_CUSTOM_KERNEL_IMGSENSOR` 实际 `.config`；构建日志搜 `common_drv` / `unknown_drv` | 出现 `unknown_drv` = 目录名与名单不匹配 |
| 驱动确实编入 | `nm/strings` 检查 `imgsensor_isp6s.ko` 是否含新 sensor 的 `*_SensorInit` / ID | 名单改了但源码没编进去 |
| defconfig 一致性 | 对比 `mgk_64_k61_defconfig` 与最终 `.config` | Kleaf 用了另一份 defconfig |
| DTS 两层 | 反编译最终 DTB/DTBO：`dtc -I dtb -O dts`，检查 `kd_camera_hw1`、`camN_enable_sensor`、i2c 节点、pinctrl | 只改了源文件，刷进去的 overlay 没变 |
| ko 与加载顺序 | 检查 `vendor_dlkm` 镜像内模块、`modules.load*`、`modules.dep` | 新增独立 ko 未进镜像或顺序错 |
| HAL 产物 | 镜像内查 `libCamera_<sensor>_*`、`*_tuning`、metadata 库、NVRAM/校准数据 | `ALL_SENSOR_LIST` 或 `mtkcamvars.go` 漏登记 |
| 日志首错 | 定位第一个 `FAILED:` / `error:` 及完整命令 | 不要只看 ninja 汇总 |

**验证强度**：仅改 sensor 驱动 → 至少 `krn_images`；涉及 HAL/metadata/tuning/产品配置 → 必须 `vnd_images krn_images`；涉及 feature XML、VINTF、权限、system/vendor 接口 → 还要在 split 两侧（`b/`）验证，不能只编 `u-V7`。

---

## 8. Step 5：设备验证（分阶段，每阶段有明确通过标准）

### A. 版本与内核枚举

```bash
adb shell getprop ro.build.version.release; adb shell getprop ro.build.version.sdk
adb shell getprop ro.vendor.build.version.release; adb shell getprop ro.vendor.build.version.sdk
adb shell getprop ro.build.fingerprint; adb shell uname -a
adb shell 'dmesg | grep -iE "imgsensor|ov13b10|ov16880|hi846|lt6911|seninf|i2c|camera"'
adb shell 'cat /proc/modules | grep -iE "imgsensor|camera"'
adb shell 'cat /proc/driver/imgsensor_status_info'          # 驱动注册了此节点，权限/可读性需实机确认
adb shell 'cat /sys/kernel/debug/devices_deferred'
```

通过：新 sensor 被 `get_imgsensor_id` 读到正确 ID，无 I2C NAK / probe defer 循环。

### B. DT 与 HAL 枚举

```bash
adb shell 'tr "\000" "\n" < /proc/device-tree/.../kd_camera_hw1/cam1_enable_sensor'   # 按实际节点路径
adb shell dumpsys media.camera | head -120
adb shell 'pm list features | grep -i camera'
adb shell 'getprop vendor.mtk.camera.app.platform.landscape'
adb shell 'cat /sys/class/camera_switch/camera_switch/state'   # 若带遮挡开关
```

通过：camera ID 数量、facing、orientation、FOV 与 `cfg_setting_imgsensor.cpp` 一致；feature 声明与 HAL 能力一致。

### C. 出图与画质

- 预览/拍照/录像、前后摄切换、HDMI-in 切换、闪光灯、AF、EEPROM 校准读取。
- 重点看 **方向、镜像、Bayer 色彩（偏红/偏蓝）、FOV、帧率**（这四项恰好是本 SDK 反复返工的点）。
- 用标准图卡/ITS 交叉验证，不要只靠肉眼看预览。

### D. 稳定性与合规

- 冷启动、反复开关 camera、多摄并发切换、休眠唤醒、HDMI-in 热插拔。
- `run cts -m CtsCameraTestCases`、Camera ITS（`test_flip_mirror`、帧率、FOV、AE）、GMS 相关用例。
- 涉及隐私开关时验证 `dumpsys sensor_privacy` 不被误触发（见 `docs/CAMERA_SWITCH.md`）。

---

## 9. 本 SDK 踩过的坑 → 定位对照表

| # | 现象 | 真实原因 / 修复 | 提交 |
|---|---|---|---|
| 1 | 合入新 sensor 后 HDMI-in 无作用 | 把 `lt6911` 从 sensor_list 注释掉、MAIN2 未归类、CSI port 冲突；恢复列表项 + 补 `cam2_enable_sensor` + `camera-main_two@3a` 节点 + MAIN2/CustomCfg 重排 + MAX_CAMERA 2→3 | `dc9c412f`、`5dc13815`、`b715fdde6` |
| 2 | 画面方向错 / 色彩异常 | 双层问题：kernel `RAW_R→RAW_B`、`IMAGE_HV_MIRROR→IMAGE_NORMAL`；HAL `orientation` 与 `port` 同步调整 | `94092343`、`a26355ff5`、`b715fdde6` |
| 3 | 原生 Camera App 不适配横屏 | `vendor.mtk.camera.app.platform.landscape=1` | `b66a42d6` |
| 4 | 预览黑屏 | 安全/内存策略宏（其他板型为 svp 宏）；先查 `MTK_MEM_AUTH_POLICY_SUPPORT` 类开关，不靠关权限掩盖 | `b9bd5364` |
| 5 | CTS 找不到 (15,30) fps / RAW capability 报错 | request/static metadata、feature XML 声明与实际能力不符；同时改 `config_static_metadata.ae.h`、sensor metadata、feature XML | `39a1dd59f`、`d96e2c76` |
| 6 | ITS 预览帧率 16.65 而非 15 | `camera_AE_PLineTable_*` 曝光表 | `44b8544e6`、`d6bd404ea` |
| 7 | 上电后 ID 读不到 | `imgsensor_pwr_seq.c` 时序 + `imgsensor_cfg_table.c` 的 GPIO/REGULATOR 映射要成组改；历史还修过 PDN 命名与 cam 上下电顺序 | `e369ed65`、`89fb02dd`、`2c63eea6`、`5c99968c7` |
| 8 | GPIO 电源脚没动作 | cam1 的 vcama/vcamd 从 GPIO122/134 改为 GPIO72/73，并补 `cam1-vcamaf-supply`、i2c7 pinctrl；DWS 与 pinctrl 不能只改一处 | `e369ed65`、`a209b5bde` |
| 9 | tuning 库/参数没进镜像 | `mtkcamvars.go` 的 `MtkcamModulelist()` 未登记 `<sensor>_tuning` / `libCamera_*` / `ISP_mapping` | `191f6552d`、`bff3c2559` |
| 10 | 校准 / AF 不生效 | `cam_cal_list.c`、`camera_calibration_cam_cal.cpp`、`lenslist.cpp` 与 DTS eeprom 节点未对应 | `89fb02dd`、`bff3c2559`、`a209b5bde` |
| 11 | 遮挡开关误触发系统摄像头隐私控制 | 从 `EV_SW/SW_CAMERA_LENS_COVER` 改为 `EV_MSC/MSC_RAW`，由上层自行消费 | `ed432b91`、`docs/CAMERA_SWITCH.md` |
| 12 | "编过了但枚举不到" | 四处 `CUSTOM_*_IMGSENSOR` / `CONFIG_CUSTOM_KERNEL_IMGSENSOR` 不一致，或 `unknown_drv` 被忽略 | `8eb14883`、`d594c69e` 均三/四处同改 |

---

## 10. 交付前 Checklist

- [ ] 硬件参数表填满，I2C 应答、各路电压与上电顺序已实测。
- [ ] kernel：驱动目录 + `kd_imgsensor.h` + sensor_list.c/h + pwr_seq + cfg_table + DTS(两层) + defconfig + Kleaf（如新增独立 ko）。
- [ ] kernel 构建日志无 `unknown_drv`；`imgsensor_isp6s.ko` 含新 sensor 符号。
- [ ] vendor：sensorlist、cfg_setting、两层 metadata、tuning 包、`mtkcamvars.go`、lens/cam_cal、request metadata。
- [ ] device：`ProjectConfig.mk`、`CameraConfig.mk`、`device-camera.mk`、defconfig 四处名单一致；`MTK_CAM_MAX_NUMBER_OF_CAMERA` 与角色分组匹配；feature XML 与 HAL 能力一致。
- [ ] DWS/DrvGen 生成物已复核；最终 DTB/DTBO 反编译确认 `camN_enable_sensor`、pinctrl、i2c 节点。
- [ ] `make vnd_images krn_images` 通过；镜像内 ko、tuning 库、metadata、`modules.load*` 顺序核对完成。
- [ ] 涉及 feature/VINTF/权限时在 split 两侧验证；合并后核对 `out_load/` 内每个 image 不是旧组合。
- [ ] 设备 A~D 阶段全部通过；CTS / ITS / GMS 结果留档。
- [ ] 报告写清修改文件、构建目标、产物路径、验证命令、未验证风险；区分事实/推断/待验证。

---

## 11. 事实、推断与待验证

| 类别 | 内容 |
|---|---|
| **事实** | 三个 Git project 的提交清单、diff 内容与日期；当前源码中 4 个 sensor 的配置值；`imgsensor_isp6s.ko` 的编译机制；DTS / metadata / tuning 目录结构；本文列出的所有命令均来自源码或 `AGENTS.md`。 |
| **推断** | "sensor_list 顺序影响枚举优先级""HAL sensorlist 中 lt6911 被注释可能与 HDMI-in 状态相关""当前 feature XML 的 capability.raw 声明可能与 CTS 结果冲突" —— 由提交间因果关系推出，**未经本轮实机验证**。 |
| **待验证** | 新构建镜像是否包含全部 tuning/metadata；DTBO 实际生效内容；`sensorlist.cpp` 中注释的 `LT6911` 是否影响 HDMI-in；`imgsensor_status_info` 等 proc 节点的权限与输出；2026-10-27 方向/色彩修复的实际画质；CTS/ITS 在当前 Android 16 system + API 34 vendor 组合下的结果。 |
| **下一条最小验证动作** | 在 Linux 构建环境执行一次 `make vnd_images krn_images`，从构建日志确认无 `unknown_drv`，并反编译本次产出的 DTBO 与 `imgsensor_isp6s.ko` 符号表；无需刷机即可排除"名单/编译/DTS 未生效"三类问题。 |
| **本轮未做** | 未编译、未打包、未刷机、未连接设备、未修改 SDK 内任何文件。 |

---

## 附录 A：完整文件映射总表

| 层 | 路径（相对 `u-V7/`） | 作用 |
|---|---|---|
| kernel | `kernel_device_modules-6.1/drivers/misc/mediatek/imgsensor/src/common/v1_1/<sensor>/` | sensor 驱动源码 |
| kernel | `.../imgsensor/inc/kd_imgsensor.h` | Sensor ID / drvname |
| kernel | `.../common/v1_1/imgsensor_sensor_list.c/.h` | 内核 sensor 注册表 |
| kernel | `.../common/v1_1/imgsensor_pwr_seq.c` | 上下电时序 |
| kernel | `.../common/v1_1/camera_hw/imgsensor_cfg_table.c`、`gpio/gpio.c`、`imgsensor_hw.c` | pin 映射 / GPIO / pin 名称 |
| kernel | `.../cam_cal/src/custom/cam_cal_list.c` | EEPROM 校准登记 |
| kernel | `.../arch/arm64/boot/dts/mediatek/cust_mt8189_p2_camera.dtsi` | P2 camera pinctrl / i2c / `kd_camera_hw1` |
| kernel | `.../arch/arm64/boot/dts/mediatek/aiot8391p2_64_bsp.dts` | product DTS include |
| kernel | `.../arch/arm64/configs/mgk_64_k61_defconfig` | `CONFIG_CUSTOM_KERNEL_IMGSENSOR` |
| kernel | `.../kernel/kleaf/mgk_64_k61.bzl` | Kleaf 模块清单 |
| vendor | `mediatek/proprietary/custom/common/hal/imgsensor_src/sensorlist.cpp` | HAL sensor 列表 |
| vendor | `.../custom/mt8189/hal/imgsensor_src/cfg_setting_imgsensor.cpp` | sensorIdx / port / orientation / FOV |
| vendor | `.../custom/common/hal/imgsensor_metadata/sensor/<sensor>/`、`.../custom/mt8189/hal/imgsensor_metadata/<sensor>/` | 两层 static metadata |
| vendor | `.../custom/mt8189/hal/imgsensor/ver1/<sensor>/` | tuning 参数包 |
| vendor | `mediatek/proprietary/scripts/soong/mtkcam/mtkcamvars.go` | Soong 模块登记 |
| vendor | `.../custom/mt8189/hal/lens/src/lenslist.cpp`、`.../common/hal/imgsensor_src/camera_calibration_cam_cal.cpp` | AF / 校准 |
| vendor | `.../custom/aiot8391p2_64_bsp/dct/dct/codegen.dws` | DrvGen 生成源 |
| device | `mediateksample/aiot8391p2_64_bsp/ProjectConfig.mk` | 产品 HAL/kernel sensor 名单 |
| device | `mediatek/mt8189/CameraConfig.mk`、`device-camera.mk` | 平台 camera 配置 / tuning 安装 |
| device | `mediateksample/aiot8391p2_64_bsp/device-vext.mk`、`ko_order_table.csv`、`init.insmod.mt8189.cfg`、`gki_ko.mk` | 属性、ko 安装与加载 |
| device | `mediatek/vendor/<project>/android.hardware.camera.xml` | feature / CTS |

## 附录 B：参考文档（只读引用，未修改）

- `u-V7/device/mediateksample/aiot8391p2_64_bsp/docs/CAMERA_SWITCH.md` —— 遮挡开关驱动的 DTS、Kleaf、ko 表、中断与设备验证范例。
- `u-V7/device/mediateksample/aiot8391p2_64_bsp/EDP_BRINGUP.md`、`TYPEC_HUSB311_BRINGUP.md`、`TP_DRIVER_INTEGRATION_GUIDE.md` —— 本 SDK bring-up 文档的标准写法（配置 → 构建 → 设备验证 → 验证记录 → 未验证风险）。
- `Y:\mt8391\AGENTS.md`、`u-V7/vendor/AGENTS.md` —— split build、Kleaf/ko 表、DTS 两层、跨版本接口与知识沉淀规则。
