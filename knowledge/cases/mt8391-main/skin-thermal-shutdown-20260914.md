# MT8391 P2 GPU 压测期间触发 Android 热关机

- project_id: mt8391-main
- 记录日期：2026-11-20。事件时间采用采集设备日志时钟，2026-09-14 15:13:58 左右。
- 日志设备：MT8391 P2（底层 MT8189），型号 aiot8391p2_64_bsp。System 为 Android 16/API 36、BP2A.250605.031.A3/mp5V432，vendor 为 Android 14/API 34、UP1A.231005.007/mp5V7134，运行内核 6.1.145-android14-11-gde1f86d44945。未物理确认样机编号。
- 对照源码：Y:/mt8391 的 b（项目基线 mt8391-b-V4.32）与 u-V7。源码与设备二进制、DTB/DTBO 的精确对应关系待确认。

## 现场证据

来源为用户提交的 mobilelog，位于微信文件 2026-11/debuglogger1/debuglogger/mobilelog。保留原日志，不在案例复制原始日志文件。

| 设备时间 | 证据 |
| --- | --- |
| 15:08:54.700 | 第一段 main_log 第 10735 行。TestGPU 界面出现前，SKIN 已报 70.833°C，CRITICAL。 |
| 15:08:55.499 | 第一段 events_log 第 1308 行。创建 com.into.stability/.TestGPU；关机前该界面的 SurfaceView 仍在出帧。 |
| 15:10:38.124 | 第一段 main_log 第 26638 行。SKIN 80°C，EMERGENCY。 |
| 15:13:53.924–15:13:56.938 | 第一段 main_log 第 56583–56893 行。SKIN 对应索引 29，连续读到 90°C 并报 SHUTDOWN。单独记录的数次异步通知仍为 89.666°C / EMERGENCY，不能用它们当作最终 SHUTDOWN 回调的直接证据。 |
| 约 15:13:58 | 第一段 kernel_log 第 14172–14188 行。开机相对时间 423.209610 秒，init 收到 system_server 的 sys.powerctl='shutdown,thermal' 并进入关机流程。mblog_history 同时记录 userShutDown for: 0thermal。 |
| 16:10:07.585 | 第二段 boot__normal/main_log 第 1251–1252 行，bootstat 从 /metadata/bootstat/persist.sys.boot.reason 读到 shutdown,thermal。第二段 pl_lk 的本次开机原因是 PowerKey。 |

第一段目录 APLog_2026_0914_150803__1，第二段目录 APLog_2026_0914_161035__2。第一段 last_kmsg 属于更早的 recovery 启动，结尾为 userrequested,recovery，不能用来解释本次事件。

## 源码核对与结论

- b/frameworks/base/services/core/java/com/android/server/power/ThermalManagerService.java:423 中，SKIN 收到 THROTTLING_SHUTDOWN 时调用 PowerManager.shutdown 并传入热关机原因。现场存在明确的 Android 主动热关机指令，单靠电源跌落或 watchdog 无法解释该序列。
- u-V7/vendor/mediatek/proprietary/hardware/thermal/aidl/default/thermal_map_table.h:108 的映射表将 ap_ntc 映射到 SKIN，:244 的默认等级表设置 70/80/90°C 为 CRITICAL/EMERGENCY/SHUTDOWN。实际日志的状态切换与默认表一致。
- u-V7/kernel/kernel_device_modules-6.1/arch/arm64/boot/dts/mediatek/aiot8391p2_64_bsp.dts:38、:833 将 ap_ntc 连到 tboardthermistor1（generic-adc-thermal，AUXADC 通道 0）。当前 DTS 的 kernel critical trip 是 120°C，属于另一层阈值。需要从实机 thermal_zone29/type 和最终设备树确认实际映射。
- 用户补充现场工况为高温箱测试。TestGPU 启动前 SKIN 已处于 CRITICAL，随后在压测过程中升至关机阈值。高温环境叠加设备负载发热，与日志升温过程相符。箱温设定值与实际温度、恒温时长、测试通过标准、NTC 邻近点测温及同期完整限频数据均未提供，暂无法量化环境与负载各自的影响或判定测试是否通过。

## 验证状态与复用

仅完成离线日志和当前源码对照。未连接设备、复现、修改源码或构建。下次获准复现时，先通过 dumpsys thermalservice 及 sysfs type 核对实际热区，再同步采集 ap_ntc、soc_max、CPU/GPU 频率与 cooling device 状态，并对照 NTC 邻近点测温。以温度分类、同次 init 关机请求和下一次 bootstat 持久记录三处互证。HAL 查询、异步回调与历史 last_kmsg 分属不同记录点，按时间及启动会话对齐后再判断因果。方法保留于案例，未晋级为独立 Skill。

