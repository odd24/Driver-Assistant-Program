# SN Writer 因 APDB 平台及版本不一致失败

- project_id: mt8391-main
- 日期：2026-11-09；仅离线日志与产物分析，无设备操作。
- 工作区：Y:/mt8391，MT8391/MT8189 P2 split build。规则基线 system Android 16/API36，vendor Android14/API34，kernel 6.1.145；本次设备 Android release/SDK、fingerprint、内核和物理身份未核实，不能用历史设备身份代替。
- 设备 META 返回：MT8189，alps-mp-u0.mp5-V7.134；不足以证明与当前源码或全部镜像精确一致。
- 工具：SN Writer V10.2104.0.0，USB/Tablet，Barcode(1)、Serial No(0)，Ignore DB Inconsistent(0)。
- 原始证据：C:/SNWriter_LOG/2026-11-09-14-17-54/MetaCore.log（关键行3845–3851）、同目录 SN Writer.log。

## 事实与关键原文

SN Writer.log：
```text
11/09/26 14:18:19.383 ... Preloader boot meta mode success!!
11/09/26 14:18:37.483 ... SP_META_ConnectInMetaModeByUSB_r(): ok.
11/09/26 14:18:37.766 ... LoadAPDatabase(): fail, [NVRAM] MAUI and DB is INCONSISTENT
```
省略号代表行内非关键前缀/源码位置，未改变错误正文。配置 APDB 为其他 MT8183 旧发布目录内的 APDB_MT6771_S01__W2232；网络服务器路径省略。

MetaCore.log：
```text
11/09/26 14:18:37.765 ... dbhwver=MT6771_S01, dbplatform=MT6771, dbchipver=S01
11/09/26 14:18:37.765 ... dbswver=alps-mp-r0.mp1-V8.421
11/09/26 14:18:37.765 ... HwVersion=MT8189, platform=MT8189
11/09/26 14:18:37.765 ... SwVersion=alps-mp-u0.mp5-V7.134
11/09/26 14:18:37.765 ... SWINCONSISTENT2-------->
11/09/26 14:18:37.765 ... AP_META_NVRAM_CheckMauiVersionConsistent(): error,return = 1!
```

## 判断与最小验证

确定的本次失败原因：已建立 META 通信后，APDB 一致性校验失败；所选数据库的平台和软件版本均不匹配。流程在初始化数据库阶段中止，未见实际 SN/Barcode 写入阶段。枚举阶段 friendly-name 警告不是这次中止点。

本机只读检查找到 Y:/mt8391/out_load/APDB_MT8189___W2601（318599 字节）；ASCII 可打印字符串含 MT8189_ 与 alps-mp-u0.mp5-V7.134，平台及软件版本与目标返回值相符。旁边的 _ENUM 文件未作为主 APDB 读取。该匹配不足以证明精确镜像对应关系。

处理建议及执行反馈：在 SN Writer 的 APDB 配置中选取实际刷机包配套的 APDB，本次推荐上述匹配文件，并保持一致性检查开启。用户反馈改选后 Barcode 写入成功；回读及一致性检查开关的最终状态未独立核验。无需通过忽略不一致绕过本次错误。

## 实际结果及方法状态

完成两份日志交叉核对及候选 APDB 字符串检查；未修改 SDK、工具配置、设备数据，未构建、刷机或重试写号。用户于2026-11-09反馈：“改选后，写barcode成功”。结论：更换匹配 APDB 后 Barcode 写入通过（用户实机报告），支持原 APDB 不匹配为本次失败原因。未取得重试日志，未独立核验写入值、回读、重启保持性或重复次数；不将 Barcode 成功扩大为其他 Serial No 项目通过。复用方法：按进入META、DB加载、一致性校验、写入、回读分阶段定位，并对比 DB/target 平台与软件版本。只形成项目案例，不新建或晋级正式 Skill，不声明跨平台验证。

