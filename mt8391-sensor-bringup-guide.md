# MT8391 / MT8189 P2 Sensor 模组 Bring-up 指南（SCP sensorhub 2.0）

> **文档性质**：基于 `Y:\mt8391` SDK 内**只读检索**到的 Git 提交历史、当前源码、构建日志与镜像清单，整理出的可复用 bring-up 流程。
> **本轮没有修改、移动、新增或删除 SDK 内任何文件**，也没有执行编译、打包、刷机或实机验证。
> 文档本身存放在 SDK 之外：`E:/Users/Administrator/Documents/ChatGPT/驱动助理计划/mt8391-sensor-bringup-guide.md`。
> 整理日期：2026-11-07。所有"当前值"均为该日源码快照，使用前须重新核对。
> **范围**：只覆盖**由 SCP 协处理器采集、经 `sensorhub` / `hf_manager` 上报到 Android Sensors HAL** 的运动/环境传感器（加速度、光感/接近、磁力计、气压计等）。其它采集路径的器件不在本文范围，不作展开。

---

## 0. 适用范围与基线

| 项目 | 值 | 说明 |
|---|---|---|
| 项目 / 产品 | `mt8391-main` / `aiot8391p2_64_bsp`（P2 默认目标） | 底层 platform 名为 `mt8189`，检索时两个名字都要查 |
| 目标 lunch | `vnd_aiot8391p2_64_bsp-userdebug` | vendor/kernel 侧 |
| 工程结构 | split build | `b/` = Android 16 system（API 36）；`u-V7/` = Android 14 vendor（API 34）+ ACK/GKI 6.1（6.1.145） |
| 涉及 Git project | `u-V7/vendor`（主）、`u-V7/device`（产品开关与 ko 表）、`u-V7/kernel`（框架，通常不改） | 三个独立 Git 仓库，提交要在各自 project 内检查 |
| 传感器框架 | SCP（RV55_A）sensorhub 2.0 + AP 侧 `sensorhub.ko` / `hf_manager.ko` | HAL `sensors.mediatek.V2.0.so`，经 `/dev/hf_manager` 与内核交互 |
| SCP 固件 | `tinysys-scp-RV55_A.elf` → `out_load/scp.img` | **独立工具链、独立镜像，不是 `.ko`**，是最容易被增量构建漏掉的一环 |
| 跨版本注意 | system API 36 / vendor API 34 | feature XML、VINTF、sepolicy、权限改动须在 split 两侧分别验证 |

### 0.1 证据来源与只读复现

- 三个 Git project 的提交（`git log --grep`、`git show --stat`、`git show -- <path>`），全部只读。
- 当前源码：`u-V7/vendor/.../tinysys/scp/project/RV55_A/mt8189/aiot8391p2_64_bsp/`（SCP 项目配置）、`.../middleware/sensorhub/drivers/physical/`（SCP 物理驱动）、`.../hardware/sensor/2.0/hal/SensorListV2.cpp`（HAL 静态表）、`.../core/HfManager.cpp`（`/dev/hf_manager`）、`u-V7/device/mediateksample/aiot8391p2_64_bsp/` 的 `ProjectConfig.mk` 与 `ko_order_table.csv`、`mgk_64_k61_defconfig`。
- 构建与产物：`zbuild_8391.sh`、`build.log`、`u-V7/out/.../obj/TINYSYS_OBJ/`、`out_load/scp.img`、`out_load/vendor_dlkm.map`、`out_load/installed-files-vendor.txt`。
- 项目规则：`Y:\mt8391\AGENTS.md`、`u-V7/vendor/AGENTS.md`（"bring-up 要同时追踪 DTS、kernel module、firmware/parameter、HAL 配置和 device 安装规则，保留跨层时间线"）。
- 设备侧旁证（来自其它主题的诊断快照，**不是 sensor 专项验收**）：`outputs/backlight_diag_20261030/device_recheck/display_at_max.txt`、`outputs/backlight_diag_20261030/normal_firmware/baseline.txt`。

```bash
S='//192.168.10.250/xiejihua/mt8391/u-V7/vendor'
git -C "Y:/mt8391/u-V7/vendor" -c safe.directory="$S" log --oneline --all \
    --grep='sc7a20h\|sip1221\|传感器\|光感\|加速度\|sensor' -i
git -C "Y:/mt8391/u-V7/vendor" -c safe.directory="$S" show --stat <commit>
# device / kernel 两个 project 把路径与 safe.directory 换成对应的 u-V7/device、u-V7/kernel
```

> Windows 网络盘直接 `git -C` 会报 dubious ownership；上面是一次性命令行参数，**未写任何全局 Git 配置**。

### 0.2 本 SDK 当前已启用的传感器与可复用模板

P2 当前启用（源码快照）：

| 器件 | 类别 | 类型 | 主要参数 | 启用开关 |
|---|---|---|---|---|
| `sc7a20h` | accgyro | 加速度计 | `bus_id=1`、`slave_addr=0x18`、`direction=6` | `CFG_ACCGYRO_SUPPORT` + `CFG_SC7A20H_SUPPORT` |
| `sip1221LR1S` | alsps | 环境光（+ flicker） | `bus_id=0`、`slave_addr=0x59`、`eint_num=11`、`polling_mode_als=1`、`debounce_time=200` | `CFG_ALSPS_SUPPORT` + `CFG_SIP1221LR1S_SUPPORT` |

`sensor/dts.c` 还保留了多种器件的 `#ifdef` 模板段，新增同类器件时应先找最接近的模板对照，而不是凭空写 `key_pair`：

| 模板段 | 可借鉴的 key | 当前 P2 状态 |
|---|---|---|
| `CFG_LSM6DSO_SUPPORT` | `eint_num`、`i3c_dev_number`、`i3c_dev_name0`、direction | `no` |
| `CFG_AKM09919_SUPPORT` / `CFG_AKM09918_SUPPORT` | 磁力计 direction | `no`（`CFG_MAGNETOMETER_SUPPORT=no`） |
| `CFG_VC36658_SUPPORT` / `CFG_STK37A60_SUPPORT` | `polling_mode_als/ps`、`ps_threshold_high/low`、`als_threshold_high/low`、`eint_num` | `no` |
| `CFG_BMP390_SUPPORT` | 气压计最简段（name/bus_id/slave_addr） | `no`（`CFG_BAROMETER_SUPPORT=no`） |
| `CFG_AK7322C_SUPPORT` / `CFG_LSM6DSOQ_OIS_SUPPORT` | `slave_addr_x/y`、OIS direction | 未定义 |

`inc/overlay_sensor.h` 把器件按类别映射到固定 Overlay 段：`Overlay0 ACCGYRO`、`Overlay1 MAG`、`Overlay2 ALSPS`、`Overlay3 BARO`、`Overlay4 ALSPS_SECONDARY`、`Overlay5 SAR`。当前 ACCGYRO/ALSPS 各只挂一个 `OVERLAY_ONE_OBJECT`。

> **推断（未实机验证）**：同一 Overlay 段内同时启用两个器件时会形成 overlay 冲突，需要确认该段的 `OVERLAY_*_OBJECT` 宏是否支持多对象；本 SDK 没有可核实的双器件同段样例。

### 0.3 判别：这个器件该不该走本指南

| 判断项 | 走本指南 | 不走本指南 |
|---|---|---|
| 采集方 | SCP 协处理器固件（RV55_A） | AP 侧 Linux 驱动 / ISP |
| 驱动注册接口 | `sensor_device_register()` + `OVERLAY_DECLARE/MODULE_DECLARE` | 不以该接口注册（如直接挂在 AP 侧内核驱动框架） |
| 上报通道 | SCP → `sensorhub.ko` → `hf_manager.ko` → `/dev/hf_manager` → `sensors.mediatek.V2.0.so` | 其它 framework 通道 |
| 编译产物 | `out_load/scp.img`（**SCP 固件**） | 独立 `.ko` / tuning 库 |

三项里有一项不符，就不要套用第 3~6 节的六点清单。

---

## 1. 本 SDK 的 sensor 添加时间线（真实提交）

`git show --stat` 核对过的第一手记录。**方法性结论**：一次"能用"的 bring-up 不是一次提交完成的，新增之后普遍还有方向、功能生效性、CTS 三类返工。

| 日期 | project | commit | 主题 | 改动规模 / 关键内容 |
|---|---|---|---|---|
| 2025-10-09 | vendor | `94f50b82` | CTS：compass feature 声明与实际列表不一致 | `mediatek/vendor/mgvi_aiot_64_wifi_armv82/handheld_core_hardware.xml` −1 行 |
| 2026-03-10 | vendor | `397958345` | CTS：采样率 7.15 Hz 恢复至 14.3 Hz | `.../accgyro/qmi8658.c`（**其它板型器件**，仅作同类问题参考） |
| 2026-03-18 | device | `1ea0ecb7` | CTS：关掉距感声明 | 3 个 `ProjectConfig.mk`（含 P2），共 8+/5− |
| 2026-03-27 | vendor | `46609fc39` | 光感无实际功能，无法自适应屏幕亮度 | `FrameworkResOverlayExt/Android.mk` +4 行（**上层自动亮度配置，非驱动**） |
| 2026-09-29 | vendor / device | `237bcfa3c` / `2dd5bb99` | **添加加速度 sc7a20h，方向待调整** | vendor 6 文件 +838 行（驱动 809 行）；device `ProjectConfig.mk` 1 行 + `ko_order_table.csv` 2 行 |
| 2026-10-13 | vendor | `8b55c85ff` | **添加光感 sip1221LR1S** | 7 文件 +1660 行（`.c` 1251 行 + `.h` 375 行），同一套六点配置 |
| 2026-10-27 | vendor | `d5948113f` | 修改加速度方向，以横屏为基准 | 仅 `dts.c` 1 行：`direction 1 → 6` |

另可见同主题的适配链提交：`b860696c8`（sensorhub 重力校准页面升级 SDK 显示异常）、`7611df29`（sensor calibration crash）、`456c0b68`（user 版本 EngineerMode SensorHub apk）、`417bd9cb4`（SensorHub targetSdkVersion=35 / GTS 权限）、`6ec8d177b`、`f7c436014`（其它板型的 als/accgyro 更新）。本轮未逐一展开 diff，仅用于说明上层适配范围。

**三条规律**：

1. **新增 = vendor 侧 6~7 个文件成对落地**，device 侧只开产品开关并登记两个框架 ko；kernel 侧 `hf_manager.c` / `sensorhub.c` 是基线既有，通常不动。
2. **两次新增用的是同一套模板**（驱动、`project.mk`、`sensorhub.mk`、`dts.c`、`overlay_sensor.h`、`SensorListV2.cpp`），可复制性强，但命名必须逐层改。
3. **"驱动编过"远不是完成**：方向（`d5948113f`）、上层生效性（`46609fc39`）、CTS feature 一致性（`94f50b82` / `1ea0ecb7`）、采样率（`397958345`）都发生在后续。

---

## 2. 完整链路总览

```mermaid
flowchart LR
    A[硬件/原理图<br/>I2C bus · 7-bit addr<br/>供电 · EINT · 安装方向] --> B[SCP 物理驱动<br/>drivers/physical/&lt;类别&gt;/]
    B --> C[SCP 项目配置<br/>project.mk · sensorhub.mk<br/>dts.c · overlay_sensor.h]
    C --> D[scp.img 重编<br/>TINYSYS_OBJ / RV55_A]
    B --> E[AP HAL 静态表<br/>SensorListV2.cpp]
    C --> F[device 产品侧<br/>ProjectConfig.mk · ko 表]
    D --> G[make vnd_images krn_images]
    E --> G
    F --> G
    G --> H[split 合并 out_load/]
    H --> I[设备链路<br/>scp.ko → sensorhub.ko → hf_manager.ko<br/>/dev/hf_manager]
    I --> J[验证<br/>枚举 → 数据 → 方向/标定 → 稳定性 → CTS]
```

**四条硬规则**（来自 `AGENTS.md` 与本 SDK 实际踩坑）：

1. **命名一致性贯穿四层**：SCP 内部设备名、SCP 上报 `support_list[].name`、HAL 静态表 `sensor.name`、Android feature 声明，任一环不匹配就会被运行时过滤掉（详见第 4 节）。
2. **改的是 SCP 固件，不是 `.ko`**：只跑 `make krn_images` 或只换 `vendor_dlkm.img` 不会带上新驱动；必须确认 `scp.img` 被重编、被打包、被刷入。
3. **HAL 是"静态表 + 运行时过滤"**：静态表里堆了几十个历史器件，最终 `getSensorList` 只返回 `hf_manager` 实际注册且名字匹配的条目；不能只看 `initSensorList()` 里加了一行就认为成功。
4. **ko 表是唯一加载顺序来源**：`gki_ko.mk` 按 `ko_order_table.csv` 自动追加，`init.insmod.mt8189.cfg` 为通用 `modprobe|*`；新增传感器只需确认 `hf_manager.ko` / `sensorhub.ko` 已在表中，不要手改这两个生成链文件。

---

## 3. Step 0：先锁定硬件参数（动代码之前）

把下表填满；缺项就补原理图 / datasheet / 模组厂资料，**不要靠猜、加延时或反复重试试错**。

| 参数 | `sc7a20h` 落地值 | `sip1221LR1S` 落地值 | 落位 |
|---|---|---|---|
| SCP 设备名 `name` | `"sc7a20h"` | `"sip1221LR1S"` | `sensor/dts.c:53` / `:86` |
| I2C bus `bus_id` | `1` | `0` | `dts.c:54` / `:87` |
| 从机地址 `slave_addr` | `0x18` | `0x59` | `dts.c:56` / `:88` |
| 安装方向 `direction` | `6`（0~7，2026-10-27 由 1 改来） | 无 | `dts.c:55` |
| 中断 / 轮询 | 无 EINT 项 | `eint_num=11`、`polling_mode_als=1`、`debounce_time=200` | `dts.c:89-91` |
| 上报类型 | `SENSOR_TYPE_ACCELEROMETER` | `..._als` + `..._flicker` | 驱动 `support_list[]` |
| 其它可选 key | `eint_num`、`i3c_dev_number/name0`、`slave_addr_x/y` | `polling_mode_ps`、`ps/als_threshold_high/low` | `dts.c` 其它 `#ifdef` 段 |
| 供电 / 复位 | 板级电源树 + SCP 侧 I2C 控制 | 同左 | 需原理图确认，SDK 记录未覆盖 |

**最小验证动作**：万用表/示波器确认供电到达器件引脚；总线扫描或 SCP 日志确认 `bus_id` 上 `slave_addr` 有应答；确认 EINT 号与 DWS / pinctrl 分配一致、无其它驱动占用。这一步缺失时，"枚举不到"无法收敛。

---

## 4. Step 1：SCP 侧 + HAL 侧六个必改点

以 `237bcfa3c`、`8b55c85ff` 的实际 diff 为模板，**六个点必须成对出现**（路径均相对 `u-V7/vendor/mediatek/proprietary/`）：

| # | 文件 | 作用 | 当前实际值 / 行号 |
|---|---|---|---|
| 1 | `tinysys/scp/middleware/sensorhub/drivers/physical/accgyro/sc7a20h.c`<br/>`.../alsps/sip1221LR1S.c` + `.h` | SCP 物理驱动：probe、`support_list[]`、`sensor_device_register(&dev->device, &dev->receiver)`，末尾 `OVERLAY_DECLARE(<name>, OVERLAY_ID_ACCGYRO/ALSPS, principal/deputy, <name>_init)`（无 overlay 时走 `MODULE_DECLARE`） | `sc7a20h.c:203-212`；`sip1221LR1S.c:84,92` |
| 2 | `tinysys/scp/project/RV55_A/mt8189/aiot8391p2_64_bsp/project.mk` | 类别开关 + 器件开关 | `:33 CFG_SENSORHUB_SUPPORT=yes`、`:36 CFG_ACCGYRO_SUPPORT=yes`、`:38 CFG_SC7A20H_SUPPORT=yes`、`:39 CFG_ALSPS_SUPPORT=yes`、`:40 CFG_SIP1221LR1S_SUPPORT=yes`；`:43/50` MAG/BARO = no |
| 3 | `tinysys/scp/project/RV55_A/mt8189/platform/features/sensorhub.mk` | 把驱动源码加入 SCP 编译 | `:75 C_FILES += $(PROJECT_DIR)/sensor/dts.c`；`:87-88` `ifeq CFG_SC7A20H_SUPPORT → C_FILES += .../accgyro/sc7a20h.c`；`:219-220` 光感同理 |
| 4 | `tinysys/scp/project/RV55_A/mt8189/aiot8391p2_64_bsp/sensor/dts.c` | **SCP 侧"设备树"**：`static const struct key_pair dts[]`，按 `#ifdef CFG_<器件>_SUPPORT` 给出 name/bus_id/slave_addr/direction/eint_num 等 | `:52-57`、`:85-92` |
| 5 | `tinysys/scp/project/RV55_A/mt8189/aiot8391p2_64_bsp/inc/overlay_sensor.h` | Overlay 段登记（SCP 内存 overlay 机制） | `:80-85` `OVERLAY_SECTION_ACCGYRO → OVERLAY_ONE_OBJECT(sc7a20h, sc7a20h)`；`:100-105` `OVERLAY_SECTION_ALSPS → OVERLAY_ONE_OBJECT(sip1221LR1S, sip1221LR1S)`；MAG/BARO 段当前被注释 |
| 6 | `hardware/sensor/2.0/hal/SensorListV2.cpp` | Android HAL 静态 `sensor_t` 条目 | `:80-95` `"sc7a20h_acc"` / `silan` / `SENSOR_TYPE_ACCELEROMETER`；`:386-401` `"sip1221LR1S_als"` / `si` / `SENSOR_TYPE_LIGHT` |

### 4.1 两个结构体的必填字段（照抄模板时逐项核对）

驱动侧 `support_list[]`（`sc7a20h.c:203-212`）：

| 字段 | 示例值 | 说明 |
|---|---|---|
| `sensor_type` | `SENSOR_TYPE_ACCELEROMETER` | 决定 `hf_manager` 按哪个 handle 注册 |
| `wakeup_mode` | `NON_WAKEUP_MODE` | 对应 HAL 侧 `_wakeup` 变体 |
| `report_mode` | `CONTINUES_REPORT_MODE` | 光感类为 `ON_CHANGE_MODE` |
| `down_sample` | `DOWN_SAMPLE_MODE` | 与采样率/CTS 相关 |
| `name` | `"sc7a20h_acc"` | **必须与 HAL `sensor.name` 完全一致** |
| `vendor` | `"silan"` | 与 HAL `sensor.vendor` 一致 |

HAL 侧 `sensor_t`（`SensorListV2.cpp:80-95`）：`name`、`vendor`、`version`、`handle = <SENSOR_TYPE_*>`、`type`、`maxRange`、`resolution`、`power`、`minDelay`、`fifoReservedEventCount`、`fifoMaxEventCount`、`stringType`、`maxDelay`、`flags`（`SENSOR_FLAG_CONTINUOUS_MODE` / `SENSOR_FLAG_ON_CHANGE_MODE`），最后 `mSensorList.push_back(sensor)`。

> 复合器件注意：`sip1221LR1S.c:84,92` 同时上报 `sip1221LR1S_als` 与 `sip1221LR1S_flicker` 两个类型；每上报一个类型，都要确认 HAL 静态表有对应可匹配条目。

### 4.2 命名一致性四层矩阵（最容易踩的坑）

`SensorListV2.cpp:965-1002` 的构造函数揭示了运行时过滤机制，`HfManager.cpp:56` 定义节点 `/dev/hf_manager`：

1. `initSensorList()` 先把所有历史 sensor 塞进静态 `mSensorList`；
2. 遍历 `SENSOR_TYPE_ACCELEROMETER .. SENSOR_TYPE_SENSOR_MAX`，用 `HfManager::findSensor()` / `getSensorInfo()`（`HfManager.cpp:95` 起）向内核查询**实际注册**的传感器及 `info.name`；
3. 查不到 → `removeSensor(sensor)`；查到 → 用 `info.name` 在静态表里 `findSensor(match, str1)` 匹配（另有 `str2 = "_wakeup"` 变体），**只保留匹配上的条目**；
4. 按 `handle` 排序，`getSensorList()`（`:1007-1010`）直接返回过滤后的数组。

| 层 | 含义 | `sc7a20h` | `sip1221LR1S` | 证据 |
|---|---|---|---|---|
| **L1** SCP 内部设备名 | `dts.c .string` ↔ 驱动 `dev->device.name` ↔ overlay tag/文件名 | `sc7a20h` | `sip1221LR1S` | `dts.c:53,86`；两驱动尾部 `dev->device.name = ...`；`overlay_sensor.h:81,101` |
| **L2** SCP → AP 上报名 | 驱动 `support_list[].name`（= `hf_manager` 的 `sensor_info.name`） | `sc7a20h_acc` | `sip1221LR1S_als`、`sip1221LR1S_flicker` | `sc7a20h.c:65,209`；`sip1221LR1S.c:84,92` |
| **L3** HAL 静态表 | `sensor.name` 必须与 L2 完全一致 | `sc7a20h_acc` | `sip1221LR1S_als` | `SensorListV2.cpp:81,387` |
| **L4** Android 能力声明 | `pm list features` / feature XML 与实际 `getSensorList` 一致 | ACCELEROMETER | LIGHT | `1ea0ecb7`、`94f50b82` 的 CTS 修复 |

> **事实**：L1 与 L2 是两个不同的字符串（内部设备名 vs 上报名），两个样本均如此；`sip1221LR1S` 含大写字母，大小写敏感行为需在设备上确认。
> **推断（未实机验证）**：`sip1221LR1S_flicker` 若在 HAL 静态表中没有匹配条目，会被 `removeSensor()` 丢弃；新增多类型复合器件时应逐类型检查 L2/L3 是否成对。
> **典型症状**：源码、编译、驱动 probe 都正常，但 `getSensorList` 里没有该 sensor —— 优先查 L2/L3 的 name 拼写，而不是先怀疑 I2C。

---

## 5. Step 2：device / kernel 产品侧挂点

| 文件 | 作用 | 实际值 |
|---|---|---|
| `u-V7/device/mediateksample/aiot8391p2_64_bsp/ProjectConfig.mk` | 产品级类别开关 | `:9 CUSTOM_KERNEL_ACCELEROMETER = yes`、`:10 CUSTOM_KERNEL_ALSPS = yes`（`237bcfa3c` 同期由空改为 yes）；`:8 CUSTOM_HIFI_SENSORS = no`、`:11-15` BARO/GYRO/MAG/STEP_* 为空或 no |
| `.../ko_order_table.csv` | AP 侧框架 ko 的分区与加载顺序 | `:193 hf_manager.ko`、`:194 sensorhub.ko`，均为 `vendor,Y,N,user/userdebug/eng`（`2dd5bb99` 一次加两行） |
| `.../gki_ko.mk` | 按 ko 表自动生成追加项 | 文件头明确 "Please modify ko_order_table.csv instead of gki_ko.mk"，**不要手改** |
| `.../init.insmod.mt8189.cfg` | 通用加载规则 | `:10 modprobe|*`，**不要手改** |
| `u-V7/kernel/kernel_device_modules-6.1/arch/arm64/configs/mgk_64_k61_defconfig` | AP 侧框架开关 | `:578 CONFIG_MTK_SENSOR_SUPPORT=m`、`:579 CONFIG_MTK_SENSORHUB=m` |
| `.../kernel_device_modules-6.1/drivers/misc/mediatek/sensor/2.0/{core,sensorhub}/` | `hf_manager.ko` / `sensorhub.ko` 源码 | 属基线 `init` 提交，新增器件一般不动 |

设备侧已见的加载形态（`outputs/backlight_diag_20261030/normal_firmware/baseline.txt:1684-1688`，历史快照）：

```
sensorhub        77824   0 - Live               (OE)
hf_manager       57344   5 sensorhub, Live     (OE)
scp             192512   1 sensorhub, Live     (OE)
mtk_tinysys_ipi  28672   4 fhctl,mcupm,sensorhub,scp, Live ...
```

---

## 6. Step 3：SCP 固件必须"重编 + 打包 + 刷入"

这是本指南最关键、也最容易被跳过的一步。`zbuild_8391.sh:31-37` 显式删除 SCP elf：

```bash
# zbuild_8391.sh:31-37（BUILD_VNDK 片段，只读引用）
rm -rf out/target/product/aiot8391p2_64_bsp/obj/{PRELOADER_OBJ,LK_OBJ,KERNEL_OBJ,KLEAF_OBJ,DA_BR_OBJ}/
rm out/target/product/aiot8391p2_64_bsp/obj/TINYSYS_OBJ/tinysys-scp_intermediates/RV55_A/scp/tinysys-scp-RV55_A.elf
source build/envsetup.sh && export OUT_DIR=out && lunch vnd_aiot8391p2_64_bsp-$build_type \
  && make installclean && make vnd_images krn_images -j$build_jobs
```

| 环节 | 路径 / 证据 | 检查方法 |
|---|---|---|
| SCP 编译中间产物 | `u-V7/out/target/product/aiot8391p2_64_bsp/obj/TINYSYS_OBJ/tinysys-scp_intermediates/RV55_A/scp/`：`tinysys-scp-RV55_A.elf/.bin/.map/.asm`、`link.ld` | elf/bin 时间戳晚于驱动源码；`.map` 搜 `sc7a20h_init` / `sip1221LR1S_init` |
| 驱动确已编入 | 同目录 `middleware/sensorhub/drivers/physical/accgyro/sc7a20h.P`、`.../alsps/sip1221LR1S.P`、`project/.../sensor/dts.P` | `.P` 依赖文件存在 = 该源文件进入编译 |
| 最终固件 | `out_load/scp.img`（398,144 字节，2026-11-05 产物） | `build.log:5817/5855` 的 `ln -sf .../RADIO/scp.img`、`.../IMAGES/scp.img`；`:17276` `extract_img_from_target_files IMAGES/scp.img` |
| 刷机覆盖 | `out_load/MT8189_Android_scatter.txt` 中的 scp 分区项 | 确认刷机配置包含 `scp.img`；只刷 `vendor_dlkm.img` / `dtbo.img` **不会**更新 SCP 驱动 |

> **风险**：普通增量 `make` 可能不追踪 SCP 固件依赖。新增/修改 SCP 驱动后按脚本做法删除 `tinysys-scp-RV55_A.elf` 强制重建，并用 `.map` / `.P` / 时间戳三重确认，不要只凭 "build SUCCESS"。

---

## 7. Step 4：构建、产物核对与验证强度

### 7.1 命令

```bash
# 推荐：根目录 split-build 入口，显式给 -j
./zbuild_8391.sh -b vndk -j "$(nproc)" -t userdebug   # vendor + kernel（含 SCP 固件清理/重建）
./zbuild_8391.sh -b all   -j "$(nproc)" -t userdebug   # 两侧 + 合并 out_load/
./zbuild_8391.sh -b pac   -j 1 -t userdebug            # 仅合并已有镜像

# u-V7 内等价直接入口
cd u-V7 && source build/envsetup.sh && export OUT_DIR=out \
  && lunch vnd_aiot8391p2_64_bsp-userdebug \
  && make vnd_images krn_images -j"$(nproc)" 2>&1 | tee build_u.log
```

| 改动类型 | 最小验证强度 | 必须额外确认 |
|---|---|---|
| 仅改 SCP 驱动 / `dts.c` / `project.mk` / `sensorhub.mk` / `overlay_sensor.h` | `make vnd_images` + 强制重编 SCP elf | `scp.img` 时间戳、`.map`/`.P` 含新驱动、scatter 含 scp 分区 |
| 改 `SensorListV2.cpp`、自动亮度配置、feature XML | 至少 `vnd_images`；涉及 system 接口时须在 `b/` 侧验证 | `installed-files-vendor.txt`、feature 与实际 `getSensorList` 一致 |
| 改 `ProjectConfig.mk` / `ko_order_table.csv` | `vnd_images krn_images` | 最终 `.config`、`modules.load*`、`modules.dep` |
| 完整发布 | `-b all` + `-b pac` 产物核对 | `out_load/` 内每个 image 不是旧 system/vendor/kernel 组合 |

### 7.2 产物核对点

| 产物 | 路径 | 核对内容 |
|---|---|---|
| SCP 中间物 | `.../obj/TINYSYS_OBJ/tinysys-scp_intermediates/RV55_A/scp/` | `.elf/.bin/.map/.asm`、`dts.P`、新驱动 `.P` |
| 合并发布 | `out_load/scp.img`、`out_load/vendor_dlkm.img` | 时间戳与本次构建一致；scatter 含 scp 分区 |
| ko 打包日志 | `build.log:5509` `hf_manager.ko`、`:5570` `sensorhub.ko`、`:5568` `scp.ko` | 三个框架模块都被处理 |
| ko 清单 | `out_load/vendor_dlkm.map:31` `hf_manager.ko`、`:88` `scp.ko`、`:90` `sensorhub.ko` | 模块确实进入 `vendor_dlkm` |
| HAL / APK 清单 | `out_load/installed-files-vendor.txt` | `:39 SensorHub.apk`、`:310 sensors.mediatek.V2.0.so`、`:463 sensors-service.multihal`、`:731 android.hardware.sensors@2.X-subhal-mediatek.so`、`:823 libem_sensor_jni.so` |

**日志规则**（`AGENTS.md`）：定位第一个 `FAILED:` / `error:` 及其完整命令，不要只看 ninja 汇总。

---

## 8. Step 5：方向、采样率、标定与上层生效性（必修项）

| 主题 | 机制 / 证据 | 做法 |
|---|---|---|
| 加速度 `direction` | `sensor_manager.c:114 coordinates[]`、`:137 coordinate_map(unsigned char direction, int32_t *data)`；`dts.c:55` 当前 `6`；`d5948113f` 把 `1 → 6` | 用 `Y:\mt8391\accel_direction.bat`（`:98-139`）输入三个静态姿态的 **Android 加速度 XYZ（含重力）**，算出 0~7 的 direction；改 `dts.c` 后**重编 SCP 固件并重启**，复测正反六姿态。工具 `:139` 明确"仅计算，不自动修改源码" |
| raw_data 陷阱 | 工具 `:101`：驱动 `raw_data` 日志位于 direction 转换**之前** | 不要把 raw_data 当 Android 坐标输入；测试程序也不要额外按屏幕旋转换轴（`:102`） |
| 工具与源码不同步 | `accel_direction.bat:106` 仍写"P2 源码默认是 1"，而当前 `dts.c:55` 是 `6` | **以设备上实际运行的 SCP 固件为准**，先确认当前固件 direction 再计算 |
| 采样率 / ODR | `397958345` 把 `qmi8658.c` 从 7.15 Hz 修回 14.3 Hz（**其它板型器件**） | 用 `dumpsys sensorservice` / 采样工具实测 minDelay 与实际 ODR；不要照抄其它板型寄存器值 |
| 光感"注册了但不起作用" | `46609fc39` 修的是 `FrameworkResOverlayExt/Android.mk`（自动亮度配置）；`vnd_update_readme.txt:306` 记有"合入光感标定数据" | 分两层查：驱动/上报是否生效 → 上层自动亮度配置、标定数据是否到位 |
| 标定 / 校准 UI | `b860696c8`、`7611df29` | 检查 SensorHub 校准页面与 `libem_sensor_jni.so` 在新 SDK/targetSdk 下的行为 |
| 设备侧已见证据 | `display_at_max.txt:247`：`mLightSensor={Sensor name="sip1221LR1S_als", vendor="si", type=5, maxRange=65535.0, ...}` | 来自背光诊断，**只能证明当时那版固件状态**，不是本次新增的验收 |

---

## 9. Step 6：设备验证（分阶段，每阶段有通过标准）

> 本轮**未连接设备**，以下命令均为待执行动作；节点可读性与输出格式需在目标设备上确认。

### A. 设备身份与版本（先固定基线）

```bash
adb shell getprop ro.build.version.release; adb shell getprop ro.build.version.sdk
adb shell getprop ro.vendor.build.version.release; adb shell getprop ro.vendor.build.version.sdk
adb shell getprop ro.build.fingerprint; adb shell uname -a
```

通过：记录 6 项，确认设备 fingerprint / 内核构建与本次产物对应（system API 36 + vendor API 34 必须分别记录）。

### B. 内核 / 固件枚举

```bash
adb shell 'ls -l /dev/hf_manager'
adb shell 'cat /proc/modules | grep -iE "sensorhub|hf_manager|scp"'
adb shell 'dmesg | grep -iE "scp|sensorhub|hf_manager|i2c|sc7a20h|sip1221"'
adb shell 'cat /sys/kernel/debug/devices_deferred'      # 可读性需实机确认
```

通过：`/dev/hf_manager` 存在；`sensorhub` / `hf_manager` / `scp` 已加载且依赖关系与第 5 节历史形态一致；无 I2C NAK、`device register fail`、probe defer 循环。

### C. HAL 与 framework 枚举

```bash
adb shell dumpsys sensorservice | head -120
adb shell 'dumpsys display | grep -i mLightSensor'      # 该字段在 display_at_max.txt:247 有实机先例
adb shell 'pm list features | grep -i sensor'
```

通过：`getSensorList` 出现 L2/L3 约定的名字（`sc7a20h_acc`、`sip1221LR1S_als`），type / vendor / maxRange / minDelay 与 HAL 静态表一致；`pm list features` 与实际传感器列表一致（否则触发 `94f50b82` / `1ea0ecb7` 那类 CTS 失败）。

### D. 数据正确性

| 类型 | 动作 | 通过标准 |
|---|---|---|
| 加速度 | 正反六姿态静止取值；旋转设备看自动转屏 | 各轴符号/量级符合设备坐标系；direction 与 `dts.c` 一致；不用 raw_data 对账 |
| 光感 / 接近 | 遮挡 / 强光 / 暗室，观察上报值与自动亮度 | 数值单调、量级合理；自动亮度实际变化（对应 `46609fc39`） |
| 采样率 | 长时采样统计实际 ODR | 与 HAL `minDelay` / 驱动配置一致（`397958345` 类问题） |
| 标定 | SensorHub 校准页面、校准数据读写 | 无 crash，校准后数据变化符合预期 |

### E. 稳定性与合规

- 冷启动、休眠唤醒、反复 enable/disable、SCP 复位恢复、长时间采样无丢帧/卡死。
- `CtsSensorTestCases`、`CtsAppTestCases`（`hasSystemFeature` vs `getSensorList` 一致性）、涉及自动亮度时补 Display 相关用例；权限相关参考 `417bd9cb4`（SensorHub targetSdk / GTS）。
- 确认刷入的 `scp.img` 就是本次重编产物（时间戳 / `.map` 符号 / 设备侧行为三者对应）。

---

## 10. 故障现象 → 定位对照表

| # | 现象 | 优先排查 | 证据 / 提交 |
|---|---|---|---|
| 1 | 驱动编过、`dmesg` 正常，但 `getSensorList` 没有该 sensor | L2/L3 命名不一致（4.2）；或 `hf_manager` 未查到该 type 被 `removeSensor()` 过滤 | `SensorListV2.cpp:965-1002`、`HfManager.cpp:56` |
| 2 | 换镜像后新驱动完全没生效 | `scp.img` 未重编 / 未打包 / 未刷入 | `zbuild_8391.sh:36`、`build.log:5817/5855`、`.P`/`.map` 核对 |
| 3 | 加速度方向错、旋转异常 | `dts.c` direction 0~7；误用 raw_data；工具默认值过期 | `d5948113f`、`sensor_manager.c:114/137`、`accel_direction.bat:106` 与 `dts.c:55` 不一致 |
| 4 | 光感已注册但自动亮度不变 | 上层 `FrameworkResOverlayExt` 配置、标定数据、Display 策略，而非驱动 | `46609fc39`、`vnd_update_readme.txt:306` |
| 5 | 采样率只有一半 | 驱动 ODR / `down_sample` 配置；别照抄其它板型寄存器值 | `397958345`（`qmi8658`，另一板型） |
| 6 | CTS `hasSystemFeature` true 但 `getSensorList` 为空 | feature XML / `ProjectConfig.mk` 声明与实际传感器不一致 | `1ea0ecb7`、`94f50b82` |
| 7 | 复合器件只上报了部分类型 | 每个 `support_list[]` 的 name 都要有 HAL 静态表条目；检查 `_wakeup` 变体 | `sip1221LR1S.c:84,92`、`SensorListV2.cpp:986-995` |
| 8 | SCP 编译报错 / overlay 链接异常 | `overlay_sensor.h` 段选择、`sensorhub.mk` 的 `C_FILES`、`project.mk` 宏三者是否一致 | `237bcfa3c` / `8b55c85ff` 的六点对应关系 |
| 9 | 刷机后行为与源码不符 | `out_load/` 是否沿用旧 system/vendor/kernel 组合、`scp.img` 是否旧版 | `AGENTS.md`、`vendor/AGENTS.md:38-39` |

---

## 11. 交付前 Checklist

- [ ] 硬件参数表填满；I2C 应答、供电、EINT 与安装方向实测；已确认器件走 SCP sensorhub 链（0.3）。
- [ ] 六个必改点全部落地：驱动源码、`project.mk`、`sensorhub.mk`、`dts.c`、`overlay_sensor.h`、`SensorListV2.cpp`。
- [ ] 驱动 `support_list[]` 与 HAL `sensor_t` 字段逐项核对；复合器件每个上报类型都有匹配条目。
- [ ] L1~L4 四层名字逐项对照；含大写 / `_wakeup` 变体的匹配行为已确认。
- [ ] `ProjectConfig.mk` 类别开关已开；`ko_order_table.csv` 的 `hf_manager.ko` / `sensorhub.ko` 已在表中；`gki_ko.mk` / `init.insmod` 未被手改。
- [ ] SCP `elf` 已强制重建，`.map` / `.P` 含新驱动；`out_load/scp.img` 时间戳与本次构建一致；scatter 含 scp 分区。
- [ ] 构建日志首错已清零；HAL so / `SensorHub.apk` 在 `installed-files-vendor.txt` 中。
- [ ] 设备 A~E 阶段通过：方向六姿态复测、采样率、标定、自动亮度、CTS feature 一致性。
- [ ] 报告写清修改文件、构建目标、产物路径、验证命令与未验证风险；区分事实 / 推断 / 待验证。

---

## 12. 事实、推断与待验证

| 类别 | 内容 |
|---|---|
| **事实** | 三个 Git project 的提交清单、日期与 diff 规模；当前源码中 `dts.c` / `project.mk` / `sensorhub.mk` / `overlay_sensor.h` / `SensorListV2.cpp` / `ko_order_table.csv` / `defconfig` 的具体值；`SensorListV2.cpp:965-1002` 的运行时过滤机制；`/dev/hf_manager` 节点；`zbuild_8391.sh:36` 删除 SCP elf；`out_load/scp.img` 与 `vendor_dlkm.map` 的模块清单；设备快照中出现过 `sip1221LR1S_als` 与 `sensorhub/hf_manager/scp` 模块。 |
| **推断** | "L1/L2 命名分层的规则可推广到新器件""`sip1221LR1S_flicker` 因 HAL 无对应条目被过滤""增量构建会漏重编 SCP 固件""同 Overlay 段启用多器件会冲突""新增器件不需改 kernel 框架"——由两个样本、构造脚本与基线提交推出，**未经本轮实机或新建模验证**。 |
| **待验证** | 新构建镜像是否包含重编后的 `scp.img` 与全部 HAL 产物；L2/L3 名字大小写敏感行为（`sip1221LR1S` 含大写）；`direction=6` 在目标设备上的六姿态结果；CTS 在 Android 16 system + API 34 vendor 组合下的结果；`_wakeup` 变体的实际注册与匹配。 |
| **下一条最小验证动作** | 在 Linux 构建环境执行一次 `make vnd_images krn_images`（先删除 `tinysys-scp-RV55_A.elf`），然后核对：① SCP `.map` 含 `sc7a20h_init` / `sip1221LR1S_init`；② `out_load/scp.img` 时间戳；③ `installed-files-vendor.txt` 含 `sensors.mediatek.V2.0.so`。无需刷机即可排除"配置/编译/打包未生效"三类问题。 |
| **本轮未做** | 未编译、未打包、未刷机、未连接设备、未执行 CTS；**未在 SDK 内修改、移动、新增或删除任何文件**。 |

---

## 附录 A：文件映射总表

| 层 | 路径（相对 `u-V7/`） | 作用 |
|---|---|---|
| SCP 驱动 | `vendor/mediatek/proprietary/tinysys/scp/middleware/sensorhub/drivers/physical/<accgyro\|alsps\|mag\|baro>/` | 物理器件驱动，`sensor_device_register` |
| SCP 驱动框架 | `.../middleware/sensorhub/core/sensor_manager.c` | `coordinates[]` / `coordinate_map()`，方向与广播 |
| SCP 项目 | `.../tinysys/scp/project/RV55_A/mt8189/aiot8391p2_64_bsp/project.mk` | 类别 / 器件宏开关 |
| SCP 项目 | `.../aiot8391p2_64_bsp/sensor/dts.c` | SCP 侧 `key_pair` 设备参数 |
| SCP 项目 | `.../aiot8391p2_64_bsp/inc/overlay_sensor.h` | Overlay 段登记 |
| SCP 平台 | `.../tinysys/scp/project/RV55_A/mt8189/platform/features/sensorhub.mk` | `C_FILES` 编译清单 |
| HAL | `vendor/mediatek/proprietary/hardware/sensor/2.0/hal/SensorListV2.cpp` | 静态 `sensor_t` 表 + 运行时过滤 |
| HAL | `.../hardware/sensor/2.0/core/HfManager.cpp` | `/dev/hf_manager` ioctl 封装 |
| kernel 框架 | `kernel/kernel_device_modules-6.1/drivers/misc/mediatek/sensor/2.0/{core,sensorhub}/` | `hf_manager.ko` / `sensorhub.ko`（基线） |
| kernel | `.../arch/arm64/configs/mgk_64_k61_defconfig` | `CONFIG_MTK_SENSOR_SUPPORT` / `CONFIG_MTK_SENSORHUB` |
| device | `device/mediateksample/aiot8391p2_64_bsp/ProjectConfig.mk` | `CUSTOM_KERNEL_ACCELEROMETER/ALSPS/...` |
| device | `.../ko_order_table.csv`、`gki_ko.mk`、`init.insmod.mt8189.cfg` | ko 分区、顺序与加载（只改第一项） |
| 构建 | `zbuild_8391.sh`、`build.log`、`u-V7/out/.../TINYSYS_OBJ/`、`out_load/` | SCP 固件重编、split build 与合并发布 |

## 附录 B：提交索引（本指南范围内）

| commit | 日期 | project | 说明 |
|---|---|---|---|
| `94f50b82` | 2025-10-09 | vendor | CTS compass feature 一致性 |
| `397958345` | 2026-03-10 | vendor | 采样率修复（`qmi8658`，其它板型） |
| `1ea0ecb7` | 2026-03-18 | device | CTS 距感 feature 声明 |
| `46609fc39` | 2026-03-27 | vendor | 光感自动亮度上层配置 |
| `237bcfa3c` / `2dd5bb99` | 2026-09-29 | vendor / device | 加速度 `sc7a20h` 新增 |
| `8b55c85ff` | 2026-10-13 | vendor | 光感 `sip1221LR1S` 新增 |
| `d5948113f` | 2026-10-27 | vendor | 加速度 direction 1→6 |
| `b860696c8` / `7611df29` / `456c0b68` / `417bd9cb4` | 2026 年内 | vendor / device | SensorHub 校准 UI、calibration crash、EngineerMode apk、targetSdk/GTS |

## 附录 C：参考文档（只读引用，未修改）

- `Y:\mt8391\AGENTS.md`、`u-V7/vendor/AGENTS.md` —— split build、SCP/固件、跨版本接口与验证强度规则。
- `Y:\mt8391\accel_direction.bat`、`outputs/accel-direction/` —— 加速度方向计算工具与映射表（注意其默认值与当前源码不同步）。
- `outputs/backlight_diag_20261030/device_recheck/display_at_max.txt`、`outputs/backlight_diag_20261030/normal_firmware/baseline.txt` —— 设备侧光感注册与模块加载的旁证快照。
- `outputs/backlight_diag_20261030/normal_firmware/vnd_update_readme.txt` —— 供应商更新日志中的 sensorhub / 标定相关文字记录（多为其它板型）。
