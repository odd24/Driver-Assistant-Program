# MT8189 AINOTE-X5Pro kernel panic 日志复核案例

日期：2026-11-09。状态：已验证日志事实，根因未闭环；未晋级 Skill。
平台：MT8189；设备 AINOTE-X5Pro；Android 15；显示版本 AINOTEX5P_3.4.1_06171304；当前内核 g680d4f986e33。源码基线、板级版本、复现条件未知。未做实机测试或修改。

证据和关键原文见 E:/Users/Administrator/Documents/ChatGPT/日志分析/自动关机原因复核报告.md；原始资料在同目录 重启分析资料。

事实：最近三条 boot reason history 为 kernel_panic；旧 last_kmsg 的 __d_add+0x11c Undefined instruction 属 g2cce0c554c60，内嵌时间 2026-09-07；11 份 last_kmsg 哈希完全重复。旧异常前约 7 秒电量 92%、4139mV、电池 19℃。11 月 1 日 14:09 的 reboot 是 OTA；4 月 userrequested 检查点与本次时间不对应。

假设：内核/BSP 缺陷、驱动内存破坏或硬件异常均需进一步区分；不以异常指令直接判定 DDR 损坏。用户“自动关机”若指持续断电，目前未匹配该事件。

可迁移经验：先核对启动原因、转储版本/时间和文件哈希；历史电池快照不能证明最新事件电源正常；thermal shutdownThresholds 是配置值，不等于已触发。

下一步：获取最新 panic 同次启动的 pstore/AEE/mrdump，配套当前符号；用同版固件正常机对照。无用户实机反馈，无修复验证。
