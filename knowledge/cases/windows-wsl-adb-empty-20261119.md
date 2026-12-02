# Windows ADB 列表为空，WSL 安装关联待证

日期：2026-11-19。平台：RK3588S，ro.product.model=rk3588s_u；板型、源码、系统版本未知。

用户现象：设备管理器可见 ADB，PowerShell adb devices 为空；用户补充刚在 WSL Ubuntu 安装 adb。

实测：Windows USB VID_2207 PID_0006，Android ADB Interface，WinUSB，Rockchip oem17.inf，ProblemCode=0。PATH 有 platform-tools 36.0.0 和 scrcpy 所带 37.0.0。初次 devices 为空；重启默认服务的过程中曾出现 protocol fault，原因未定。独立 5038 端口 nodaemon 服务等待三秒后发现 46051baa15f20c13 device，USB trace 收到 CNXN 并建立连接。结束诊断服务后，默认 5037 启动服务并等待三秒，同样发现设备，adb shell getprop ro.product.model 成功。

WSL 实测 /usr/bin/adb 存在；检查当时无 adb 服务进程，也无 5037 监听。没有证据证明 WSL 抢占端口。Windows 驱动和 USB 链路在成功测试期间工作；最初失败可能与服务瞬态或枚举时序有关，未确定根因。未更换驱动、未改 PATH、未卸载 WSL adb、未改设备设置。

原始独立端口日志：C:/Users/Administrator/AppData/Local/Temp/codex-adb-diag-20261119/stderr.txt。该路径为临时证据，可能被清理。旧 adb.log 的其他序列号和历史 I/O 错误不用于证明本次根因。

结果：本轮默认端口 devices 和 shell 均验证成功，尚未进行长期或插拔回归。仅保存案例，不晋级已验证修复 Skill。若复发，需在失败时同步抓取两侧 5037 监听、服务进程和 USB 归属。
