# MT8391 P2 HDMI IN 上电后芯片 ID 校验失败

- project_id: mt8391-main
- 日期：2026-11-10
- 来源：桌面 debuglogger/mobilelog/APLog_2026_1110_081226__2，日志时间为 GMT，内核时间为启动后秒数。用户报告 HDMI IN 无反应，物理操作时间及当时源端输出制式未知。
- 设备：aiot8391p2_64_bsp / MT8189；system Android 16/API 36/BP2A.250605.031.A3/mp5V432，vendor Android 14/API 34，内核 6.1.145-android14-11-gde1f86d44945。基线对照 Y:/mt8391 的 b/ mt8391-b-V4.32、u-V7/ P2；设备模块与当前源码的字节级对应未核验。

## 原始证据摘录

boot__normal/kernel_log_6__2026_1110_081226:3256
```text
<6>[    6.012972][  T418] lt6911 8-002b: bridge ready, source-detect power policy
```

kernel_log_6__2026_1110_081300:1448、1597、2109，中间省略。
```text
<3>[   33.872112][  T164] lt6911 8-002b: chip ID check failed: -19
<6>[   39.462774][ T2788] LT6911MIPIYUV_camera_sensor[open] open i2c write id: 0x56, sensor id: 0x6911
<14>[   46.134367][    T1] init 27: Service 'camerahalserver' (pid 979) received signal 9
```

main_log_1__2026_1110_081300:6009、10858、10932附近，中间省略。
```text
11-10 08:12:44.181028   920  1081 I CameraService: CameraService::connect call (PID 2721 "net.sourceforge.opencamera", camera ID 1) and Camera API version 1
11-10 08:12:50.848707   979  2815 D SeninfDrvImp_mt8189: [debug]SENINF0_MUX_CTRL0(0x1) SENINF0_MUX_CTRL1(0x1f0108) SENINF_MUX_IRQ_STATUS(0x0) SENINF0_MUX_SIZE(0x0) SENINF_MUX_ERR_SIZE(0x0) SENINF_MUX_EXP_SIZE(0x4380f00)
11-10 08:12:50.883901   920  2792 E Camera3-Device: Camera 1: sendRequestsBatch: RequestThread: Unable to submit capture request 2 to HAL device: Broken pipe (-32)
11-10 08:12:50.887780   920  1081 I cameraserver: Camera provider 'android.hardware.camera.provider.ICameraProvider/internal/0-1' has died; removing it
```

## 结论与未验证项

DTS 使用低有效 GPIO6 识别接入。控制驱动已启用 source-detect；校验失败日志证明至少一次进入上电分支。当前源码上电后通过 I2C8@0x2b 检查 bank 0xE0 的 0x80/0x81，应为 0x2607；读失败或不匹配都可能汇总为 -ENODEV。失败后回退断电，跳过视频 IRQ 启用与状态采样；该启动日志未见成功上电信息。当前 Camera 驱动在 CONFIG_LT6911_CONTROL 可达时返回逻辑 ID 0x6911，端点枚举成功不能作为物理芯片响应证据。Open Camera 打开 Camera 1 后，SENINF 多次显示输入尺寸为 0，之后 HAL 进程收到 signal 9。谁发出信号及直接触发条件未知。

下一次先在亮屏下用持续输出的 HDMI 源复现，记录 GPIO6 IRQ 前后计数、控制驱动日志和 /sys/class/lt6911_ctrl/lt6911_ctrl。复现 -19 时对齐 GPIO25 RST、三路电源实际电压、I2C 应答与 0x80/0x81 原始字节。当前只有离线日志与源码对照，未执行实机复验或构建。

可复用方法：将逻辑 camera 枚举、物理桥芯片 ID 验证与 CSI 首帧分开判定。关联项目历史 outputs/lt6911-power-control/cases/20261103-p2-hdmi-detect-power.md。方法留在案例级，未新建或晋级 Skill。

## 2026-11-17 时钟补查

P2 LT6911 DTS 节点无 clocks/clock-names，控制驱动用 GPIO 和供电上电后直接通过 I2C8 校验物理 ID。I2C8 main/dma 由 I2C 总线驱动管理。LT6911 的 sensor power sequence 只列 AVDD/DVDD 用于切换开关，未列 MCLK。板级 LT6911 参考时钟来源待原理图或引脚实测确认。

同一份 main_log_1__2026_1110_081300:6150、9366，中间省略。
```text
11-10 08:12:44.210296   979  2788 D SeninfDrv: [configMclk][Tg2clk]: pcEn=1 freq=24
11-10 08:12:46.493037   979  2815 D SeninfDrvImp_mt8189: [dumpClk]f_fseninf_ck(0)
```

24 MHz 请求出现在打开 Camera 1 时，晚于物理 ID 校验失败。当前 HAL dumpClk 用 CKGEN ID 43/44 标记 SENINF/SENINF1，而当前 MT8189 fmeter 表的相应 ID 为 38/39，CAMTG 的条目则属于 VLPCK。不能从这些 HAL 打印判断对应时钟的实际状态。复验先核对板级参考源并测 ID 校验窗口，桥端视频锁定后再用正确的 fmeter ID/类型或 clk_summary 检查采集时钟。仅完成日志和源码对照，未在 P2 实机测量。更新原案例，无 Skill 更新。

## 2026-11-24 补证：另一份开机日志中的 camera 枚举与桥芯片 ID 校验

- 原始目录：E:/Users/Administrator/xwechat_files/wxid_nsc42xofvstx22_704d/msg/file/2026-11/HDMI无反应debuglogger/debuglogger/mobilelog/APLog_2026_0911_164239__3。本份日志的时间标签为 2026-09-11。properties 记录 aiot8391p2_64_bsp、ro.board.platform=mt8189、dtbo_idx=0，system Android 16/API 36/BP2A.250605.031.A3/mp5V432、vendor Android 14/API 34。启动内核为 6.1.145-android14-11-gde1f86d44945，Machine model 字符串为 MT8371。源码对照为 Y:/mt8391 的 u-V7 P2 工作树，未核验故障机模块或 DTBO 与对照源码逐字节一致。
- boot__normal/kernel_log_6__2026_0911_164239:3283，6.170317 s，lt6911 8-002b: bridge ready, source-detect power policy。probe 已完成控制驱动初始化，并安排 detect_work。
- 同文件 7056–7061，13.965640 s，Camera get_imgsensor_id 打印 i2c write id 0x56、sensor id 0x6911，随后框架打印 Sensor found。现有 P2 配置中 CONFIG_LT6911_CONTROL=m，已检查的历史打包产物中 imgsensor_isp6s 依赖 lt6911。可达分支调用 lt6911_bridge_get_status，读取缓存并返回逻辑 ID，不访问桥芯片寄存器。0x56 是地址表中的 8 位写地址，对应 7 位 0x2b。日志未出现直接读分支的 chip_name 打印。
- kernel_log_6__2026_0911_164326:618，32.360933 s，lt6911 8-002b: chip ID check failed: -19，位于 detect_work 调用的上电流程。按当前源码，GPIO6 处于逻辑接入后，依次开启 GPIO5/9/4 所控 5 V/1.2 V/3.3 V，释放 GPIO25 复位，等待 200 ms，再最多尝试 10 次。失败后拉低复位并关电，等待新的 detect 边沿或 resume。本份日志未见 HDMI bridge powered on。
- 对照 lt6911.c:185–199，bank select SMBus 写失败时沿用该次 errno，写成功后 ID 字节读错或拼值不等于 0x2607 才主动合并为 -ENODEV。MTK I2C ACK 错误通常是 -ENXIO，超时是 -ETIMEDOUT。在现场二进制与源码匹配的前提下，-19 优先指向最后一次写 0xff=0xe0 成功后，0x80/0x81 读失败或值不匹配。仅凭该错误无法区分具体字节或实物故障。
- main_log_1__2026_0911_164326:493–500，应用写和读 /sys/devices/platform/odm/odm:hdmi_in/hdmiin_ctrl 均报 ENOENT。P2 驱动注册 /sys/class/lt6911_ctrl/lt6911_ctrl，show 返回缓存状态，store 直接返回 count。应用节点查询失败可独立于物理芯片校验发生，改写 class 节点也不会触发上电。
- 最小复验：保持 HDMI 源有输出，复现一轮，采集最后一次选 bank 的 ret、两字节的原始返回值及 GPIO6/25、电源和 I2C 波形。可用示波器/逻辑分析仪被动观察现有固件，或在获准的诊断构建中输出原始返回值。日志未记录物理插拔时刻或实测三路电压。仅完成离线日志和源码核对，未修改 SDK、构建或实机复验。保留案例级方法，无 Skill 更新。


## 2026-11-24 诊断固件构建与包内验证

- project_id=mt8391-main，P2/MT8189。以 u-V7 设备内核 HEAD 81cf9322 为本轮源码基线。交付镜像 system Android 16/API 36/BP2A.250605.031.A3/202611241110，vendor Android 14/API 34/UP1A.231005.007/mp5V7134，ACK/GKI 6.1.145 基线。诊断包复用现有 system 产物，与原故障日志记录的 mp5V432 环境存在版本差异。
- 只修改 lt6911_control/lt6911.c，增加 detect 逻辑值、powered 缓存、上电 GPIO 编号、复位释放和每次选 bank/ID 读原值。原始读值十进制输出，成功值为 38 和 7，负值为 errno。未增加 I2C 访问、重试或等待。本轮源码实际为释放复位后 msleep(20)，失败重试间隔 usleep_range(10000, 12000)，前节的 200 ms 对应此前检索到的源码，故障机二进制时序仍待确认。git diff --check 通过，checkpatch 对本次差异 0 错误/0 警告。
- SSH 在 /raid0/xiejihua/mt8391/u-V7 执行 lunch vnd_aiot8391p2_64_bsp-userdebug、make vnd_images krn_images -j32，退出 0，7 分 37 秒。既有 check_kernel_config.py 两次打印 IndexError，顶层目标仍完成，配置检查不计通过。
- 使用标准 split_build.py 合并到 Y:/mt8391/out_load_lt6911_id_diag_20261124，退出 0。产物包括两种 scatter、super.img、boot.img、vendor_boot.img、dtbo.img、vbmeta.img 和 target_files.zip。
- 从最终 super.img 解包 vendor_dlkm_a，确认 lt6911.ko 包含诊断字符串、与 kernel/合并 target files 内的模块逐字节匹配。实际镜像的 modules.dep 声明 imgsensor_isp6s.ko 依赖 lt6911.ko。模块 SHA256 为 62b69bdac1d6cb667236fb7311bf929c23caf0945abf2efd1178fed5874f0565，super.img SHA256 为 f87db77d666e3b8a996b5af130d7193c50d2b56d8341bb4973a53dfc1220caca。
- 构建、打包和解包核对见 Y:/mt8391/outputs/lt6911-power-control/ 中的 build-id-diag-20261124.log、pack-id-diag-20261124.log、verify-id-diag-20261124.log。未刷机。实机分别采集有源冷启动和亮屏插入后的 8-002b / ID diag 内核日志，并记录实际系统与 vendor 版本。仅更新本案例，Skill 无变化。


## 2026-11-24 用户反馈：正常机热插入对照

- 证据来自本次对话中用户粘贴的 6 行正常机内核日志。用户报告 HDMI 接入正常，当前没有可复现故障的设备。仅观察 1 次接入，正常机序列号、实机 system/vendor 指纹及内核版本未随日志提供；输出格式与本案例诊断模块相符。
- 1076.623184 s，source connected=1 powered=0。1076.667136 s，reset released。1076.697236 s，attempt=1，write_ret=0，reg80_ret=0，reg81_ret=0。1076.714407 s，attempt=2，write_ret=0，reg80_ret=38，reg81_ret=7，匹配 0x2607。1076.715802 s，HDMI bridge powered on。
- 按打印时间差，第一次和第二次 ID 读取完成分别在复位释放日志后 30.100 ms 和 47.271 ms，相差 17.171 ms。一次有效 I2C 事务可返回 0x0000，并在下一次尝试读到正确值。日志支持芯片或其寄存器上电就绪需要时间的推断，未直接测得复位、电源或芯片内部就绪时刻。
- 该样本验证正常机上本次诊断日志与既有重试流程有效。原故障 -19 无原始寄存器返回值，无法判断是否同属就绪时间差异，故障身份、发生条件及根因待验证。基于单次正常机反馈未修改时序、未重新构建。若故障再现，优先保留全部 attempt 及末次结果，按选 bank 写错误、读错误、成功读回错误值判读。只更新案例，Skill 无变化。


## 2026-11-25 LT6911C R1.9 第 8.6 节对照

- 用户提供的 LT6911C_Datasheet_R1.9.pdf 第 15 页 Fig. 8.6.1 描述 VCC33 有效且 VCC12 无效时，CSDA/CSCL 跟随 SLEEP_33。原厂建议 System mode：VCC12 先达 90%，到 VCC33 达 90% 的间隔小于 10 ms，后者到 RST_N 达 0.45×VCC33 的间隔大于 1 ms。
- 当前诊断驱动 5 V、1.2 V、3.3 V 依次使能，1.2 V 至 3.3 V EN 之间请求等待 5–6 ms，3.3 V EN 后 msleep(20) 再释放复位。顺序与图 (2) 一致的部分仅限于 EN 命令，尚无芯片端实测电压证明门槛时间。关电先拉低复位，再关 3.3 V、1.2 V、5 V，实际跌落顺序待测。
- G520 TV10 原理图第 20 页标 LT6911UXE_U2，Pin 19 标 I2S_D1_GPIO1。LT6911C R1.9 第 9 页的 Pin 19 为 SLEEP_33。故障机实装及 UXE_U2 对应规格待确认。正常机第一次 SMBus 成功读到 0x0000，下一次读到 0x2607，这组数据无法证明 I2C dead-time。
- 复现时在芯片端同一触发捕获 VCC12、VCC33、RST_N、CSDA/CSCL，同时留存 ID diag。仅完成 PDF、图纸及源码静态核对，未改代码、构建或实机验证。Skill 无更新。


## 2026-11-25 故障实机确认版本寄存器误判

- 用户确认接入当前可复现设备且 HDMI IN 已连接。现场 ADB transport 115，P2，system Android 16/API 36/BP2A.250605.031.A3/202611241110、vendor Android 14/API 34/UP1A.231005.007/mp5V7134，内核 6.1.145-android14-11-gde1f86d44945。现场 vendor_dlkm 模块 SHA256 62b69bdac1d6cb667236fb7311bf929c23caf0945abf2efd1178fed5874f0565 与本案例诊断包一致。运行 DT 节点 11f31000/i2c8@0x2b，GPIO6 active-low。只读采集，未动设备状态。
- 当前 dmesg 中开机及热插入均复现。开机 reset released 6.089514 s，第 1–6 次选 bank 写及两字节读成功，数据均为 0x0000，第 7–10 次 6.209456–6.255301 s 读到 0x2604，6.268745 s 报 -19。热插入 reset released 135.827177 s，第 1–5 次 0x0000，第 6–10 次 135.946068–136.003565 s 读到 0x2604，136.016991 s 报 -19。sysfs VIDEO=0x00，复位和供电 EN 已回到低，视频 IRQ 计数为零。
- G520 随附 E:/xjh_work_files/work/G520/lt6911/lt6911/LT6911UXE_I2CRegisterGuide_V1.0.pdf 第 1 页将 E080–E083 标为固件版本四字节，E080/E081 稳定值 0x2604 与正常机 0x2607 只是前两字节的差异。物理 ID 在 E100/E101，文档流程先选 E0 写 EE=01，选 E1 分别读 00/01（预期 21/02），回 E0 写 EE=00，指南建议读到正确 ID 后复位。Linux 上游 lt6911uxe.c 也使用 E100 和 0x2102。已核对 PDF 表格，故障机真实物理 ID 和完整 fw version 尚未做有状态读取。
- G520 随附 LT6911UXE_U2_Datasheet_R1.1(1).pdf 第 12 页图 8.6.1 给出 VCC33_IO 与 VDD 之间小于 100 ms，双电源稳定后 RST_N 保持低至少 10 ms，图标 >10 ms。此为 UXE_U2 的规格，前节 LT6911C 的 <10 ms 不套用。未在板端测量。
- 直接故障为当前 P2 控制驱动把固件版本前两字节硬编码校验为 0x2607，读到稳定 0x2604 后回退断电，早于视频 IRQ 和状态采样。该次失败无需以 bus dead-time 或 NACK 解释。拟议修复用物理 ID 流程取代版本硬判，记录完整版本，保留有界等待并验证 0x2604 与 0x2607 两台的图像/音频；若版本需兼容门槛，单独核对固件接口。未修改 SDK、构建或刷机。Skill 无更新。


## 2026-11-25 改用 UXE 物理芯片 ID 校验

- project_id=mt8391-main，P2/MT8189；device kernel HEAD 81cf9322，工作树已有 HDCP 状态变更，保留其调用路径。只修改 kernel_device_modules-6.1/drivers/misc/mediatek/lt6911_control/lt6911.c。系统侧基线 Android 16/API 36，vendor 侧 Android 14/API 34，ACK/GKI 6.1.145。现场诊断固件身份及 0x2604 原始证据见上节，新模块未部署至现场设备。
- 通用上电函数在 lt6911_lock 下以 E0:EE=1 开启控制、E1:00/01 读取物理 ID、回 E0:EE=0，检查 0x2102。使能、选 bank 或读取失败时也尝试退出控制模式；若只有退出失败，返回它的错误码，读错误优先保留。读成功但硬件 ID 不匹配仍断电返回 -ENODEV。E080–E083 在校验通过后仅记录启动时快照，固件未就绪可能全零；该读值和读错都不影响上电结果。保持原有有限尝试、GPIO 上电时序和视频启动流程。原厂指南建议读到正确 ID 后复位，本改动未加入二次复位，参考上游驱动的退出控制模式后继续初始化流程，需在实机验证。
- git diff --check、checkpatch 均通过。临时 GCC/I2C 模拟测试执行了源码中的芯片 ID helper，检查总线事务顺序、成功读 0x2102、返回其他物理 ID、七个阶段分别注入 I/O 错误后的控制模式清理及 errno。未将测试写入 SDK。
- 在 Linux 执行 lunch vnd_aiot8391p2_64_bsp-userdebug、make krn_images -j32，退出 0，用时 7:03。构建日志 Y:/mt8391/outputs/lt6911-power-control/build-chip-id-20261125.log。内核侧包 Y:/mt8391/u-V7/out/target/product/aiot8391p2_64_bsp/images/krn.target_files.zip。核对其中 VENDOR_DLKM/lib/modules/lt6911.ko 与安装产物逐字节一致，含 chip ID verified、chip ID mismatch 和 firmware version at startup 字符串，modules.dep 保留 imgsensor_isp6s 对 lt6911 的依赖。模块 SHA256 b95927f97927937aa5d75f3203345ea641592ff4349cedb078959d07df33dcfd。
- 未做完整固件合包或刷机。实机验收分别检查原版本前缀 0x2604 的故障机和 0x2607 的正常机，记录 chip ID verified: 0x2102，确认 HDMI 接入有图像和音频。案例已更新，Skill 无更新。


## 2026-11-25 实机刷后核对：仍运行旧诊断模块

- 用户报告已烧录、开机并接入 HDMI IN。ADB transport 118 失效后重新枚举到 119，P2/MT8189，active slot _a，AVB locked，/vendor_dlkm 从 vendor_dlkm_a 的 verity 映射挂载。system Android 16/API 36/BP2A.250605.031.A3/202611241110、vendor Android 14/API 34/UP1A.231005.007/mp5V7134、内核 6.1.145-android14-11-gde1f86d44945。
- 实机 /vendor_dlkm/lib/modules/lt6911.ko SHA256 为 62b69bdac1d6cb667236fb7311bf929c23caf0945abf2efd1178fed5874f0565，与旧 out_load_lt6911_id_diag_20261124 一致。本次启动 6.313243 s 和热插入 66.779141 s 均走旧版 0x2607 校验，稳定读回 0x2604 并报 -19。状态 VIDEO=0x00、SIZE=Unknown、MUSIC=0x00。
- 对照服务器根 out_load/super.img，实际解包 vendor_dlkm_a 后 lt6911.ko SHA256 为 b95927f97927937aa5d75f3203345ea641592ff4349cedb078959d07df33dcfd，与同目录 target_files.zip 及新 krn.target_files.zip 一致，含 chip ID verified 字符串；super.img SHA256 为 c1aec14781f4e3dfd7db31db6e870637659c0ab61295495e90ae8e266caa2417。
- 本次实机部署核对未通过。用户当次选择的文件、已写分区及刷机工具回执未知。下一轮使用根 out_load 对应的刷机配置，核对 super 分区实际写入，再比对设备模块哈希和 0x2102 校验日志。未再次刷写、未变更 SDK，修复版图像/音频仍待实测。仅更新案例，Skill 无更新。

- 用户随后确认本次选错固件。修复版实机验证待正确镜像启动后执行。

## 2026-11-25 用户验证：故障机 HDMI IN 画面恢复

- 用户在前一轮误刷后重新接入 HDMI IN，随后反馈已能正常显示 HDMI IN 源画面。原故障机的 HDMI IN 图像验证按用户反馈通过。未收到音频、重复插拔或多轮冷启动结果。
- 本轮 ADB transport 121，P2，slot _a，system Android 16/API 36/BP2A.250605.031.A3/202611241110，vendor Android 14/API 34/UP1A.231005.007/mp5V7134，内核 6.1.145-android14-11-gde1f86d44945。/proc/modules 显示 lt6911 已加载，模块大小 28672，前一轮旧版为 24576；/proc/interrupts 记录 lt6911-video 已触发 2 次，旧版失败现场为零。
- 本轮 ADB shell 为 uid 2000，dmesg、sysfs 状态和模块文件读取被拒绝，logcat kernel buffer 无可读数据。未提权或改变设备配置。实机模块 SHA256 和 chip ID verified: 0x2102 日志待取证，当前图像通过来自用户现场观察。音频未验证。仅更新案例，Skill 无变化。


## 2026-11-25 故障机图像和音频实机验收通过

- 用户确认故障机 HDMI IN 有正常画面和声音，并自行开启 root ADB。使用枚举确认的 transport 122 只读检查。P2/MT8189 slot _a，system Android 16/API 36/BP2A.250605.031.A3/202611241110，vendor Android 14/API 34/UP1A.231005.007/mp5V7134，内核 6.1.145-android14-11-gde1f86d44945。
- 实机 /vendor_dlkm/lib/modules/lt6911.ko SHA256 为 b95927f97927937aa5d75f3203345ea641592ff4349cedb078959d07df33dcfd，与新内核包和根 out_load/super.img 解包模块匹配。已加载模块的 GNU Build ID 为 bf4527063d482d5b2765555a97f881d5831082f8，与构建产物一致。
- 驱动状态 LT6911_VIDEO=0x03, LT6911_SIZE=3840x2160, LT6911_MUSIC=0x01，视频 IRQ 已触发 2 次。系统状态与用户看到图像、听到声音的反馈一致。当前代码只有完成 0x2102 校验且退出 I2C 控制模式后，才启用视频 IRQ 和采样，故据运行分支推断该校验已通过。当前 dmesg 最早保留启动后 233.573654 s，未直接捕获启动时 chip ID verified 打印，未要求额外插拔或重启。
- 本样本通过范围为原故障机上的当前 HDMI IN 画面和音频。未验证正常机 0x2607 前缀的回归、多轮插拔、休眠恢复或冷启动稳定性。未改变用户开启的 ADB root 状态。仅更新案例，Skill 无更新。

