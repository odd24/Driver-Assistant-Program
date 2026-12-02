# MT8391 P2 深度休眠受 charger 初始化失败阻塞

- project_id：mt8391-main；分析日期：2026-11-04。
- 状态：串口日志与当前源码交叉分析；尚未修复或实机复验。
- 源码：Y:/mt8391；split build，system b/ Android16/API36，vendor u-V7 Android14/API34，kernel ACK/GKI6.1.145（工作区规则）。本次日志无 fingerprint、uname、版本信息，未证明运行镜像与当前源码一致；未以历史设备身份替代本次确认。
- 原始证据：E:/Users/Administrator/Documents/NetSarang Computer/8/Xshell/Logs/MTK-COM20_2026-11-04_10_14_49.log；503896 bytes；SHA256 17296285AC191D8D39E5AEBE09D33DF02665A06E570D463EEAAC802282817CDE。主机记录10:14:53至10:17:40；设备时钟另显9月13日，应采用kernel单调时间串联。

## 事实与时间线

1. kernel 1102.570106至1266.410168，33条 Pending Wakeup Sources 全含 charger suspend wakelock；10条还含5-004e。
2. 1107.554437至1107.558154，Goodix在显示灭屏notifier中执行Suspend并arm irq112；不能等同系统PM suspend成功。
3. 1107.742939，disp_crtc0_wakelock已释放，之后采样不再列出该锁。
4. 1149.929425/1211.369388（日志653/1127行）charger_init_algo报can't find primary charger，随后holding to init charger；间隔61.439963秒。
5. 未发现PM: suspend entry/exit或系统suspend成功证据。SPM周期打印mcusys was not off/计数未更新，其来源是cpuidle logger，不能把每条当一次系统suspend失败或唤醒。
6. bluetooth-1-1、fuelgauged各启动34次并反复exit status0，约5秒周期；LBS AIDL接口找不到168次，约1秒周期。它们构成后台活动，日志未证明其为持续charger锁的直接来源。

## 源码解释与推断

- drivers/power/supply/mtk_charger.c：134行_wake_up_charger持锁并唤醒线程；2534行get_charger_by_name("primary_chg")失败则返回false；3012至3030行在初始化失败时先10秒、后60秒循环；3085行正常处理尾部才__pm_relax。因此线程进入该失败循环时可长期保留已获取的charger锁。首次触发_wake_up_charger的具体事件不在这段日志中。
- 同文件215行识别disable-charger，但3071行才判断是否运行充电算法；probe仍创建线程，初始化等待在此前。因此disable-charger不等同禁用charger manager或免除primary_chg依赖。
- P2 overlay aiot8391p2_64_bsp.dts 180行保留charger并设置disable-charger；1067行包含aiot8391p2_64_bsp_typec_husb311.dtsi。后者禁用mt6375，并使用i2c5/tcpc@4e HUSB311及no-charger extcon路径。
- 高置信推断：无MT6375充电器配置与仍运行的charger manager不匹配，触发primary_chg初始化无限等待及唤醒锁无法走到释放路径，是本段日志最明确的整机suspend阻塞线索。
- 5-004e在当前源码对应HUSB311 Type-C，间歇出现；实际设备driver/name及IRQ增量未核对，不能认定IRQ风暴或第二主因。

## 下一步最小验证与修复方向（尚未执行）

1. 只读确认设备：getprop system/vendor release/sdk/fingerprint，uname -a；读取/sys/bus/i2c/devices/5-004e/name与driver链接，实际/proc/device-tree/charger及MT6375状态；确认基线匹配。
2. 对比灭屏前后/sys/kernel/debug/wakeup_sources中charger锁active_since、total_time增量；读取/sys/power/suspend_stats与dumpsys power、dumpsys suspend_control（依实际服务名），确认autosuspend条件。
3. 若确为无电池/无充电器P2设计，核对charger power_supply、battery/health、Type-C/extcon和HAL依赖后，让禁用充电路径不再等待不存在的primary_chg；可评估禁用无用manager或实现明确无充电器模式，不直接强制释放所有wakelock。
4. 若硬件应有充电器，查恢复MT6375/实际充电芯片的probe、模块安装加载及primary_chg注册，不能靠加延时掩盖。
5. 修复后按集成影响执行vnd_images krn_images、核对最终base+overlay设备树与镜像；实机确认锁解除、suspend成功计数增加及停留时间，再评估HUSB311和后台重启活动。涉及system/vendor服务配置另行核对Android16 system与Android14 vendor接口。

## 实际执行及边界

完成日志检索计数、当前源码只读核对、adb devices -l查询（无设备）。未查询任何实机sysfs，未修改SDK、未构建、未刷写、未测电流。持续持锁是采样事实；采样间是否曾短暂释放、系统是否有其他阻塞源尚未验证。

## 可复用方法与Skill状态

经验：把显示notifier灭屏与整机PM阶段区分；追踪wakelock获取/失败重试/释放的完整控制流；disable-charger属性需核对语义，不能默认会停用manager；把Type-C无充电器改动与遗留charger消费者一起核对。
本次更新案例，不新建或晋级Skill；方法仍限当前MT8391源码分析，未有修复或跨平台实机验证。

## 2026-11-04 用户补充与解决建议

用户明确确认：设备没有充电IC，充电由外部电源管理模组处理。这确认了primary_chg缺失是硬件设计事实，不应恢复不存在的MT6375。外部管理充电不等同设备无电池；外部模组是否提供电量/状态接口仍未知。

进一步只读检查：extcon-mtk-usb.c 702行在mediatek,no-charger存在时跳过charger power_supply初始化，随后仍初始化TCPC；P2现有HUSB311配置已设置此属性。当前HUSB311 Type-C路径不需要通过恢复MT6375来维持ADB/OTG。mtk_battery.c存在mtk-master-charger消费者，主要在CONFIG_BATTERY_FORCE_AICR条件分支中有缺失检查；battery/health输出仍需实机验证，不能宣称完全无影响。

建议的第一阶段最小修复：在P2产品overlay的&charger中增加status = "disabled"，保留HUSB311、extcon no-charger、USB role及VBUS regulator配置；不改共用charger驱动、不全局关闭共享充电框架Kconfig，也不同时停用battery/health。该方案使此板charger节点不创建platform device，从源头避免probe/线程/charger锁；不依赖运行时unbind（当前remove为空，线程未停止）。源码补丁与构建尚未执行，本次提供方案。

验证要求：最终合并DT里charger status为disabled、MT6375仍disabled、HUSB311仍okay；重启后无charger初始化重试、charger锁不再活跃，系统suspend成功并有有效停留时间；Type-C/ADB/OTG/VBUS、health电量/供电状态回归。外部模组若需向Android上报电量、充电状态，应通过其真实接口接入power_supply/health，不伪装primary_chg驱动解决当前阻塞。

Git只读检查遇网络盘dubious ownership后，使用一次性-c safe.directory精确指定//192.168.10.250/xiejihua/mt8391/u-V7/kernel继续status读取，未更改全局Git配置；P2 DTS原已存在未提交修改，本轮未编辑SDK。

## 2026-11-04 已实施P2源码修改

用户授权执行修改方案。已在kernel_device_modules-6.1/arch/arm64/boot/dts/mediatek/aiot8391p2_64_bsp.dts的&charger节点新增status = "disabled"（181行），保留disable-charger与charger-configuration。未修改其他SDK源码；既有HUSB311/Type-C/extcon/VBUS配置保持原状。

实际验证：所属u-V7/kernel project的git diff显示本次内容差异仅新增一行；目标文件git diff --check通过；未执行编译或实机测试，未生成新DTBO/镜像。修改前文件已显示100755到100644的mode差异，本轮未改变该既有状态。网络盘Git使用一次性safe.directory只读检查，未改全局配置。

回退：仅移除本次&charger内新增的status行，不回退目标文件其他既有变更。后续仍需Linux构建vnd_images krn_images、最终base/overlay合并状态核对以及设备suspend/Type-C/health回归；尚不能宣称深睡已修复。Skill维持案例状态，未晋级。

## 2026-11-04 刷机后反馈：充电锁消失，冻结阶段被HUSB311打断

用户报告已修改刷机，仍无法深睡。新证据为E:/Users/Administrator/Documents/NetSarang Computer/8/Xshell/Logs/MTK-COM20_2026-11-04_11_23_04.log，135816字节，SHA256 E9DB0227EC6017E61ED72475226ABD2F85B3505C218236F9B200DCD93D7D37FA；主机时间11:23:07至11:23:54，kernel约169.866至218.073秒。未提供fingerprint或uname，仍未精确绑定部署镜像与源码。

事实：新日志未见charger suspend wakelock或primary charger初始化失败；仅能说明此观察窗口原阻塞已消失，不能单凭日志证明最终DT身份。195.468723开始s2idle，195.507201开始冻结用户进程，195.510564打印Pending Wakeup Sources: 5-004e，195.511275在0.003秒后冻结中止；195.561289退出。本次完整尝试总约92.566毫秒，未进入正常device suspend/noirq与低功耗驻留。日志开头另一次suspend exit无前文，不能判断其结果。

当前源码将5-004e映射到HUSB311。tcpc_rt1711h.c:489起为threaded IRQ，495行pm_stay_awake(chip->dev)，循环调用tcpci_alert直到-ENODATA，501行pm_relax。因新日志多次Last active且仅部分采样Pending，不宜称为永久泄漏或已证实IRQ风暴；须检查IRQ次数、alert类型、I2C错误、INT/GPIO7电平及CC/VBUS状态。Last active仅为最近活动历史，不等于当前持锁。

195.521503另打印Resume caused by misconfigured IRQ 354 scp_mboxdev。common kernel kernel/irq/chip.c:irq_may_run在no_suspend_depth非零且IRQ被设置为wakeup时记录该异常。此提示应独立核对IRQF_NO_SUSPEND与enable_irq_wake组合，不能将其当作已证实的本次冻结中止唯一原因，也不能盲目关闭SCP/唤醒中断。

下一最小动作：在独立供电、保留串口条件下，拔掉Type-C数据线后灭屏对照（不能拔断唯一供电）；若成功则优先查连接状态下HUSB311事件。两次串口只读采样间隔5至10秒：/sys/kernel/debug/wakeup_sources、/proc/interrupts（type_c_port0/scp_mboxdev）、/sys/bus/i2c/devices/5-004e/name及driver链接、/sys/power/suspend_stats、/sys/power/mem_sleep。必要时增加受控的HUSB311 alert/错误/处理时长诊断，先锁定持续触发类型再改行为。不可只删DTS wakeup-source，驱动init_alert仍device_init_wakeup(true)；不可移除pm_stay_awake掩盖事件。

实际执行：新日志与本地IRQ源码只读核对；adb devices -l仍无设备。没有新SDK修改、构建、刷机或实机实验。bluetooth/fuelgauged反复退出与LBS请求缺失仍存在。状态更新为首个阻塞消除、下一个阻塞定位至HUSB311唤醒活动，底层触发原因待验证；Skill未晋级。

## 2026-11-04 无Type-C外设对照日志

用户明确本次设备未接Type-C外设。证据：MTK-COM20_2026-11-04_11_29_40.log，完整位置仍在E:/Users/Administrator/Documents/NetSarang Computer/8/Xshell/Logs/；85816字节；SHA256 F1FEB35F09A1B8A950DE41727F49CA67BD46855CC198EED829A8365304DE0D4C；主机11:29:42至11:30:10，kernel564.673至593.131，灭屏566.295。该反馈不自动等同已确认Type-C VBUS/CC物理电平或外部电源模组连接状态。

事实：566.519475显示锁释放；6次SPM采样中2次Pending Wakeup Sources: 5-004e（577.770944/588.010918），4次Last active Wakeup Source: 5-004e。本窗口没有PM: suspend entry、冻结中止、scp_mboxdev异常日志。因此不能将上份日志的冻结失败直接重复套用为本份实际执行结果，也不能只凭28秒窗口认定autosuspend永远未发起。无充电锁/primary_chg重试。蓝牙/fuelgauged重启与LBS缺失循环仍存在。

推断更新：HUSB311活动无需外接Type-C外设即可出现，外设连接不是必要条件。未接外设不意味着TCPC无IRQ，CC/DRP/低功耗/电源状态均可能生成事件；具体触发类型尚无alert寄存器/IRQ增量证据。不能认定GPIO7悬空、芯片错误或IRQ风暴。driver IRQ中pm_stay_awake至pm_relax的循环以tcpci_alert返回-ENODATA退出，读取失败返回其他负值时仍循环，这是潜在持锁放大路径，当前日志未观察到I2C错误，不能定为已发生原因。

下一诊断：在串口采集5至10秒间隔wakeup_sources全表和/proc/interrupts的type_c_port0/scp_mboxdev计数，观察5-004e的event_count/active_count/total_time及IRQ增量；采集dumpsys power、dumpsys suspend_control（若服务存在）和suspend_stats确定此次未见系统PM entry的上层原因。若需要诊断补丁，在真实alert读取位置记录限频alert/mask/CC/POWER状态、IRQ进入/退出耗时与错误码；避免直接i2cget读取/写寄存器造成状态干扰，不移除wakelock、不硬屏蔽TCPC IRQ、不猜改角色。尚未实施新补丁/构建/设备测试。Skill维持案例状态。

## 2026-11-04 串口采样确认HUSB311高累计IRQ与短时反复持锁

证据：E:/Users/Administrator/Documents/NetSarang Computer/8/Xshell/Logs/MTK-COM20_2026-11-04_11_32_31.log；44858字节；SHA256 DB8AE255B7957C00C10182584283DB8242650F6C2E7B0BFB1A4F628C6CF145BD。仅一份wakeup_sources与interrupts快照，两个命令并非同一时间点；不能直接计算当下IRQ速率或用两者差额判定丢事件。

观测：5-004e active_count/event_count均57227，wakeup_count95，active_since0，total_time165305毫秒，max_time33毫秒，last_change743772毫秒。IRQ48，mtk-eint硬件线7，Level，type_c_port0-IRQ累计57507；SCP IRQ353=129、354=72，其余两条0。type_c_port0逻辑锁计数0，不等于I2C设备5-004e无活动。充电锁条目已无。

判断：HUSB311具有大量短时重复激活，非单次永久未释放（截至该快照max33ms、active_since0）。累计平均单次持锁165305/57227约2.89ms。不能把wakeup_count95称为95次成功深睡后唤醒，也不能用单快照声称实时中断频率。结合此前未接外设时仍Pending与冻结失败，可优先定位CC/VBUS/低功耗/vendor alert及INT/GPIO7；底层原因仍未确定。

Framework快照（约774秒）mWakefulness=Asleep、mUseAutoSuspend=true、mHalAutoSuspendModeEnabled=true、mWakeLockSummary=0、Wake Locks size0、五个Suspend Blocker ref count均0、display/wakelock blocker均false。说明采样时PowerManager未阻塞自动休眠，不排除native suspend service其他客户端，未拿到suspend_control dump。mBatteryLevel0/mIsPoweredtrue/mPlugType0需作为外部供电/health单独跟进，不能当本次IRQ原因。

采样遗漏纠正：/sys/power/suspend_stats是目录，先前要求cat目录不适用本机；用户读取failed_suspend_late=0、last_failed_dev空，不能据此认定无freeze失败。后续应带文件名读取success/fail/failed_freeze/failed_prepare/last_failed_errno/last_failed_step。

下一步：优先在真实alert读取路径加限频诊断（alert/mask、读错误、IRQ处理循环次数/耗时），保持原有ACK与唤醒行为，锁定触发bit；用10秒间隔IRQ与wakeup计数差确认当前频率，必要时实测GPIO7/CC/VBUS。未实施新SDK修改/编译/刷机。Skill状态仍为案例，暂无修复实机通过结论。

## 2026-11-04 用户提供suspend_stats完整关键计数

原始反馈（聊天串口文本）：success=0，fail=22，failed_freeze=22，failed_prepare=0，last_failed_errno=-16，last_failed_step=freeze。状态为用户提供的设备读取结果；未额外取得fingerprint/启动身份或采样时间，不据此假定其他运行周期状态。

事实：本次内核计数内22次失败均归入freeze，成功0，最后错误-EBUSY。结合先前195.510564 Pending Wakeup Sources: 5-004e与195.511275冻结中止，以及无外设条件下HUSB311大量短时IRQ/持锁，HUSB311唤醒活动为已观察到的冻结中止直接原因。不能断言22次全部同一源，因为缺少每次失败日志。-EBUSY本身不能区分唤醒事件与任务冻结不完成；具体已记录尝试可由Pending日志区分。

阶段判断：当前失败在用户/任务冻结阶段，尚未进入正常device suspend/late/noirq与SoC低功耗驻留；failed_prepare=0指PM统计prepare类别，不能推导所有驱动prepare回调已执行。暂不以USB host GPIO86断电、DRAM自刷新或电源域关断修复当前freeze失败。

下一工程动作：在HUSB311实际alert读取与threaded IRQ处理路径加入限频诊断，记录原有读取结果中的alert/mask、错误返回、循环次数与耗时，必要时读取CC/VBUS状态；保留清中断与唤醒保护行为，不通过删除wakelock或无限重试掩盖。此反馈未授权或实施新SDK改动/构建/刷机。案例更新，Skill仍未晋级实机修复验证状态。

## 2026-11-04 已实施HUSB311诊断代码

用户授权按建议修改代码验证。新增诊断仅在kernel_device_modules-6.1/drivers/misc/mediatek/typec/tcpc/tcpc_rt1711h.c，内容52行新增、2行替换。HUSB311-DIAG前缀；仅is_husb311时输出。IRQ线程累计次数、tcpci_alert调用次数、非ENODATA错误次数、单次循环数/耗时/最大耗时；既有alert读取成功后限频输出raw alert/mask与pending位，读失败报告返回码。各类别独立5秒burst1限频，抑制框架可能附加suppressed计数。限频为诊断采样，不能保证输出每一种稀有alert。

保持既有pm_stay_awake/pm_relax、IRQ触发/清除、循环退出条件与USB角色不变，不增加I2C事务，不新增延时或线程；私有计数仅在线程化ONESHOT IRQ中写入。不会诊断性改变正常充电或Type-C策略；日志仍有运行开销，属临时定位补丁。无告警时不添加定时唤醒。

验证：本地git diff --check通过；SSH BatchMode读取确认服务器路径/raid0/xiejihua/mt8391/u-V7/kernel的共享源码，运行git diff管道至../kernel-6.1/scripts/checkpatch.pl --no-tree -，实际0 errors/0 warnings、103 lines checked。已核对Makefile CONFIG_TCPC_RT1711H、Kleaf mgk_64_k61.bzl及P2 ko_order：模块tcpc_rt1711h.ko位于ramdisk。未新增/移动模块，未改模块加载顺序。

未执行编译、刷机或实机复验；现无新镜像产物，不能把checkpatch当编译通过。后续Linux使用vnd_images krn_images集成构建，产物u-V7/out/target/product/aiot8391p2_64_bsp/images/；部署必须包含ramdisk中的新模块，不可只替换vendor_dlkm。部署后在无Type-C外设下保留串口记录至少60秒（含灭屏前后），定位HUSB311-DIAG，配合success/fail/failed_freeze。回退仅移除此轮诊断增量，保留已实施的P2 charger disabled及其他既有修改。Skill仍为案例状态。

## 2026-11-04 HUSB311诊断镜像日志：CC alert约93Hz

新证据E:/Users/Administrator/Documents/NetSarang Computer/8/Xshell/Logs/MTK-COM20_2026-11-04_13_23_29.log，964086字节，SHA256 BD7C6D75C137B4E09819EDBC87E97242B0619F169C63EDBF09212FF100E001A8；主机结束13:28:53。实际出现HUSB311-DIAG，证明至少诊断逻辑已运行；仍没有fingerprint/精确模块hash，不宣称运行产物与工作区完整一致。本次用户未重新声明接线，沿用前次无外设测试背景但本次物理条件未独立确认。

64条IRQ汇总：291.732513秒total4134/calls10364至607.306176秒total33615/calls88328，315.573663秒内增加29481次IRQ，均值93.4203Hz。所有汇总errors=0，max_us34925；采样loops2至4，duration约1.3至5.7ms。64条限频alert样本均alert000001、mask03067f、pending000001。tcpci_alert.c handler table bit0为CC changed。因此当前高频活动明确涉及CC状态变化alert，不是已观察到的I2C错误重试或单次IRQ永久持锁。限频抽样不排除未采到的其他bit。

窗口内6次PM suspend entry（303.449915/354.754082/414.863075/474.964763/535.082068/595.185122），均于冻结用户进程3至6ms后中止；其中2次打印Pending 5-004e，4次Last active 5-004e，每次另有misconfigured IRQ354 scp_mboxdev。区分：Last active仅历史信息，不能单独判定该次唯一原因；但高频CC IRQ及Pending直接支持其为首要干扰源，SCP异常仍保留独立待查。日志未见成功低功耗驻留。

下一最小诊断升级：在既有get_cc读取处记录原始CC_STATUS/ROLE_CTRL、解码CC1/CC2及DRP_TOGGLING分支，在set_cc记录pull/角色命令与返回码（均限频、优先累计变化计数以免漏掉稀有状态）；若已有可用TCPC调试缓冲，先读取。现有alert补丁本身未读取CC/ROLE，不能据000001区分真实电气抖动、DRP/toggling相关事件或反复写ROLE_CTRL。必要时示波器检查GPIO7、CC1/CC2、控制器电源；不在没有CC证据时改固定Sink角色、屏蔽CC bit或移除锁。新增诊断应保持既有硬件事务与语义，无法靠原读取覆盖的状态需明确测量开销。

本轮仅日志解析和源码只读核对，无新SDK修改/构建/刷机。公共案例更新，Skill未晋级；本平台诊断方法已取得有效alert定位证据，尚无修复通过结论。

## 2026-11-04 已追加CC/角色诊断

用户授权按建议改代码。仍只改tcpc_rt1711h.c，保留先前IRQ/alert诊断。在get_cc原有读取完成后输出HUSB311-DIAG CC：status/role_ctrl（十进制原始寄存器值或负错误码）、解码cc1/cc2、累计成功CC_STATUS读取数reads、相邻读取的原始status变化次数changes、DRP_TOGGLING命中次数toggling。DRP early return保持原样，不增加ROLE_CTRL读取，以role_ctrl=-1表示未读取；status读取失败时其余未知值同样-1，ROLE_CTRL读取失败时保留真实负返回。changes是软件采样变化次数，不是电气边沿数，限频不能捕获全部状态序列。

在set_cc所有原返回路径汇入仅诊断的out标签，保持原有失败时不执行LOOK_CONNECTION行为；输出HUSB311-DIAG SET_CC：完整pull、res/rp、拟写入的role_req（十六进制，不是回读确认值）、原返回码ret、累计请求sets/失败errors。独立5秒burst1限频。计数与上次CC_STATUS以probe阶段初始化的私有spinlock保护，锁内只内存操作，I2C/打印均在锁外；不依赖所有调用者天然串行。新增诊断仅HUSB311执行；不改变原控制器策略/中断/唤醒行为，不新增I2C事务。未新增驱动/模块或修改分区安装。

实际验证：服务器/raid0/xiejihua/mt8391/u-V7/kernel执行目标文件git diff --check通过；完整累计诊断补丁checkpatch通过，0 errors/0 warnings、226 lines checked。代码路径审阅确认DRP、非DRP及两种get_cc错误路径返回语义保留。未执行模块编译/集成构建/刷机/实机测试，checkpatch不代表编译成功。构建仍推荐vnd_images krn_images并部署含新ramdisk模块的镜像；输出在u-V7/out/target/product/aiot8391p2_64_bsp/images/。复验抓灭屏前后至少60秒完整串口与suspend_stats，分析reads/changes/toggling/sets增量及CC样本，必要时继续关联CC/GPIO7波形。回退仅本次CC诊断增量可保留旧alert诊断；Skill维持案例状态，未宣称修复深睡。

## 2026-11-04 CC与角色诊断结果：频繁DRP/Rp请求及双CC状态变化

新日志E:/Users/Administrator/Documents/NetSarang Computer/8/Xshell/Logs/MTK-COM20_2026-11-04_14_30_13.log，442220字节；SHA256 98BE118BE84A456CA40BBE43DC4B83513E7EC63D63478B56E4FDCA8D8C6BCDED；结束主机14:32:28。CC与SET_CC诊断实际输出证明新增路径运行；本次接线/镜像fingerprint未独立提供，不能自动视作精确绑定或实测无电气连接。

事实：171.608366至301.908325，sets944至9034，130.299959秒内增加8090请求，约62.0875次/秒。采样请求pull12/res4/rp1/role_req5a（DRP，双Rd，Rp等级1）及pull9/res1/rp1/role_req15（固定双Rp，Rp等级1），ret/errors均0。ROLE_CTRL回读90十进制=0x5a与21=0x15均有。请求与回读日志不同时，不能按相邻行认为单次事务的严格先后回读校验。

CC样本status0x00/0x10（双Open）、0x0a（source检测双Rd，cc1=cc2=2）、0x1f（sink检测双Rp3A，cc1=cc2=7）。2327/2333起至22423/22465，状态变化计数几乎每次读取增长；该计数是采样raw byte变化，不证明每次为实际引脚电压变化。toggling全0仅表示get_cc未采到bit5，不说明硬件DRP从未运行。IRQ1688至13985，约130.315秒增加12297，约94.36Hz；错误0。窗口4次s2idle均freezing3至6ms中止并伴SCP IRQ354异常。

判断：纯中断位粘住或单次锁泄漏不足以解释现象；软件存在高频CC角色设置/状态响应循环。不能仅凭这些样本区分硬件CC耦合/外部上下拉、HUSB311初始化/兼容问题或状态机控制反馈，不能直接断言共用TCPCI状态机错误。若仍无外设，双Rd和双Rp检测异常值得优先核对。

建议下一隔离实验：临时固定Sink/Rd（诊断分支，不作为保留OTG功能的最终修复）对照当前Try.SNK/DRP，检查sets/IRQ/CC是否安静及suspend成功；若稳定需查DRP/LOOK_CONNECTION与HUSB311低功耗初始化及状态机重入，若仍有双CC连接样本优先核对CC1/CC2接线、外部模组是否接入CC、上下拉/ESD和电源。也可先给SET_CC追加typec_state/role或调用来源以明确为何约62Hz进入DRP/Rp，不能盲目加延时/屏蔽CC。固定Sink会暂停此端口Source/OTG供电能力，必须在隔离实验中明确。

实际仅分析与归档，无新SDK修改、构建或实机操作。Skill保持案例状态，未有深睡修复通过。

## 2026-11-04 固定Sink/Rd对照：已越过freeze并到达平台suspend入口

用户反馈：临时固定Sink/Rd后设备进入深度休眠。新日志E:/Users/Administrator/Documents/NetSarang Computer/8/Xshell/Logs/MTK-COM20_2026-11-04_15_02_04.log，26082字节，SHA256 EB33859AE6A50BB2A5FDF1275BF6B961D899601E6E1DC11AC9CE3C67590C96CD；主机15:02:07至15:02:13。设备fingerprint/符号产物身份及固定Sink的实际操作命令未提供。当前共享源码HUSB311 dtsi仍role-def5（Try.SNK），不能宣称已将固定Sink持久写入源码或镜像。

直接日志证据：2015.363484释放显示锁；2015.367552发起s2idle；2015.406653用户进程冻结完成（5ms）；2015.411041剩余freezable任务冻结完成（2ms）；HUSB311 prepare/suspend/late/noirq检查均irq_gpio1（INT高、未有效断言）；设备system suspend回调执行，2015.502158 mminfra suspend noirq，2015.503225 SCP suspend，2015.505628进入lpm_suspend_s2idle_prompt suspend enter。窗口未见5-004e Pending或高频HUSB311-DIAG；无freeze aborted。日志终止于平台入口，无resume、平台退出后SPM计数、suspend_stats success或电流测量。

验证结论分层：用户报告深睡通过；日志独立证明原冻结失败消除、设备/noirq流程推进到平台suspend入口。暂不宣称已核实MCUSYS/DRAM具体关断、驻留时间、电流或完整唤醒恢复。此对照强支持Try.SNK/DRP及CC角色切换路径与原阻塞有关，不单独证明硬件CC正确或共用TCPCI状态机存在具体bug。外设状态和固定Sink的实际配置方式仍待关联。

新发现：2015.484343 xhci-mtk-p1 11260000.usb3 xhci_hwrscs_req timeout，spm_ctrl0x80000020、value0；之后平台仍进入suspend。它未在本次阻断入口，但USB host资源/恢复及真实待机功耗需独立验证，不能忽略或视为已解决。不回退既有GPIO86改动、不自动新增SDK修复。

后续：产品若仅要求PC/ADB设备模式，可在明确无需此端口Source/OTG后考虑固定Sink正式板级配置；若需双角色，则保留当前固定Sink作为对照，继续修复HUSB311 DRP/LOOK_CONNECTION/角色控制及CC电气问题。不能直接强制全机固定Sink替代完整功能验证。下一实机最小动作：按电源键唤醒，检查resume完整日志与suspend_stats success增量、再次灭屏复现；有需求再测待机电流/MCUSYS计数及Type-C/USB恢复。

本轮只读日志/当前dtsi与归档；未新改SDK、构建或操作实机。Skill仍维持案例状态；已获得单平台隔离实验有效证据，尚无保留DRP功能的最终修复或跨平台验证。

## 2026-11-04 固定Sink唤醒日志：179.863秒驻留及恢复警告

证据E:/Users/Administrator/Documents/NetSarang Computer/8/Xshell/Logs/MTK-COM20_2026-11-04_15_05_04.log，96866字节，SHA256 D8B0593F9441EB6073CBF80A5E968AF498EACE8A776776D94FD83E58A20529C5；主机15:05:07至15:05:11。与前份2015.505628 suspend enter时间点接续；kernel打印时间在驻留期间停止增长，不能用打印时间差否认驻留。设备精确fingerprint/模块hash仍未提供。

事实：SPM输出Suspended for 179.863 seconds，平台s2idle_reflect resume；顶层PMIC IRQ235 mt6358-irq，随后Resume caused by IRQ273/275 mtk-pmic-keys；2015.886893 PM:suspend exit，任务解冻并显示重新hold锁、显示恢复。HUSB311 rt1711_resume irq_gpio1，窗口无HUSB311-DIAG高频CC输出。Pending timerfd出现在恢复期间，不能凭它推翻PMIC按键唤醒或判定为提前定时唤醒。串口开头SPM状态行被截断，但可见26M_off_pct99、vcore_off_pct0，不能宣称所有电源域或VCORE均关闭，更不能以此代替实测待机电流。

验证结论：固定Sink/Rd条件下至少一轮系统s2idle低功耗驻留约180秒并恢复至PM exit已取得日志证据；不是仅用户报告或仅入口打印。证明先前freeze阻塞可由该隔离条件消除；仍未完成多轮回归、Type-C插拔/ADB/OTG及应用功能恢复，不能称全部恢复健康或保留DRP最终修复通过。

恢复异常1：2015.537718 xhci_hwrscs_req enable0、spm_ctrl80000000，2015.560332 timeout/value0；前份入睡enable1也timeout。应独立查Host3资源握手寄存器/时钟与PM配置，实际USB功能恢复待测。

恢复异常2：2015.682123 cam_sel already disabled，clk_core_disable警告；之后clk_core_unprepare警告。两次栈均scpsys_power_off [mtk_scpsys] -> genpd_power_off_work_fn异步worker；同一worker也出现es7210_resume_work日志，但当前调用栈不支持把时钟警告归因于ES7210。需查电源域cam_sel prepare/enable引用平衡及共享时钟所有者，匹配运行vmlinux与模块后定位，不改common clk以屏蔽WARN。

后续优先级：明确产品是否保留该端口Source/OTG，再决定固定Sink正式配置或继续修DRP；单独跟进USB资源超时和cam_sel时钟平衡；补取suspend_stats success增量、唤醒后USB/音频/显示功能及电流。无新SDK修改、构建或设备操作。公共案例已更新，Skill仍未晋级；已验证范围仅本平台单次固定Sink驻留/PM恢复流程。

## 2026-11-04 产品要求保留OTG：下一隔离步骤

用户明确需要OTG，固定Sink不作为最终功能修复。提供历史共享链接https://chatgpt.com/s/cx_6aeada72ad4081919d0a5c019da3663f；网页读取无正文，浏览器读取超时，未取得原对话内容，已请求用户粘贴关键硬件/配置结论，不推定已读。

源码新核对：tcpm.h枚举SNK1/SRC2/DRP3/TRY_SRC4/TRY_SNK5；tcpci_core创建tcpc class，typec_role store将val直接传递tcpm_typec_change_role，后者持typec lock调用状态机。建议先通过/sys/class/tcpc/type_c_port0/typec_role临时切plain DRP3，与已知失败Try.SNK5及成功Sink1对照；此动作尚未在设备执行，建议命令不是测试通过。变更后须回读确认，store本身不传播角色修改返回码，命令退出0不足以证明生效。

plain DRP保留双角色，用于判断Try.SNK偏好策略影响，不预设其一定修复。若plain DRP稳定且ADB/OTG/正反插/拔除回休眠均通过，可考虑P2默认role-def3作为候选正式配置；若仍循环，检查状态迁移/触发timer/角色写调用点与HUSB311硬件适配，不改公共状态机掩盖。无外设双CC假连接仍需物理接线/外部电源模块CC关系证据。

源码typec_unattached_cc_entry在某些attachwait_snk/audioaccessory回退时进入固定Rp并启动DRP_SRC_TOGGLE定时器，其余进入DRP/低功耗；故SET_CC Rp/DRP交替有真实状态机路径，但现有日志未给出哪次转换命中，不能仅凭日志定为Try.SNK函数bug。后续诊断应将状态名/转换原因与既有CC样本关联。未新增SDK修改、构建或实机操作；Skill仍案例状态。

## 2026-11-04 历史配置文档及原理图：CC大电容成为优先核查线索

已读取device/mediateksample/aiot8391p2_64_bsp/TYPEC_BRINGUP_GUIDE.md与TYPEC_HUSB311_BRINGUP.md。文档记录HUSB311BLA、无MT6375/PD、Try.SNK优先但需ADB与OTG双角色；GPIO171 boost依赖VSIM1常供1.8V、GPIO85负载开关、GPIO3 VDD、GPIO7 IRQ。文档是历史资料，不能将其中验证示例或指令当本轮已执行结果。

用户原理图图像：C:/Users/ADMINI~1/AppData/Local/Temp/codex-clipboard-38b824af-8fbb-4503-a175-0be93bbbf0bd.png。可见U2905 HUSB311，CC1的10/11脚同网、CC2的1/14脚同网；C2911/C2912分别由CC网对地，标注224/10V X5R（按图中文字解释为220nF）；上方接口保护区域另有两颗330pF对地电容，经0欧电阻连接CC网。截图片段未显示外部电源模组，不能据此宣称外部模组绝对未接CC；也不能从图纸证明元件实际装配/值。

已浏览Hynetek官方EVB_HUSB311_BLA RD-2206手册：https://www.hynetek.com/uploadfiles/site/219/news/f12c94e6-bf1c-428c-b00a-f6a0a9627b55.pdf。第1页CC PINS及第5页BOM记录CC电容C6/C7为330pF，第3页给出DRP初始化参考。这里只用官方参考值做对比，不将330pF说成所有电路的绝对总容上限。220nF约为330pF的667倍。

更新推断与优先级：若C2911/C2912确实装220nF，CC端大电容充放电/电荷记忆在DRP切换中可能干扰比较阈值，符合无外设双CC误检测、高频CC/角色循环、固定Rd稳定的对照，但尚未实测确认。应先核对实际BOM/装配，若属实，由硬件人员断电返修单台，去除额外大电容并保留按参考设计审核的pF级网络，恢复双角色对比IRQ、CC及休眠；不可同时改角色算法而丢失单变量因果证据。若大电容未装/值不同，再继续plain DRP与状态机/芯片兼容诊断。不能以软件延时、屏蔽IRQ或固定Sink作为保留OTG的最终修复。

已向用户请求核对装配，待回复。未执行硬件返修、设备改配置、SDK编辑或构建。Skill仍案例状态；新增为待验证硬件假设，非确认根因。

## 2026-11-04 用户确认CC大电容实际装配

用户明确反馈C2911、C2912已装配，确为220nF。证据级别为用户/硬件核对报告，本轮无独立测容。由原理图待核对项更新为已确认装配事实；仍未完成拆除对照，不将其标记为已证实根因或已修复。

下一单变量实验：硬件人员断电在单台样板上仅移除C2911/C2912，保留现有330pF及保护器件并核对实物网络，软件使用原Try.SNK/DRP双角色配置而非固定Sink，保留诊断；观察无外设CC/IRQ/SET_CC是否安静及至少60秒休眠驻留，随后PMIC按键唤醒、检查success增量并验证ADB/OTG正反插/VBUS关断。若单台验证通过，按硬件变更流程修订BOM/图纸并进行多轮回归。若仍失败继续驱动DRP适配和CC波形诊断，不擅自同时改定时器或屏蔽IRQ。未执行返修、代码修改、构建或设备操作；Skill仍案例状态。

## 2026-11-04 补充预留AW35615支路：芯片NC不等于CC支路断开

用户补充原理图图像C:/Users/ADMINI~1/AppData/Local/Temp/codex-clipboard-42e28a35-872a-4b84-8580-42f13339fe80.png，并确认预留芯片U2906（图示AW35615FCR）NC/未装。图上R2996/R2997（标0欧）将该支路接至TYPEC_CC2/TYPEC_CC1，支路各有对地C2995/C2994（图上仅封装、无可辨认容值）。即使U2906未装，只要电阻和电容已装，电容仍挂在CC网上；不能假定整支路隔离。还存在同网HUSB_INI预留IRQ上拉等支路，芯片不装本身不会产生其主动IRQ，但不能由此否定被动负载。

已向用户请求核对R2996/R2997装配及C2994/C2995装配/容值。此前建议仅移除C2911/C2912的最小实验须补充前提：先核实完整CC支路总装配，避免其他大电容仍在导致假阴性；若预留支路也有大电容，由硬件人员审核移除额外电容或断开预留CC支路，保留主HUSB311与经审核pF级电容/保护网络。不要把图纸未注明容值当0或NC。仍无硬件对照通过证据、无新SDK修改。Skill保持案例状态。

## 2026-11-04 用户确认预留支路也装220nF：每条CC约440nF

用户明确反馈：R2996、R2997均装配；C2994、C2995均装配且为220nF。结合已确认的C2911/C2912各220nF及原理图，每条CC通过0欧连接并联两颗220nF，总约440nF（另有330pF与保护/走线寄生）；这是按图及用户装配确认推算，尚非独立测容。U2906未装并未隔离其被动电容支路。

修订最小硬件对照：断电单台返修，主支路移除C2911/C2912；预留支路优先由硬件人员不装R2996/R2997隔离，或改为移除C2994/C2995（二选一，无需两种同时操作）。保留HUSB311至接口CC主通路、既有330pF和经审核保护网络；核对实物连接。只移除主支路两颗仍留下每线220nF，不能作为完整排除电容负载的试验。

随后恢复原Try.SNK/DRP双角色而非固定Sink，保持其余软件/供电不变；无外设对照CC/SET_CC/IRQ是否显著安静、休眠success增加及按键恢复，再测ADB/OTG正反插与VBUS关断。若验证通过再按硬件变更流程修订BOM，若仍失败继续芯片DRP适配及CC实测。仍未实施返修或取得成功对照，不将高可疑硬件负载标为已证实根因。未新增SDK修改/构建；Skill仍案例状态。

## 2026-11-04 返修反馈澄清：拆除330pF，主支路220nF仍保留

日志E:/Users/Administrator/Documents/NetSarang Computer/8/Xshell/Logs/MTK-COM20_2026-11-04_15_49_59.log，1553566字节。用户先反馈不装R2996/R2997和C2917/C2918；追问后明确：确实拆C2917/C2918，C2911/C2912仍在。原图C2917/C2918为接口侧330pF，主CC各220nF未移除，预留支路因0欧拆除而隔离。因此本次并非移除全部额外大电容的对照，不能用失败结果排除电容假设。当前每条CC仍约220nF加其他寄生，330pF已拆；不能继续沿用440nF总值作为本次装配。

日志事实：仍有pending000001 CC alert及Rp/DRP请求，errors0；103.586759至178.698526秒IRQ11951至20758，约117.25Hz；SET_CC103.771707至178.930590秒5865至10288，约58.85Hz。status0/16/10/26，包含双Open、双Rd、双Rp1.5A解码。152.299412冻结用户进程，152.303290在3ms后中止，5-004e在附近Pending/Last active，仍未消除原阻塞。冷启动阶段max IRQ耗时251815us不能与稳态样本直接当同一条件对比。

下一硬件动作修正：由硬件人员断电，保持R2996/R2997断开，在单台移除C2911/C2912两颗220nF；恢复并核对接口侧C2917/C2918的330pF装配和主CC通路/保护网络。其余软件保持原双角色与诊断，重复无外设休眠、按键恢复、ADB/OTG正反插测试。先按原理图/BOM/实物再次确认位号，避免按错误位号返修。当前根因仍待正确单变量对照，未新改SDK/构建/操作设备，Skill仍案例状态。

## 2026-11-04 正确返修后双角色休眠对照通过入口验证

用户反馈已去除额外220nF，保留330pF后可进入深度休眠。新证据E:/Users/Administrator/Documents/NetSarang Computer/8/Xshell/Logs/MTK-COM20_2026-11-04_16_22_57.log，2160626字节，SHA256 7DD30F93F28C03ABAA3FE8F2C6D3903191933EC57FB08598C6E898E5B026745F，结束16:24:03。运行内核日志6.1.145-android14-11-gde1f86d44945；init设置ro.build.fingerprint为alps/vnd_aiot8391p2_64_bsp/aiot8391p2_64_bsp:16/BP2A.250605.031.A3/mp5V432:userdebug/test-keys。本次未单独查询vendor build release，沿用工作区vendor API34说明，不把system fingerprint16当vendor16。

日志事实：3.195795 SET_CC pull12/res4/role_req5a/ret0，证明启动时发出DRP配置而非全程固定Rd；仅4条HUSB311-DIAG（首轮CC/SET_CC/alert/IRQ），后续至休眠未见此前每5秒反复输出；首轮CC双Open，首轮alert020000非此前持续CC bit0，不能凭只一条汇总宣称总IRQ精确恒等1。45.871547 s2idle，45.974626用户进程冻结完成6ms，45.978668其余任务冻结完成1ms，HUSB311 prepare/suspend/late/noirq均irq_gpio1，46.069773进入平台suspend。整窗freeze aborted0；日志终止于入口，无resume或驻留时长，用户报告实际深睡，独立证据仅确认至平台入口。本次日志未单独回读Try.SNK/DRP角色，不能把DRP请求等同完整默认角色/OTG功能回归。

因果结论：结合原每CC两颗220nF实际装配、仅拆330pF与隔离备用支路时仍失败、现在移除额外220nF保留330pF后DRP高频循环消失及冻结成功，强支持额外CC负载电容为本板HUSB311异常CC/角色循环的硬件根因。正式标记为本平台硬件对照有效，不推广为所有HUSB311问题。完全保留OTG功能仍需正反插、ADB/Host/VBUS、唤醒后重复回归。

保留独立问题：46.047258 xhci-mtk-p1资源握手timeout仍存在且之后进入平台入口；启动阶段多处clk/proc/tracepoint WARN，不宣称本次硬件返修解决这些。无需为解决CC问题修改公共TCPCI状态机或删除唤醒保护。建议硬件ECO/BOM记录HUSB311主CC去除额外220nF、预留控制器NC时隔离CC支路、保留经审核pF级网络，核实批次实物；软件保留charger disabled及双角色策略，回归完成后再移除临时诊断。

实际只读日志与归档，无新SDK修改/构建/实机操作。Skill状态仍为案例，记录本平台硬件对照通过范围，未晋级跨平台或完整功能修复Skill。待取得本轮唤醒与多轮OTG功能结果。

## 2026-11-04 多轮按键/ADB正反插/OTG及带盘休眠日志复核

用户说明本轮包含多次按键休眠唤醒、ADB正反插、OTG U盘及带盘休眠唤醒。证据E:/Users/Administrator/Documents/NetSarang Computer/8/Xshell/Logs/MTK-COM20_2026-11-04_16_28_32.log，2097086字节，SHA256 3D3DFE224258AFDEA7A2989F5C2AD2B0FD2ABEDBB1FAF1014F075D8FC13B5459，结束16:31:49。承接前份suspend入口，设备身份沿用前份运行快照，不另宣称本份独立查询了fingerprint。

统计边界：29次PM entry、29次PM exit、22条Suspended for。其中首条280.246秒对应前份日志的entry，末次142.023838平台入口无后续退出，故不能用29/29宣称全部通过。当前文件内有21个有驻留记录的完整进入/退出循环，另5次freeze中止及2次HUSB311 prepare -16（100.4159/102.7094）共7次未驻留退出，最后1次进入待后续记录。首次驻留280.246秒，其余含短驻留0.008/0.284/0.328秒（USB活动期间）及2至11秒的用户快速按键测试，不能当长期稳定驻留测试。

ADB：86.571487 polarity1，86.586844 Sink/device，87.046504 CONFIGURED；93.442497 polarity0，93.454812 Sink/device，93.878995 CONFIGURED。结合用户操作可确认两种插向均完成USB gadget配置。日志不能单独证明PC adb授权、shell或传输吞吐，标记USB配置通过/ADB操作用户测试，待必要时补主机结果。

OTG：98.547956 polarity0 Source/host；100.475512与102.773603 polarity1 Source/host。101.288101及103.560173 SuperSpeed枚举03f0:2003 USB Flash Drive；104.640117出现sdd与sdd1，234GiB块设备。116.881234 vold filesystem check OK，116.891216 FAT-fs提示此前未正常卸载，不能称数据完整性通过。polarity0阶段有Host切换但日志未见该方向完整U盘枚举到块设备，因此OTG正反两向完整存储功能仍不能均标通过。

带盘：块设备建立后127.100360/134.774961分别驻留2.960/2.255秒，按键IRQ273/275唤醒；这些期间未见Type-C plugout或USB盘断连，支持带盘suspend/resume流程。141.236605再驻留2.497秒，随后Type-C IRQ48、plugout、盘断连，支持拔盘唤醒/退出Host。唤醒后实际文件读写/校验未展示，不宣称数据恢复完全通过。

HUSB311：86.324521 IRQ total2至141.289399 total26、errors0；SET_CC最终17/reads17，远低于之前近百Hz持续活动，变化与插拔相关。5次freeze失败：92.766791/97.728988的拔ADB期间5-004e历史源，98.555107 NETLINK的Host切换，101.317651/103.590167 NETLINK的U盘枚举；紧随重试有驻留。2次prepare -EBUSY亦在Host attach前。将它们记作活动窗口中止/重试，不隐瞒，也不作为原空载持续风暴复发的证据。SCP misconfigured IRQ仍随失败记录保留待查。

未解决：44次xhci_hwrscs_req timeout、23次ssusb_hwrscs_req_v2_v3 timeout、44条CPU WARN（cam_sel重复disable/unprepare）；ADB拔除时vendor/system init同时创建ffs.adb链接并绑定UDC，出现File exists/Device or resource busy，system16/vendor14配置需独立核对。这些不阻止当前多数suspend，但恢复可靠性仍非全通过。

结论：额外CC电容导致的空载高频CC/角色循环修复得到多轮休眠与双角色使用证据支持。完整产品验收仍缺OTG两插向均到块设备、每次唤醒后读文件校验、多轮长驻留/电流及上述独立异常修复。建议先固化硬件ECO/BOM，保留双角色不改固定Sink；诊断日志待异常收尾后可移除。建议使用可丢弃测试文件安全卸载，已有FAT脏标记不擅自格式化或执行修复。实际只读解析与案例更新，无新代码修改/构建/设备操作。Skill仍案例状态，不宣称跨平台或全功能验证通过。

## 2026-11-04 正式版本诊断保留建议（尚未实施）

用户询问长期保留哪些诊断且避免性能影响。本轮只读核对tcpc_rt1711h.c：当前get_cc/set_cc每次执行自旋锁和计数，IRQ每次执行ktime_get_ns与累计，五秒限频仅减少打印，不免除上述路径开销。不能声称零性能影响，未做性能测量。

建议正式版本保留charger节点禁用等功能修复与双角色配置；保留限频I2C/alert及SET_CC真实失败日志，-ENODATA不报错，避免同一失败在多个层重复打印。probe识别/角色一次摘要与真实attach/detach、PM失败日志保留已有有效信息，避免重复逐寄存器输出。正常alert/CC/SET_CC及IRQ耗时汇总改为显式调试开关默认关闭，且开关须包住整个计数/锁/计时路径，不仅printk；可结合内核实际支持的dynamic debug控制打印，但它本身不能关闭现有计数锁。无新增timer/work/I2C访问。需要自动风暴提醒时另做低频按事件触发的窗口计数，阈值实测校准且告警不改变IRQ/CC处理语义，非当前首轮必须新增功能。新增导出计数需核对并发，不能无锁读取跨上下文u64或套用IRQ写者串行假设。限频状态优先按设备避免多实例互相抑制。未编辑SDK或更新工作台，Skill仍案例状态。

## 2026-11-04 已实施正式版本默认关闭详细诊断

用户授权按保留建议修改。仅修改tcpc_rt1711h.c：新增bool模块参数husb311_debug，默认false、0644。IRQ入口固定本次debug快照，关闭时不执行诊断ktime/计数，避免运行中切参数产生未初始化计时；get_cc诊断helper在加锁前返回；set_cc仅debug打开时进入计数锁；正常alert/CC/SET_CC/IRQ汇总仅debug打开输出。没有新增I2C访问、定时器或后台任务，保留原IRQ循环、锁释放、Type-C/OTG策略。

真实错误默认仍由rt1711_log_error限频报告，包含设备、操作及返回码，覆盖ALERT/RT_INT读取、CC_STATUS/ROLE_CTRL读取、SET_CC和IRQ alert处理；-ENODATA为正常终止不报。每设备独立5秒burst1错误预算，低层日志先消耗预算可避免同一错误在上层重复输出；其他错误在该窗口可能被抑制，属明确取舍。正常详细日志四类也各有按设备限频状态。限频抑制消息由内核框架控制，不能称完全零日志/零开销；正常关闭路径仍有参数判断/错误条件判断，未实测性能。

启用：echo 1 > /sys/module/tcpc_rt1711h/parameters/husb311_debug；关闭：echo 0 > 同节点；cat可回读。计数只覆盖诊断启用时的活动，跨开关累计不复位，不应据此计算未启用期间总IRQ；需结合/proc/interrupts。只记录命令，本轮未操作设备。

实际检查：Linux服务器目标文件git diff --check通过；当前累计补丁checkpatch结果0 errors/0 warnings、250 lines checked。尚未模块编译、集成构建、部署或实机回归，亦无性能基准结论。构建目标仍vnd_images krn_images，模块在ramdisk，产物目录u-V7/out/target/product/aiot8391p2_64_bsp/images/。验收：默认无正常HUSB311-DIAG输出、异常可见、打开后能恢复诊断、关闭后停止计数开销，ADB/OTG与多轮休眠恢复保持。保留charger disabled与已确认硬件修复，无修改工作台正式记录。Skill仍案例状态，未晋级。
