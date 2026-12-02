# MT8391 P2 Android 16 的 Build number 与日期构建号

- project_id: mt8391-main
- 日期：2026-11-24。板型 MT8391 P2 / MT8189，实机 ADB 型号 aiot8391p2_64_bsp，连接设备的属性与用户截图一致，物理样机编号未知。
- 源码基线：Y:/mt8391/b（mt8391-b-V4.32，P2 MSSI）与 u-V7（P2 vendor/kernel）。实机 system Android 16/API 36、BP2A.250605.031.A3；vendor Android 14/API 34；内核 6.1.145-android14-11-gde1f86d44945。当前目录产物和运行镜像的字节级对应未核验。

## 证据与结果

- 截图与 ADB ro.build.display.id 一致：sys_mssi_aiot_64_cn_armv82_wifi-userdebug 16 BP2A.250605.031.A3 mp5V432 test-keys。ro.build.version.incremental=mp5V432，ro.mediatek.version.release=alps-mp-b0.mp5-V4.32，ro.build.date 与 ro.system.build.date 均为 Fri Sep 11 19:42:43 CST 2026。全局 fingerprint 为 alps/vnd_aiot8391p2_64_bsp/aiot8391p2_64_bsp:16/BP2A.250605.031.A3/mp5V432:userdebug/test-keys。
- 本地 b/out_sys/target/product/mssi_aiot_64_cn_armv82_wifi/system/build.prop 的显示串和增量编号与设备一致。
- b/packages/apps/Settings/src/com/android/settings/deviceinfo/BuildNumberPreferenceController.java 读取 Build.DISPLAY，b/frameworks/base/core/java/android/os/Build.java 将其映射到 ro.build.display.id。b/build/soong/scripts/gen_build_prop.py 在 userdebug 分支将包含 BuildNumber 的 BuildDesc 写入显示属性。
- b/vendor/mediatek/proprietary/buildinfo_vnd/label.ini 的 MTK_INTERNAL_BUILD_VERNO 为 alps-mp-b0.mp5-V4.32。在 b 目录执行原 buildnumber.py，实际输出 mp5V432。以 Git Bash 设定 BUILD_NUMBER=20261124、清除 BUILD_NUMBER_FROM_LABEL 后加载 b/device/mediatek/build/vendorsetup.sh，实际输出 20261124。Soong build.go 读取环境并写入 out_sys/soong/build_number.txt。
- 复用方法：先用 ADB 对齐显示串、增量号、日期和指纹，再核对 system 属性生成器及厂商初始化脚本。对 userdebug 可在启动 Linux 块内构建前以 TZ=Asia/Shanghai date +%Y%m%d 生成并导出 BUILD_NUMBER。若只要求 system 带日期，可单独运行 MSSI sys_images，再与原 vendor/kernel 合包。BUILD_NUMBER 参与指纹与增量 OTA 标识，合包后检查最终指纹，正式发布时留意 OTA 基线及同日重编编号碰撞。
- 未验证：尚未按日期重新构建、合包、刷机或验证 OTA。本次未修改 SDK。没有晋级为正式 Skill，方法仅记录于此 MT8391 案例。

## 分钟级构建号的脚本接入验证

- 建议在 zbuild_8391.sh 的 BUILD 与 BUILD_MSSI 入口分别生成一次北京时间 YYYYMMDDHHMM，使用 BUILD_NUMBER=值 make sys_images 限定作用域。BUILD 从 vendor 编译前取时，BUILD_MSSI 从 system 编译前取时。纯 vndk 与 pac 无 system 编译步骤。
- Git Bash 加载原 b/device/mediatek/build/vendorsetup.sh，模拟 _wrap_build 为 printenv，验证 make 包装函数向子命令传递 12 位分钟构建号，同时调用方原 BUILD_NUMBER=mp5V432 保持有效。该测试覆盖 Bash 环境传递，尚未实际执行 Soong 构建、合包或刷机。脚本未写入。

## 脚本实施与验证

- 用户确认后修改 Y:/mt8391/zbuild_8391.sh，仅改 BUILD 与 BUILD_MSSI 的取时和 sys_images 调用。Bash 语法检查通过。
- 在隔离临时目录用原脚本和模拟构建命令验证 all、mssi、vndk、pac 四个入口。固定北京时间 2026-11-24 15:08，两个 sys_images 调用收到 202611241508，vendor 与 installclean 保留各自构建环境，pac 无 make 调用。
- 尚未运行实际编译、合包、刷机或验证最终设备属性。未新增或晋级 Skill。
