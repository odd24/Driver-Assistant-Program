# MT8391 Android BSP 工作区指南

## 工程定位与版本事实

- 本目录是 MT8391/MT8189 AIoT BSP 的 split-build 工作区，不是一棵单体 Android 源码树。
- `u-V7/` 是 vendor、kernel、bootloader、firmware 侧工作树；默认产品是 `vnd_aiot8391p2_64_bsp-userdebug`，输出到 `u-V7/out/`。
- `b/` 是 Android 16 system 侧工作树，active repo manifest 为 `mt8391-b-V4.32`；产品是 `sys_mssi_aiot_64_cn_armv82_wifi-next-userdebug`，输出到 `b/out_sys/`。
- Android 16 证据来自 `b/build/release/`：默认 release config 指向 `bp2a`，`RELEASE_PLATFORM_VERSION_LAST_STABLE=16`、SDK 36/36.0、codename `REL`，build ID 为 `BP2A.250605.031.A3`。`b` 当前尚无可核实的 `out_sys/.../system/build.prop`，首次出包后仍要用实际产物确认最终 release、SDK、安全补丁和 fingerprint。
- `u-V7` vendor tree 仍是 Android 14/API 34/UP1A 基线。这是 Android 16 system + 冻结 vendor 的跨版本 split build；处理 API、VNDK、VINTF、sepolicy 或兼容性问题时必须分别标明 system 与 vendor 版本，不能把整套 SDK 当作同版本单树。
- 设备侧建议同时记录：`adb shell getprop ro.build.version.release`、`ro.build.version.sdk`、`ro.vendor.build.version.release`、`ro.vendor.build.version.sdk`、`ro.build.fingerprint`、`uname -a`。
- 产品名是 MT8391，底层 board platform 是 `mt8189`：`MTK_PRODUCT_LINE_PLATFORM=MT8391`，而 `TARGET_BOARD_PLATFORM`、`MTK_PLATFORM`、DTS compatible、驱动平台名及 scatter 文件均主要使用 MT8189。搜索代码时两个名字都要查。
- 内核为 ACK/GKI 6.1，当前 `u-V7/kernel-6.1/Makefile` 版本是 6.1.145。

## 目录与职责

- `zbuild_8391.sh`：根目录 split-build 入口。`-b all` 构建两侧后打包，`-b vndk` 构建 vendor+kernel，`-b mssi` 构建 system，`-b pac` 仅合并现有镜像；必须显式给 `-j`，默认 build type 是 `userdebug`。
- `u-V7/device/mediateksample/aiot8391p2_64_bsp/`：P2 板级产品、feature 开关、模块安装/加载、init、板级 DTS 名称。
- `u-V7/device/mediatek/mt8189/`：MT8189 公共 BoardConfig、fstab、init 和平台产品配置。
- `u-V7/device/mediatek/kernel/mgk_64_k61_wifi/`：内核产品入口，选择 `mgk_64_k61_defconfig`、`wifionly.config` 和 `kernel-6.1`。
- `u-V7/kernel-6.1/`：Android common/GKI 基线源码。除修复通用内核或确需改 GKI ABI 外，板级驱动不要首先放这里。
- `u-V7/kernel/kernel_device_modules-6.1/`：MediaTek device kernel 源码，包含主要 SoC 驱动、DTS、defconfig 和 Kleaf 模块清单，是日常 Driver/BSP 开发主目录。
- `u-V7/kernel/vendor/mediatek/kernel_modules/`：Kleaf 工作区使用的外置厂商模块，如 connectivity、GPU、camera、MET。`u-V7/kernel/WORKSPACE` 还把 `../vendor/mediatek` 映射为外部仓库；不要把它误认为 `kernel_device_modules-6.1/drivers/`。
- `u-V7/vendor/mediatek/proprietary/`：HAL、native service、firmware、preloader/LK、tinysys、构建和打包工具。
- `b/`：Android 16 MSSI/system tree。Driver/BSP 问题只有涉及 framework、system service 或 system/vendor 接口时才应在这里修改。

## 标准构建与产物链

构建应在大小写敏感、支持 symlink 的 Linux/bash 环境执行；当前 Windows 映射盘适合检索和编辑，不应据此假定完整 Android/Kleaf 构建可运行。

```bash
# 完整 split build + 合并到 out_load/
./zbuild_8391.sh -b all -j "$(nproc)" -t userdebug

# Driver/DTS 常用：只构建 u-V7 的 vendor 与 kernel 镜像
./zbuild_8391.sh -b vndk -j "$(nproc)" -t userdebug

# 在 u-V7 内等价的直接入口
source build/envsetup.sh
export OUT_DIR=out
lunch vnd_aiot8391p2_64_bsp-userdebug
make vnd_images krn_images -j"$(nproc)" 2>&1 | tee build_u.log

# 已有两侧镜像时仅合并
./zbuild_8391.sh -b pac -j 1 -t userdebug
```

- system 镜像：`b/out_sys/target/product/mssi_aiot_64_cn_armv82_wifi/images/`。
- vendor/kernel 中间镜像：`u-V7/out/target/product/aiot8391p2_64_bsp/images/`。
- kernel/Kleaf：`u-V7/out/target/product/aiot8391p2_64_bsp/obj/KLEAF_OBJ/dist/kernel_device_modules-6.1/`；`vmlinux` 位于对应的 `mgk_64_k61_kernel_aarch64.<variant>/` 下。
- 合并发布目录：根目录 `out_load/`，由 system 侧 `images/split_build.py` 合并 system、vendor、kernel 镜像。
- 根脚本的 `BUILD_MSSI` 会围绕 `libtinyalsa.so` 复制执行两次 system build，并写入 `b/prebuilts/vndk/v34/...`；这是 Android 16 system 与 API 34 vendor 的兼容耦合点。不要在未验证音频 HAL/VNDK 兼容性和最终镜像内容前擅自简化为单次构建。
- `u-V7/build_vndk.log`、`u-V7/build_u.log`、`b/build_mssi.log`、`b/build_v.log` 是首要构建日志。分析失败要定位第一个 `FAILED:`/`error:` 及其完整命令，不要只看最后的 ninja 汇总。
- `zbuild_8391.sh` 已切换到 `b/`。但 `8391_copyimages.sh` 仍引用 `mt8391_u`、`mt8391_v`、P3 和固定服务器路径，`show_log_result.sh` 仍读取 `u/`、`v/`；后两者是历史脚本，未经逐项校正不要作为本工作区的可靠入口。

## Driver/BSP 问题处理规则

- 开始修改前先建立完整链路：硬件/现象 → DTS node/compatible → 驱动 probe → Kconfig/defconfig → Makefile/BUILD.bazel → Kleaf 模块清单 → `ko_order_table.csv` 分区与顺序 → init/ueventd/SELinux/HAL 使用者。
- P2 是默认目标；仓库还含 P3、6637、7921s 等变体。除非问题明确属于其他板型，不要把相邻产品配置复制到 P2。
- 新增或移动 `.ko` 时，同时检查 `kernel_device_modules-6.1/kernel/kleaf/mgk_64_k61.bzl`、对应 `BUILD.bazel`/Makefile、`device/.../gki_ko.mk`、`ko_order_table.csv` 和 `init.insmod.mt8189.cfg`。只让源码编过不代表模块会进入镜像或按正确顺序加载。
- DTS 改动必须核对 base DTB 与 product DTBO overlay 两层，并在设备上用 `/proc/device-tree` 或反编译最终 DTB/DTBO 验证实际生效内容；不要只凭源文件判断。
- GKI/ACK 修改要关注 KMI symbol list、模块 ABI、`Module.symvers` 和 vendor module 依赖。能在 device/vendor module 内解决的问题，不要无理由改 common kernel ABI。
- suspend/resume 问题按电源域、clock/regulator、pinctrl sleep state、runtime PM、wakeup IRQ、设备 suspend/resume 回调顺序检查；必须给出失败发生在哪个阶段及前后日志时间线。
- IRQ/并发 review 要明确 hardirq/threaded IRQ/workqueue/timer/tasklet/process context，核对共享数据的锁、IRQ save/restore、sleeping API、remove/shutdown 与异步任务的竞态，以及 suspend 中断窗口。
- crash 分析优先收集完整串口或 pstore/ramoops、`dmesg`、异常寄存器、调用栈、模块列表/taint、精确 `vmlinux` 和 `.ko`。符号化结果必须与设备 fingerprint、kernel build、KASLR 地址修正匹配。
- 日志结论区分“事实、推断、待验证项”，给出下一条最小验证动作；不要用增加延时、无限重试或屏蔽错误作为最终修复。

## 修改与验证边界

- 不编辑 `u-V7/out/`、`b/out_sys/`、`bazel-*`、生成的 `Android.bp`/`Makefile` 链接或打包产物来修源码问题。
- 本 SDK 由多个独立 Git/repo project 组成；提交前在实际修改所属 project 内查看 diff/status，而不是假定根目录是 Git 仓库。若 Git 报网络盘 dubious ownership，先报告并使用显式一次性 `-c safe.directory=<exact path>` 做只读检查，不要擅自写全局 Git 配置。
- 验证强度按改动选择：编译目标模块 → `krn_images` → `vnd_images krn_images` → 必要时完整 split build；涉及启动、分区、模块顺序、VINTF 或 system/vendor 接口时不能只验证单个 `.ko`。
- 回报中写清修改文件、构建目标、产物路径、设备验证命令与未验证风险；大型全量构建只有在用户要求或确有必要时执行。

## SSH 访问与远程构建

- 允许通过 SSH 访问项目服务器 `192.168.10.250`，进行本项目范围内的源码检索、配置读取和日志分析。
- 当前 UNC 路径不等同于服务器上的 Linux 路径；首次访问时应确认 SSH 用户、项目绝对路径和构建环境，不要根据共享目录名称猜测。
- 可以执行与当前任务相关的只读诊断命令；源码修改和构建应在用户请求的范围内进行。
- clean、删除、刷机、签名、上传或发布等操作需要明确属于当前请求，不能仅凭 SSH 访问授权执行。
- SSH 访问失败时可以继续通过共享目录检索；不要擅自修改服务器权限、SSH 配置或全局 Git 配置。
- 不在 AGENTS.md 中保存密码、私钥或其他凭据。
