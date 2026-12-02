# P2 关机充电关闭状态源码核查

- project_id: mt8391-main
- 日期：2026-11-09
- 基线：Y:/mt8391 当前工作副本，未核对各 project commit；system b Android16/API36，vendor u-V7 Android14/API34，kernel6.1.145（工作区规则基线）。
- 硬件：用户说明设备无充电IC；本次未连接设备，设备身份、实际镜像版本未知。
- 操作：只读源码检索，无SDK修改、构建、刷机或实机测试。

## 事实与证据
源码路径均相对 u-V7/：
1. vendor/mediatek/proprietary/bootable/bootloader/preloader/custom/aiot8391p2_64_bsp/aiot8391p2_64_bsp.mk:23 与 bootloader/lk2/project/aiot8391p2_64_bsp.mk:52 均为 MTK_KERNEL_POWER_OFF_CHARGING=no。
2. preloader/platform/mt8189/feature.mak:634-636 仅变量为 yes 时定义同名C宏；rtc.c 的KPOC相关分支受该宏控制。
3. kernel/kernel_device_modules-6.1/arch/arm64/boot/dts/mediatek/aiot8391p2_64_bsp.dts:176起，lk_charger有disable-charger，charger有status="disabled"及disable-charger，mtk_gauge有disable-mtkbattery=<1>。
4. lk2/platform/mediatek/common/charger/mtk_charger.c:214读取disable-charger，816仅在未禁用时运行check_low_battery；824起mtk_charger_kpoc_check仍保留实现，836宏控制NORMAL_BOOT+BR_USB入口，else仍有vbat_val非零且低电压返回true的分支。vbat_val初始化为0。
5. device/mediatek/mt8189/init.mt8189.rc:74仍有on charger；公共USB rc仍保留ro.bootmode=charger分支。充电框架源码和模块配置没有整体删除。

## 判断与未验证项
当前P2源码配置已经关闭常规关机插电进入KPOC的入口，并禁用板级charger；应描述为配置关闭，不是流程代码彻底移除。低电压残留分支存在，不能只凭no开关保证所有路径绝无KPOC。未核对最终构建宏/DT和当前设备所刷preloader、LK、DTBO的一致性；未验证关机后插拔供电行为。
最小复验：使用与当前源码匹配的preloader/LK/DTBO，串口观察关机插电启动模式，并核对最终DT；若能进入Android读取getprop ro.bootmode（以及版本/fingerprint），结合串口判断是否进入charger模式。不要把KPOC关闭等同插电一定保持关机，后者需独立核对上电策略。

## 知识状态
关联既有charger-wakelock-suspend-20261104.md，区分内核charger禁用与bootloader KPOC入口。仅案例归档，未创建或晋级Skill，未产生实际测试结果。
