# MT8391 P2 解锁前后休眠电流差异

- project_id: mt8391-main。日期：2026-11-21。
- 用户报告开机保持锁屏后休眠 17 mA，上滑进桌面再休眠 27 mA，确认两次测量均拔掉 ADB USB。
- 实机 aiot8391p2_64_bsp，system Android 16/API 36，vendor Android 14/API 34，fingerprint alps/vnd_aiot8391p2_64_bsp/aiot8391p2_64_bsp:16/BP2A.250605.031.A3/mp5V432:userdebug/test-keys，内核 6.1.145-android14-11-gde1f86d44945。Y:/mt8391 源码与运行镜像的逐提交对应未验证。
- 原始摘录：[ADB 只读证据](./suspend-current-after-keyguard-20261121-evidence.txt)。

## 实际证据

- 第一次采样 keyguard showing=true，Android 用户已 RUNNING_UNLOCKED，framework Asleep、Wake Locks=0、autosuspend 已启用。Wi-Fi 和蓝牙关闭。
- 内核时间 32.010–32.120，Goodix 6-005d 响应 DRM blank，IRQ 禁用、ESD 关闭、Device power off。32.419 进入 s2idle，32.562 进入 MTK SPM，驻留 191.211 秒，26M off 99%，Vcore off 0%。32.837 IRQ48 type_c_port0-IRQ，32.948 PM exit，33.739 USB gadget CONFIGURED。Goodix 在亮屏前随整机 resume 重新供电。
- ADB USB 接入后 ssusb.wakelock 持续活跃，active_since 285298→298653→312297 ms。内核 success=1、fail=0，SPM sleep count=1。源码 drivers/usb/mtu3/mtu3_dr.c:292 在 USB_ROLE_DEVICE 持锁避免 suspend，:296 在 USB_ROLE_NONE 释放；drivers/misc/mediatek/extcon/extcon-mtk-usb.c:378/:386 将 Type-C sink attach/detach 转为相应角色。这能解释接线期间休眠受阻，两次无 USB 的电流差仍待对照。
- 同批日志有 xHCI 资源握手 timeout、cam_sel WARN 及 Goodix resume 的 IRQ depth 警告。缺少 27 mA 同步证据，未归因。

## 对照标准与验证状态

- 27 mA 窗口无 PM entry 时查持锁与进入前条件；短驻留或反复 abort 时查唤醒 IRQ 和中止阶段。若两个窗口均持续驻留，对照 SPM 的 26M/Vcore off、resource request 及面板/触控/音频等供电与 runtime PM。
- 增加亮屏后保持锁屏再灭屏的同条件对照，区分一次 suspend/resume 后资源状态改变与上滑本身。拔线测流，插回只回捞前序日志，插线自身 IRQ48 唤醒单独标记。
- 使用现有 userdebug su 只读读取内核证据。未修改 SDK、构建、刷写或独立测量电流。Skill 维持案例状态，未新建或晋级。

## 第二次 ADB 回捞

采集来自另一轮开机，日志由启动开始且内核单调时间重新计数；系统事件确认 11:53:58.782 Keyguard showing=0、Launcher 已恢复，最后一次灭屏由 timeout 触发。电流读数尚须与这轮驻留对齐。

| 阶段 | SPM 驻留 | 结束原因 | SPM REQ_STA_5/6 |
| --- | --- | --- | --- |
| 解锁前 | 1.876 s | 电源键 IRQ273/275 | 0/0 |
| 解锁后首次 | 4.983 s | RTC IRQ256 | 0x06666660/0x33 |
| 解锁后再次 | 10.484 s | Type-C IRQ48，插回 ADB | 0/0 |

解锁后灭屏，Goodix 100.506 记录 Device power off，HKC 背光 100.615、面板 100.789 记录 GPIO 拉低，100.834 进入 PM。RTC 唤醒后约 0.10 秒再次到 PM entry，101.477 Goodix 再断电。成功次数 3、失败次数 0。各次 26M off 99%、Vcore off 0%。板级 GPIO 日志是软件动作证据，未测实际电源轨。

依据 MT8189 spm_reg.h:1634–1648 和 lpm_logger.c:680–685，首次解锁后退出时 REQ_STA_5/6 非零部分对应 DPM 请求位。第二次退出已归零，因此这只是一次唤醒时的寄存器快照，不能据此证明持续持有或 DPM 导致 10 mA。若电流在 RTC 后下降，优先验证短时唤醒及其前后电流；若在连续低功耗驻留期间仍稳定 27 mA，在相同条件对照保持锁屏的亮灭屏循环，再查电源轨及平台资源。


## 同次冷开机 A/B/C 拔线测流

用户反馈 A 开机保持锁屏 14.69 mA，B 亮屏保持锁屏再灭屏 14.63 mA，C 上滑进桌面再灭屏 25.63 mA。C 比 B 高 11.00 mA。三段无 USB，C 后插回。只有每组一个读数，未提供准确采样时刻或长驻留读数。实机身份和 fingerprint 与前次一致。

| 组别 | 内核 PM entry 单调秒 | SPM 驻留 | 唤醒 |
| --- | --- | --- | --- |
| A | 31.029（30.370 第一次为零驻留） | 41.805 s | 电源键 |
| B | 36.006 | 22.686 s | 电源键 |
| C | 50.757 | 15.701 s | Type-C IRQ48，插回 USB |

三段 SPM 26M off 99%、Vcore off 0%，REQ_STA_5/6 都为零。C 一次连续驻留至插线，未见 RTC 周期唤醒。C 的 SPM_SRC_REQ 比 B 多 PMIC_STATE 状态位，与 A 相同，且 A/B 的唤醒源与 C 不同，不能归因 11 mA。各组 Goodix 及 HKC 面板有断电动作日志，未实测对应电源轨。

当前优先验证锁屏提示音/外放路径。系统 lockscreen_sounds_enabled=1。C 解锁 11:44:10.309，随后 SystemUI AudioTrack 及 Speaker 路由启动。C 灭屏 11:44:20.572 前又启动 SystemUI AudioTrack，Audio HAL 11:44:21.627 执行 speaker off，近邻 11:44:21.677 SPM suspend start。内核 50.741 停止 DL2，50.754 AFE runtime suspend，50.757 PM entry。B 亮灭屏窗口未见同样的 DL2 启动。支持检查提示音退出后功放芯片状态，尚无功放导致电流差的因果证据。接回后 2-002d/2-0014 已绑定，两颗 DAPM DAC Off，acm-dvdd18 及 acm-pvdd 仍有 regulator 使用者。插线后快照不能用于推断此前驻留期间实际器件状态。SDK 里的 acm8625p_dac_event 写 HIZ，板级 DVDD/PVDD 与各自 PDN 路径分开。ASoC suspend 会 flush delayed work，不能单凭默认 pmdown_time=5000 归因。

下一最小对照为仅关闭屏幕锁定提示音，冷启动重复 C，测 15 秒和 60 秒并插回回捞，验证 SystemUI 提示音/DL2 事件是否消失、电流是否回到 A/B。若证实音频有关，优先检查 ACM8625/8628 进入 HIZ 的时序以及 acm-pvdd（GPIO12）电流，区分内部工作状态与供电 rail。若不变则保留电流差并下调音频优先级。仅更新案例与证据，未改 SDK、设备设置或 Skill。


## 用户反馈：关闭锁屏提示音后复测 C

用户回报灭屏后 15 秒和 60 秒均为 25.56 mA。按前一轮实验约定，对应关闭锁屏提示音后拔线复测 C。相比打开提示音的 C（25.63 mA）仅低 0.07 mA，相比 B（14.63 mA）仍高 10.93 mA。报告的两个采样点未见回落，提示音本身作为主因的优先级下调。音频供电的其他来源、解锁后资源状态均仍待确认。

本次 ADB 枚举为空，未独立回读设置、运行版本或核对本轮 60 秒窗口的内核驻留。上轮打开提示音时 C 组 15.701 秒连续驻留仅对应上轮；不能外推本轮。下一最小动作是保持黑屏插回 USB，读取当前开机日志和设置，核对实际关闭状态、SystemUI AudioTrack/DL2 是否消失、PM entry/exit 与 SPM 驻留，再决定查反复唤醒还是休眠中的外设电源域及平台资源。仅更新案例，未改 SDK、设备配置或 Skill。

## 25.56 mA 复测的 ADB 回捞与判断修订

回读设备为相同 fingerprint 的 P2，system 16/API36、vendor 14/API34、kernel 6.1.145-android14-11-gde1f86d44945，boot_id 0da582a7-cb88-4c5e-8692-edf4862c9e21。该次开机 11:49:20.015 keyguard 隐藏，11:49:30.029 灭屏。单调 44.315 触控断电，44.423 背光关闭，44.605 面板电源 GPIO 关闭，45.386 PM s2idle entry；SPM 驻留 140.889 秒，IRQ48 Type-C 唤醒，45.838 退出，后续 USB CONFIGURED。具备覆盖 15 秒、60 秒两采样点的连续驻留，无窗内反复唤醒。26M off 99%、Vcore off 0%，REQ_STA_5/6=0，与上次 A/B/C 有效驻留口径一致。REQ_STA_8=0x005a5a5a 是唤醒读到的 MCUSYS APSRC/DDREN/EMI 请求位，上轮低电流 A 也有非零请求，暂无与高电流唯一对应关系。

关键修订：插回后 Android system lockscreen_sounds_enabled 当前为 1。更直接的是测试当时 11:49:20.027 和 11:49:29.824 两次 SystemUI AudioTrack start 均打开 Speaker 路径，相应 DL2 两次启动；11:49:31.093 speaker off，单调 45.380 AFE runtime suspend 后进入系统 PM。现有实验确认高电流和连续驻留，未形成无提示音/无对应外放活动的干净对照。撤销上一节对提示音降优先级的暂定判断。下轮先明确回读锁屏声音为 0，重启后再次回读，再拔线复测 C，随后回捞并验证两处 SystemUI 轨迹是否消失。此轮未更改设置或 SDK，未修改 Skill。

## 用户反馈：提示音关闭对照达到基线

承接上一轮要求的关闭锁屏提示音后 C 组复测，用户报告灭屏后 15 秒与 60 秒均为 14.67 mA。与 A 14.69 mA、B 14.63 mA 相差 -0.02/+0.04 mA。相对已回捞提示音开启、确有 SystemUI 外放事件的 25.56 mA 降低 10.89 mA。按用户反馈，关闭提示音能使本轮电流回到基线，锁屏/解锁音频播放为有区分力的触发线索，仍需回读确认低电流轮设置为 0、无对应 SystemUI/DL2 启动及低功耗驻留。ADB 当前无设备，未验证这轮版本、设置或日志。

修复验证方向：保持提示音开启，用测流与功放供电状态同步确认 SystemUI → Audio HAL → DL2/I2SOUT0 → ACM8625/8628 关停路径。关注 PCM 停流与芯片 HIZ/PDN、共享 DVDD/PVDD 的时序和 HDMI 输入音频依赖，暂不能指定哪颗芯片或哪一路电源。关闭提示音为用户实测规避，未作源码修复。仅更新案例，未修改配置或 Skill。

## 14.67 mA 低电流对照已用 ADB 核对

同一 ADB 设备、同 fingerprint，system Android 16/API36、vendor Android 14/API34、kernel 6.1.145-android14-11-gde1f86d44945。低电流轮 boot_id 2a2ff949-c7d6-4768-b31e-09bbcba164df，回读 user 0 的 lockscreen_sounds_enabled=0。Android 时间 11:59:25.745 Launcher 恢复，25.855 keyguard 隐藏，30.393 灭屏。该启动留存日志未见 SystemUI 音轨 start 或扬声器 On/Off，内核未见 DL2 trigger。当前源码 KeyguardViewMediator.java:2987–2994 也核实锁屏/解锁声音经同一个设置控制。

内核 26.644 触控断电，26.756 背光关闭，26.942 面板电源 GPIO 拉低，26.952 进入 s2idle；SPM 驻留 93.783 秒，IRQ48 Type-C 唤醒，27.502 PM exit，随后 USB CONFIGURED。15 秒和 60 秒的 14.67 mA 读数均落在该持续驻留内。对照设置为 1 的上一轮有两次 SystemUI 播放、DL2 和扬声器 On，SPM 驻留 140.889 秒，两时点均 25.56 mA。开关差 10.89 mA，两组 26M off 99%、Vcore off 0%。SPM 唤醒瞬间的资源状态寄存器存在差异，现有样本不足以归因到具体电源资源。

结论：本设备锁屏/解锁提示音及外放路径是已验证的触发条件，关闭提示音是已验证规避。复测同时控制了上滑进桌面操作，缩小到音频路径。尚未验证 ACM8625/8628 的 HIZ/PDN、共享电源轨电流或驱动回调异常，不能认定具体芯片或固件缺陷。若需保留提示音，首先用只触发一次的本地扬声器短音做独立对照，验证是否只要激活扬声器播放就复现；若复现，再做关停动作与功放电流同步测量并保留 HDMI 输入音频回归。此轮只读采集和案例更新，未改设置、SDK 或 Skill。

## 用户反馈：音乐播放后暂停复现 26.5 mA

用户报告普通音乐播放后暂停，休眠电流 26.5 mA，比无提示音且无上述播放的 14.67 mA 基线高 11.83 mA。ADB 确认仍是同版本同次开机，提示音设置为 0。现有内核日志 1301.491 DL2 启动，1302.625 停流，随后 hw_free、I2SOUT0/APLL2 关停及 AFE runtime suspend，1321.418 后 SPM 驻留 5.673 秒到 Type-C IRQ 唤醒。后面另有 0.820 秒驻留及 USB 枚举。本轮缺电流采样时间，无法严格绑定到这两段中的某一段。未取到相应 AudioTrack 应用日志，播放与暂停操作以用户反馈为准。

普通播放也能触发，定位优先级从锁屏提示音转到两类播放共有的关停路径。ACM8625/8628 驱动触发 STOP、SUSPEND、PAUSE_PUSH 时无寄存器关停动作，DAC PRE_PMD 路径尝试写 HIZ，当前未检查写入返回值或回读。常规停流和板级 PDN/供电控制分离。下一定位点是两个功放在 DAC PRE_PMD 是否执行、HIZ 是否实际写入以及共享 15 V PVDD 支路在高/低电流窗口的差值。保留 HDMI 音频独立路径，未判定具体芯片或电源故障。仅更新案例，未改源码、设置或 Skill。

## ACM8625/8628 关停跟踪

同台 P2、同一 fingerprint/内核。使用独立 tracefs 实例 mt8391_amp_diag 跟踪 I2C 2-0014 与 2-002d 的 regmap 页寄存器和状态寄存器，同时临时打开 snd_soc_acm8625p 的 DSP shutdown 动态日志。没有进行直接 I2C 读写、源码修改、构建或刷机。通过 ADB 操作现有音乐会话短播并暂停。

接线阶段，两颗功放分别在 1556.601616、1556.602657 进入 DAC DSP shutdown 回调，页 0 的 0x04 各写入 0x02（Hi-Z）。寄存器跟踪点位于 _regmap_write 的底层写返回 0 分支，排除该次停流丢失回调或底层写报错。此证据不确认芯片实际静态电流，USB 还接着时也不代表高电流休眠窗口。接线快照的共享 acm-dvdd18 与 acm-pvdd 各有 2 个使能引用。现有驱动 probe 使能供电，常规 DAC PRE_PMD 仅写 Hi-Z，power_down 走设备卸载/关机等路径。供电存在不等于该支路 consumes 额外 11 mA，需要对齐下一轮拔线测流，必要时测 15 V 功放支路和 PDN。

## Hi-Z 写成功后仍为 26.3 mA

用户按追踪试验保持已暂停，拔 USB 后按电源键灭屏，15 秒和 60 秒均 26.3 mA，较 14.67 mA 基线高 11.63 mA。内核 1655.983 进入 s2idle，SPM 连续驻留 102.622 秒，IRQ48 Type-C 唤醒。回捞确认从暂停后 1556.603669 最终状态写入到插回 USB，过滤范围内无后续写入（两功放页寄存器/状态寄存器）。因此该次高电流可以和两颗功放的 DSP shutdown 回调、底层 Hi-Z 写返回成功同时成立，缺少实际内部态与支路电流证据。优先对照从未播放冷启动和播放暂停后的共享 15 V acm-pvdd 支路电流，必要时再量 1.8 V acm-dvdd18 与两颗功放 PDN 状态。若 15 V 变化能解释整机输入功率差，则做有界的功放低功耗状态验证并保留 HDMI 音频依赖；若该支路无明显变化，再沿音频触发后的其他电源域查。无源码修改。已恢复动态日志开关并移除本次隔离跟踪实例。Skill 无修改。

## 原理图测点核对

依据项目 AGENTS.md 所登记的 G520 TV10 原理图（本机 E:/xjh_work_files/work/G520/KK_F3_G520_MT8371_MT6365_MT6319_MT6637X_UMCP_TV10_20260921.pdf）PDF 第 26 页、图纸 73_SPK。U7303 为 ACM8625S 全频，U7304 为 ACM8628 低音，PVDD 同网。可先以板上 GND 为参考，测功放侧 PVDD 去耦 CM7304 正端（以实板丝印、装配及连通为准），以及上游 Q7366/L7302 后 AP_VDD 上的 C7304 非地端。CM7304 与 C7304 是不同位号。U7302 VOUT 标 PVDD，VIN 取自 AP_VDD，U7302 标有 /NC，故需实测电压与装配，不把 DTS acm-pvdd 标称 15 V 当作图纸或实板实测值。R7332/R7333/R7334 所示连接不能直接当作 PVDD 串联测流点。

最小操作为提示音关闭，拔 USB 冷开机不播放休眠与短播暂停再灭屏，两组记录整机输入电压/电流与 PVDD、AP_VDD 的对地电压。若两组电压均存在且近似，下一步由硬件在 PVDD 独立供电支路经板图确认测流点，比较分支功率差，不用并接电流档。若 PVDD 分支不能解释差值，再查 AP_DVDD18 与两颗功放 PDN 及其他音频域。当前只完成图纸核对，没有测板、改源码或更新正式 Skill。

## 用户反馈：两组电压基本相同

用户反馈按前述对照测试，两组电压基本一样，未提供各点具体电压或量表分辨率。该结果未证实功放支路电流是否相等。下一条最小验证为以同一万用表直流 mV 档测 Q7366 后至 AP_VDD 之间 L7302 两端的直流压降，保持表笔方向和供电条件一致，同时记录整机输入电流，确认 14.67/26.3 mA 两状态确实复现。此为利用串联电感绕组 DCR 的无拆件筛查，需确认实装位号、装配选项和测量分辨率；压降不变且低于仪器有效分辨能力时仍不能排除，必要时由硬件在已确认串联支路接电流表或分流器。未执行此步、未修改源码或正式 Skill。

## 用户反馈：L7302 串联压降差 1.1 mV

冷开机未播放休眠时 L7302 两端读数 0 mV，播放后暂停休眠为 1.1 mV，未提供仪表分辨率、实装绕组直流电阻、同轮精确整机电流或输入电压。结合前次 AP_VDD/PVDD 两组电压基本相同，以及图纸 Q7366→L7302→AP_VDD，该差值支持播放后上游功放供电支路的直流电流增加；0 mV 仅表示表的读数，未证明基线为零。不能直接换算为此前整机侧 11.63 mA，也不能区分两颗功放和上游供电器件各自贡献。

下一步记录 U7303 (ACM8625S) 和 U7304 (ACM8628) 各自 12 脚 PDN 在两稳定休眠状态的对地电压，同时复核 L7302 压降和整机电流。优先用信号同网的可接触焊盘，U7303 图示 R7317 接 PDN 的一端，U7304 图示 R7330 接 PDN 的一端，核对实板与图纸一致。保持只读测量，后续若试验单颗 PDN 控制，先核对原理图复用信号与实际设备树/引脚归属及 HDMI 音频路径。此次未改源码、配置或正式 Skill。

## 用户反馈：两颗功放 PDN 两组均为高电平

U7303 / R7317 PDN 侧、U7304 / R7330 PDN 侧均为冷开机未播放 1.847 V、播放暂停 1.848 V。稳态差 1 mV，均约 1.85 V。两组稳态 PDN 电平相同，不能据此解释 AP_VDD 支路压降差或排除过程中的短脉冲。结合已确认 Hi-Z 写返回成功，待验证的是芯片输出高阻后的内部低功耗状态以及上游支路的实际电流贡献。

源码核对：acm8625p.dtsi 对应 2-002d GPIO107、2-0014 GPIO80，高电平 enable，两者声明 HDMI 音频 keepalive；SoC pinmux 的 GPIO107 复用 I2SOUT0_MCK，GPIO80 复用 SPIM2_MI，分别呼应图纸信号。acm8625p.c 将 REG_DEVICE_STATE 的 Hi-Z(0x02) 与 Deep Sleep(0x00) 分开定义，常规停流的 PRE_PMD 写 Hi-Z，probe 设置 enable=1。不能从源码定义直接保证 Deep Sleep 写入与两款芯片当前 DSP/HDMI 路径兼容。下一步有 ADB 时先核对实机 GPIO owner/pinmux 与 HDMI 音频 DAPM 状态；若符合，再以驱动内单颗、可回退的低功耗诊断做对照，比较整机电流和 L7302 压降，并验证暂停后恢复播放。ADB 当前无设备，本轮只读查源码、更新案例，未写 GPIO、寄存器、SDK 或 Skill。

## 设备 GPIO 归属和 HDMI 活动核对

ADB 确认相同 fingerprint，system 16/API36、vendor API34、kernel 6.1.145-android14-11-gde1f86d44945，本次 boot_id 1f5f74cf-d288-4d87-a3b5-868e310efe39，提示音仍关闭。实际 pinmux 为 GPIO80 func0 归 2-0014，GPIO107 func0 归 2-002d，分别映射 Linux GPIO381/408，consumer enable、out hi。均由 acm8625p 驱动持有，与实测 PDN 高电平相符。两颗 DAC、Playback、HDMI IN 的 DAPM widget 均 Off，Media session Paused。两共享 regulator 各有 2 个 enable 引用；其 nominal 电压和 GPIO debug 输出不作为板级实测电压。以上为插线后的瞬时状态，不能代表全部休眠过程。

当前两个 regmap registers 节点均为只读，驱动没有运行时参数目录。单颗实验需要驱动拥有的诊断路径，以当前 Hi-Z 为基线，在对应 DAC PRE_PMD 中加入默认关闭且按芯片选取的 Deep Sleep 对照，保留 HDMI keepalive 行为，核对写入/恢复和下一次播放；若验证目标需要物理 PDN 关断，须在受控路径配套重新上电与 DSP 初始化。不得将 Hi-Z/Deep Sleep 和硬拉 PDN 混为一个试验变量。未操作 GPIO、改源码、构建或刷机，Skill 未修改。

## 单颗功放 Deep Sleep 诊断补丁

源码修改仅 u-V7/kernel/kernel_device_modules-6.1/sound/soc/codecs/acm8625p/acm8625p.c。新增 root 可写 module parameter deep_sleep_addr，0 默认使用 Hi-Z，0x2d 专选 U7303 ACM8625S，0x14 专选 U7304 ACM8628。参数仅在 DAC PRE_PMD 回调中生效，受原有 codec mutex 和 HDMI inactive 条件约束；使用既有 DSP 重初始化路径恢复播放，未改 GPIO/供电开关、HDMI DAPM 路由或模块安装顺序。选页、模式写返回均检查；诊断成功会记录芯片设备地址日志。变更前目标文件 Git 状态干净，Linux 所属 kernel project git diff --check 与 checkpatch 均通过。Windows 网络共享报告 dubious ownership，改经已授权 Linux SSH 只读检查，未改 Git 配置。

诊断判据：部署后先验证参数默认 0 与 Hi-Z 基线；同一播放停流操作分别选择 0x2d、0x14 并保持相同测量条件，对照 15/60 秒的整机电流、L7302 压降、成功日志和连续驻留；每组恢复播放，需覆盖 HDMI 输入音频与本地播放共存。参数写 0 后，下一次停流恢复基线路径。尚无实机验证。Skill 未改。

### 增量构建与包内核验

Linux 服务器 192.168.10.250，在 /raid0/xiejihua/mt8391/u-V7，以 OUT_DIR=out、vnd_aiot8391p2_64_bsp-userdebug 执行 make vnd_images krn_images -j24。退出码 0，耗时 19:29，日志 /tmp/mt8391-amp-diag-build.T6JNI0.log。构建期间 check_kernel_config.py 的 SCP 配置检查打印 IndexError，构建仍完成，未把该项记为通过。Kleaf dist 与 vendor_dlkm staging 的模块含 deep_sleep_addr 参数。在 out/target/product/aiot8391p2_64_bsp/images/vnd.target_files.zip 和 krn.target_files.zip 内，VENDOR_DLKM/lib/modules/snd-soc-acm8625p.ko 与 staging 的 SHA256 相同，均为 478796c9fbb47d6bfa4f9e429b9f89fc80ffa80c9c6e36472bd30303e076d0e0。未合包或部署，现有设备仍待刷写后验证单颗模式、电流、恢复播放及 HDMI。Skill 未修改。

## 2026-11-23 用户反馈：单颗 Deep Sleep 对照读数

用户报告设备已刷入最新固件，按三组测试记录如下。

| deep_sleep_addr | 整机电流 15 秒 | 整机电流 60 秒 | L7302 压降 |
| --- | ---: | ---: | ---: |
| 0（Hi-Z） | 26.35 mA | 26.23 mA | 1.1 mV |
| 0x2d（U7303） | 26.23 mA | 26.21 mA | 1.1 mV |
| 0x14（U7304） | 26.23 mA | 26.21 mA | 1.1 mV |

Hi-Z 基线复现。两个单颗组选项相对基线均只低 0.12 mA（15 秒）、0.02 mA（60 秒），L7302 三组读数一致，尚未观察到恢复至约 14.67 mA 的基线水平。当前 ADB 列表为空，未确认固件身份/参数、新回调是否对两个设备实际生效、三段驻留、播放恢复或 HDMI 回归。下一步保留当前开机并插回 USB，检查 2-002d/2-0014 的 Diagnostic DAC deep sleep 日志和写入失败信息，关联 PM/SPM 时间线。仅当写入确认后才将结果判为单颗 Deep Sleep 未带来明显降流；现阶段不能排除双颗同时进入更低功耗或其他负载。仅更新案例，未修改源码、设置、工作台条目或 Skill。

## 2026-11-23 ADB 核验与下一轮准备

已确认 /vendor_dlkm/lib/modules/snd-soc-acm8625p.ko SHA256 与诊断包一致（478796c9fbb47d6bfa4f9e429b9f89fc80ffa80c9c6e36472bd30303e076d0e0），诊断 sysfs 参数存在，提示音设置 0。回捞时参数 0。现有 dmesg 内有多段有效 SPM 驻留及 DL2/DL3 停流，未发现任一功放 Diagnostic DAC deep sleep 或关停写失败日志，故不能把用户的三组读数认定为已验证单颗 Deep Sleep 生效。当前无可用 Media button 会话，无法沿用 ADB 的播放键完成定向对照。

已在当前同次开机临时将 U7303 目标设 0x2d，读回 45；打开独立 tracefs 实例 mt8391_amp_diag 过滤两颗功放页/模式寄存器，并启用 DSP shutdown 动态日志。待用户在保持 USB 接入的情况下短播并暂停，核对 U7303 页 0/寄存器 0x04=0x00 和 U7304=0x02，再进行拔线测流。临时设置和跟踪当前保留供续测，完成后恢复 0 并移除跟踪实例。没有源码改动、刷写或正式 Skill 更新。

同次开机 U7303 定向试验：用户完成扬声器播放并暂停。DL3 在 601.423350 停流，U7303（2-002d）在 601.432900 完成页 0 寄存器 0x04=0x00 写入，随后打印 Diagnostic DAC deep sleep。U7304（2-0014）在 601.436847 完成页 0 寄存器 0x04=0x02（Hi-Z）写入。Media session PAUSED。已确认本次 U7303 单颗控制与底层写入，尚未关联本轮拔线电流、芯片内部态、恢复播放和 HDMI。参数 0x2d 与跟踪保留，待保持暂停直接拔 USB 灭屏测 15/60 秒电流及 L7302 后回捞。

### U7303 单颗 Deep Sleep 测流正对照

用户反馈保持上段已确认的暂停状态拔 USB 测量，15 秒与 60 秒整机均 20.04 mA，L7302 压降 0.4 mV。相较同版 Hi-Z 基线 26.35/26.23 mA，分别下降 6.31/6.19 mA，L7302 压降下降 0.7 mV。相比此前无播放/无提示音的 14.67 mA 参考仍高 5.37 mA，剩余负载归属待验证。已证实拔线前 U7303 写 Deep Sleep、U7304 写 Hi-Z；本轮 ADB 暂未重连，尚未取得拔线驻留及期间有无后续功放写入。下一步接回 USB 回捞，再单独选择 U7304（0x14），先验证写入及恢复播放，再测同样的电流与压降。保留临时跟踪及现有参数，未改源码或 Skill。

U7303 20.04 mA 轮已回捞：748.819588 进入 s2idle，SPM 连续驻留 107.906 秒，由 IRQ48 Type-C 唤醒。对应期间保留的功放寄存器跟踪最后仍为 U7303=0x00、U7304=0x02，没有后续模式写入。该组已确认约 6.19 mA（60 秒）整机下降与 0.7 mV L7302 压降下降。为下一组已切 U7304 参数 0x14，回读 20，跟踪保持启用，尚待该组播放暂停写入和测流。

U7304 组参数回读 20（0x14），播放器 PAUSED。最新一次 935.147554 DL3 停流；935.161471 U7303 页 0 状态寄存器写 0x02（Hi-Z），935.163204 U7304 写 0x00（Deep Sleep），随后输出诊断成功日志。U7303 Deep Sleep 轮后已观察到两颗被重新写入 PLAY（927.97 秒）及 DL3 启动；可发声情况仍待用户确认。U7304 拔线测流和休眠驻留待回捞，临时参数及跟踪保留。未改 SDK 或 Skill。

### U7304 单颗 Deep Sleep 测流

用户反馈本轮灭屏后 15 s / 60 s 均为 21.13 mA，L7302 为 0.6 mV。相对 Hi-Z 60 s 基线 26.23 mA 和 1.1 mV，分别下降 5.10 mA 和 0.5 mV；U7303 对照已核验下降 6.19 mA / 0.7 mV。两组均支持不同功放模式会改变支路与整机功耗。当前 ADB 尚未枚举，U7304 的成功写入已在拔线前确认，尚未核对本轮休眠驻留及期间写入。两组降幅之和 11.29 mA 接近基线差 11.56 mA，但共享支路、初始状态及测量误差限制外推，双颗 Deep Sleep 与恢复播放/HDMI 仍须独立回归。待重新接回后先回捞本轮并清理两项临时诊断配置。当前未改源码或正式 Skill。

U7304 21.13 mA / 0.6 mV 组已由 ADB 核验：993.724572 进入 s2idle，SPM 连续驻留 278.775 秒，IRQ48 Type-C 唤醒；过滤跟踪最后为 U7303=0x02、U7304=0x00，无后续模式写入。与 U7303 20.04 mA / 0.4 mV 组互相独立，证实两颗分别进入 Deep Sleep 均能降低暂停后休眠功耗，双颗同时、功放恢复发声与 HDMI 回归仍未测。已读回参数 0，关闭 DSP shutdown 动态日志并移除隔离跟踪实例；参数恢复作用于下次 DAC 关停。未改 SDK、工作台或正式 Skill。

## 2026-11-23 双颗 Deep Sleep 诊断版

在已有单颗诊断补丁基础上，只修改 u-V7/kernel/kernel_device_modules-6.1/sound/soc/codecs/acm8625p/acm8625p.c。新增 deep_sleep_addr=0xff，仅匹配当前 P2 上 0x2d/0x14 两颗功放；0、0x2d、0x14 仍保持原对应行为；每颗保持原 DAC PRE_PMD、HDMI inactive 判定、寄存器返回检查和启动路径。git diff --check 和 checkpatch 通过，未改 DTS/Kconfig/打包配置。

Linux P2 userdebug make vnd_images krn_images -j24 退出 0，耗时 09:00，日志 /tmp/mt8391-amp-both-build.6xukvR.log；SCP 配置检查仍打印 IndexError，该项未记为通过。用既有 b/system target-files 合并到工作区独立目录 out_load_amp_both_20261123，split_build.py 退出 0，日志 /tmp/mt8391-amp-both-pack.KzXDnt.log。已核对两份中间包、合并 target_files、最终 vendor_dlkm.img 的 snd-soc-acm8625p.ko SHA256 均为 4285ef05e4dac09fa5ca450d2f06ed37f21950150b31e278d216428b112f9838；最终模块 modinfo 含 0xff=both；从 super.img 解出 vendor_dlkm_a，并核对其内容前缀与独立 vendor_dlkm.img 字节一致。

尚未刷机。验收：部署后先核对设备模块哈希、参数默认 0，确认锁屏提示音维持关闭；ADB 写 0xff 后回读 255，接线状态短播暂停并用 regmap 跟踪核对两芯片页 0 寄存器 0x04=0x00；保持暂停、拔 USB、灭屏，测 15/60 秒电流与 L7302 压降，插回核对驻留与期间写入。对照已验证 26.23 mA/1.1 mV 及冷机约 14.7 mA。分别验证本地播放和 HDMI 输入音频恢复。结束恢复参数为 0 并清理临时追踪。未更新正式 Skill 或工作台记录。

双颗版已由用户刷入。ADB 在同版 P2（system API36、vendor API34、kernel 6.1.145）确认设备 /vendor_dlkm 模块 SHA256 与新包一致，参数初始 0、提示音设置 0。已临时设 0xff，读回 255，隔离 tracefs 实例已启动，仅记录 2-002d/2-0014 的页和状态寄存器。等待用户短播暂停核验两颗写入，测流以及本地/HDMI 恢复仍未执行。未改源码或 Skill。

双颗模式 0xff（回读 255），播放器 PAUSED。此次 1371.254336 DL3 停流，U7304 在 1371.266221、U7303 在 1371.268767 成功写页 0 / 0x04=0x00，均有 Diagnostic DAC deep sleep。跟踪保留待同轮拔线测流与回捞。尚未执行测流、本地恢复发声和 HDMI 回归；未改源码或 Skill。

### 双颗 Deep Sleep 休眠功耗实机验证

用户反馈 15 秒与 60 秒整机均 14.87 mA，L7302 压降 0 mV。相比 60 秒 Hi-Z 组 26.23 mA，下降 11.36 mA，距此前未播放参考 14.67 mA 为 +0.20 mA。ADB 回捞确认 1455.818741 PM entry，SPM 连续驻留 90.301 秒，IRQ48 Type-C 唤醒。两颗功放最后模式仍为页 0 / 0x04=0x00，过滤跟踪在此区间内未见后续改写。双颗 Deep Sleep 低功耗效果在该次实机对照通过。尝试通过 ADB media_session dispatch 恢复/暂停未产生新播放或寄存器事件；设备仍 Asleep，Media button session 为 null，实机本地播放恢复和 HDMI 回归待完成。保留 0xff 参数和隔离跟踪供后续核验，未改源码或正式 Skill。

双颗 0xff 维持，用户确认唤醒后本地恢复播放可听到声音。ADB 同轮显示 2532.493717 DL3 启动，两颗分别写入页 0 的 PLAY 0x03（U7303 2532.729476、U7304 2532.731770）；再次暂停后 DL3 停流，两颗再写 Deep Sleep 0x00 并打印成功日志。该轮本地播放恢复及再次低功耗切换通过；可听结果为用户反馈，未逐扬声器测量声压。当前播放器已暂停，参数及跟踪保留供 HDMI IN 作为下一音源的测试。HDMI 未测，未改 SDK 或 Skill。

### HDMI 输入音频实机回归

用户确认 HDMI IN 正常出声。ADB 连续跟踪记录 2944.513763 HDMI keepalive on；随后两颗均成功写 PLAY（U7303 2944.878066、U7304 2944.883109）。日志显示 keepalive 区间有一次 DL2 start/stop，未观察到该次停流使两颗进入 Deep Sleep；到 3187.496085/3187.498286 才各写 Deep Sleep，3187.505307 打印 HDMI keepalive off。采集瞬间已退出 HDMI keepalive，两颗 DAPM HDMI IN / DAC 均 Off。结合前次 14.87 mA/0 mV、持续 s2idle 90.3 秒、本地恢复发声和两颗 PLAY 回读跟踪，诊断版双颗策略通过本地与 HDMI 单轮验证，可作为 P2 正式修复依据；默认策略改动、覆盖完整 suspend/resume 与提示音开关及其他板型的验证仍待执行。诊断参数恢复 0，隔离 tracefs 实例已移除。未改 SDK 或正式 Skill。

正式方案准备：在当前 u-V7 MediaTek DTS 目录检索，acm8625p.dtsi 仅由 aiot8391p2_64_bsp.dts 包含。计划通过 P2 两颗 amplifier 节点的显式属性启用停流 Deep Sleep，通用驱动无该属性时维持 Hi-Z。拟撤除临时 deep_sleep_addr 参数，仅在既有 DAC PRE_PMD 且 HDMI 音频未活跃时切换，保持 DSP 启动流程。正式版还未修改、构建或刷写；验收将以提示音开启的原始路径和普通播放两个触发条件为主，核验量测及本地/HDMI 多轮恢复。

## 2026-11-23 正式策略实现与产物核验

修改 u-V7/kernel/kernel_device_modules-6.1/sound/soc/codecs/acm8625p/acm8625p.c 与 arch/arm64/boot/dts/mediatek/aiot8391p2_64_bsp.dts。P2 两节点通过 acme,deep-sleep-on-idle 启用：probe 读取板级属性；DAC PRE_PMD 在 HDMI 音频未活跃时写 Deep Sleep，缺该属性或 HDMI 活跃时仍写 Hi-Z。保留原 DSP 重初始化路径及选页/状态写失败日志，移除全部临时 deep_sleep_addr 逻辑。git diff --check、目标文件 checkpatch 通过。工作树已有 lt6911.c 上电等待改动（reset 后 20→200 ms，探测重试间隔 10–12→50 ms），本任务未编辑，构建采用现有工作树，正式包因此应回归 HDMI。机型 P2、system 16/API36、vendor 14/API34 基线。

Linux P2 userdebug make vnd_images krn_images -j24 构建退出 0，耗时 08:20，日志 /tmp/mt8391-amp-formal-build.U6y9H5.log；SCP 配置检查仍打印 IndexError，该项未记通过。既有 system target-files 合包退出 0，日志 /tmp/mt8391-amp-formal-pack.Uf9QpQ.log，独立输出 out_load_amp_deep_sleep_20261123。最终 vendor_boot.img 中取 base DTB 与发布 dtbo.img 叠加，确认 /soc/i2c@11b20000/amplifier@2d、amplifier@14 兼容匹配且均有布尔属性。最终 vendor_dlkm.img、合并 target-files 内模块 SHA256 均为 787dd055c0a7eef583cd83fe9866481e18a9bf8373c800e4d14222917eb557fd，模块包含新属性字符串且无 deep_sleep_addr；从 super.img 解出的 vendor_dlkm_a 与独立镜像有效字节相同。

未刷写正式版。部署后用 ADB 核对模块哈希、两节点运行态属性与包含 USB 唤醒的驻留日志，默认策略下不需要写参数。验收提示音开启后解锁再休眠和普通播放暂停休眠的 15/60 秒电流与 L7302 压降，验证本地、HDMI 多轮恢复与输入切换。诊断版 14.87 mA / 0 mV 只作参考，正式版实机未验证。未改正式 Skill 或工作台条目。

### 正式版实机功耗验收

用户报告正式版在提示音开启的解锁再休眠、普通音乐暂停再休眠两组，15 秒均为 15.05 mA，60 秒均为 14.98 mA，L7302 均为 0 mV。60 秒比 Hi-Z 高功耗基线 26.23 mA 低 11.25 mA，接近历史 14.63–14.69 mA 冷机/锁屏基线。ADB 确认模块 SHA256 与正式合包一致，运行设备树两颗功放均有 acme,deep-sleep-on-idle，提示音当前设置 1。结合 framework 灭屏事件及 DL2/DL3 时间线，第一组连续 s2idle 88.464 s 至 USB 唤醒；第二组 44.850 s 后 RTC 短暂唤醒，约 0.10 s 后重新 PM entry 并驻留 33.822 s 至 USB 唤醒，15/60 s 均落在对应的低功耗区间。摘录中未见 DAC 关停错误。正式版两场景功耗通过。测试报告尚未核对正式版恢复后实际发声及当前 LT6911 时序下的 HDMI 输入多轮回归，不能用诊断版单轮 HDMI 代替。只读 ADB 取证及案例更新，未改 SDK、设备设置、工作台或正式 Skill。

### 正式版音频回归通过

用户反馈前述正式版唤醒后本地播放、HDMI IN 和切换均正常，轮次未提供。ADB 回捞对应 DL3 多次启停（示例 918.073595/1014.589574 和 1025.114556/1092.871959）以及 HDMI keepalive 1144.462331 开启、1195.631163 关闭。发声与操作通过以用户反馈为准，日志验证路由及播放事件。结合已确认正式模块、两颗 DTS 属性生效、两种场景 15.05/14.98 mA 与 L7302 0 mV，本问题在当前 G520/P2 正式版实机通过。测试轮数及跨板型未声明；未改 SDK、工作台条目或正式 Skill。

本地 Git 已提交：kernel 仓库 g520 分支，81cf9322e12f5da272a51ab551b44df913738794（修复 G520 功放停流后的休眠功耗）。仅含 acm8625p.c 与 aiot8391p2_64_bsp.dts，已有 lt6911.c 改动保留未提交，未推送。工作台 G520 ISSUE-0032 已完成。
