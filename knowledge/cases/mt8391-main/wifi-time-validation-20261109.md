# Wi-Fi 网络受限：错误日期与 HTTPS 验证失败的时间线

- project_id: mt8391-main
- 日期：2026-11-09（Asia/Shanghai）
- 平台/板型：MT8391 / MT8189，aiot8391p2_64_bsp，ADB 唯一在线设备；物理身份未额外绑定，序列号不归档。
- 源码基线：工作区 Y:/mt8391，b system + u-V7 vendor/kernel；本轮未做 Git 基线盘点，源码与运行产物精确对应未知。
- 实机 system：Android 16/API 36；fingerprint alps/vnd_aiot8391p2_64_bsp/aiot8391p2_64_bsp:16/BP2A.250605.031.A3/mp5V432:userdebug/test-keys。
- 实机 vendor：Android 14/API 34；fingerprint alps/vnd_aiot8391p2_64_bsp/aiot8391p2_64_bsp:14/UP1A.231005.007/mp5V7134:userdebug/test-keys。
- 内核：6.1.145-android14-11-gde1f86d44945。
- 现象：用户报告 Wi-Fi 已连接但显示网络受限。
- 原始证据摘录：[ADB 探测和校时日志](wifi-time-validation-20261109-evidence.txt)。文件保留探测时间、异常、HTTP 状态及校时前后值，未归档完整隐私日志。

## 事实

1. 当前 wlan0 已获得 DHCP IPv4 地址，默认路由和 DNS 均指向路由器。网关 ping 实测 3/3 回复、0% 丢包。
2. 错误设备日期 2026-09-11T12:34 时，DNS 成功、HTTP generate_204 返回 204，但两个 HTTPS 探测均出现 SSLHandshakeException: Chain validation failed。
3. time_detector 记录开机 PT5M31.271S 由网络时间建议自动校时：旧 Unix epoch 毫秒 1789130099047，新值 1794195402682，即由 9 月 11 日校正到 11 月 9 日。自动时间开启，建议来源为 pool.ntp.org。
4. 2026-11-09T03:36:54Z，HTTP 和两个 HTTPS 探测均返回 204。
5. 采集时默认网络 100，Wi-Fi capability 含 VALIDATED，策略含 IS_VALIDATED。未复现当前持续验证失败。

## 推断

时间明显滞后与 HTTPS 证书链失败同时出现，自动校时后 HTTPS 探测恢复，强烈支持“开机时间不准导致暂时网络受限”。没有捕获证书验证内层异常或证书有效期，因此不能直接声称已证明 CertificateNotYetValidException。HTTP 和 DNS 已成功，不支持当时完全断网的判断。

## 实际操作与结果

仅执行 adb devices/getprop/uname/date/ip/settings/dumpsys/logcat/cmd wifi status 及 3 次网关 ping。未修改设置、未关闭验证、未提权、未重启、未改 SDK、未构建或刷写。校时与网络恢复均为设备自身行为，发生于本轮诊断采集之前。

## 未验证与最小下一步

- 当前界面提示是否已消失，尚无用户反馈或界面采样。
- 错误初始时间的来源、RTC 掉电保持、每次冷启动是否复发均未知。
- 若冷启动复发，获准后同步采集 date、dumpsys time_detector、dumpsys network_stack 的启动时间线；以校时和 HTTPS 204/VALIDATED 的先后关系区分问题。不要用禁用 captive portal 检测掩盖故障。

## 可复用方法与 Skill 状态

对“Wi-Fi 已连接、HTTP 可用、HTTPS 探测证书失败”，将设备日期、time_detector 的单调启动时间与网络验证日志对齐；设备墙上时间跳变时不要仅按时间字符串排序。以实际活动 NetworkAgentInfo 的 VALIDATED 判断当前状态，不能用 NetworkOffer 的能力模板代替。
本轮只新增案例和证据；方法局限于本次 MT8391 观察，未晋级正式 Skill，未声称跨平台验证。
