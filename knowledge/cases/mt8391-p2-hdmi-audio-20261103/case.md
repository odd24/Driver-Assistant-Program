# MT8391 P2 HDMI 输入无声：初步只读诊断

日期：2026-11-03（Asia/Shanghai）。状态：未解决，尚未确认采样时为用户故障复现场景。
用户要求：先分析，不修改代码。未构建、刷机、切 mixer、修改属性、提权或改变设备配置。

## 版本和证据
- ADB 连接产品：vnd_aiot8391p2_64_bsp / aiot8391p2_64_bsp。
- 实机 system Android 16 / SDK36，vendor Android14 / SDK34。
- fingerprint：alps/vnd_aiot8391p2_64_bsp/aiot8391p2_64_bsp:16/BP2A.250605.031.A3/mp5V432:userdebug/test-keys。
- kernel：6.1.145-android14-11-gde1f86d44945。
- 工作区：Y:/mt8391；源码是否与已刷产物完全匹配未知。
- 本目录 audio_policy.txt、audio_flinger.txt、device_identity_and_access.txt 为只读快照。设备时钟与客户端日期不同，不能用日志墙钟认定构建日期。

## 事实
1. lt6911_control/lt6911.c 仅管理桥接电源、读取 E0:84 和视频尺寸、发 uevent、提供状态 ABI；没有 ALSA PCM 注册或音频转发代码。
2. LT6911_MUSIC 由 type==3 生成，不是 PCM 数据非零或喇叭输出的证明。type/尺寸任一为零时状态被清零；寄存器语义仍需匹配桥接固件资料。
3. P2 DTS 给 LT6911 和 sound 共享 i2s-3v3 regulator，GPIO127。仅从源码不能确认设备实际供电或 mux 选通。
4. 实机策略从 /vendor/etc/audio_policy_configuration_a2dp_offload_disabled.xml 加载。声明 AUX Digital In/AUDIO_DEVICE_IN_HDMI，但 available inputs 只有内置主/副麦与 remote submix。Inputs(0)，Audio sources(0)，四条 patch 均为 mix->Speaker；没有 HDMI 输入通路，输出均 standby。
5. mt8189 HAL Android.mk:569 使用 MTK_AUDIO_HDMIRX_I2S_SUPPORT 控制采集文件编译；AudioALSAStreamManager.cpp:1589 同宏控制 HDMI handler。P2/P3 ProjectConfig.mk 和本次检查的相关产品配置未发现赋值；尚未用最终编译命令/二进制确认启用状态。
6. AudioALSACaptureDataProviderI2SHDMI.cpp:81 固定实际采集为48kHz/S16/2ch，112-113明确注释针对 MT8391P3V3+D11，使用 I2S1_TO_CAPTURE5；不能未经接线确认复用到P2。
7. 普通 shell 读取 LT6911 sysfs、/proc/asound、dmesg、regulator_summary 被拒绝。未主动提权。

## 推断
优先怀疑 HDMI 输入连接通知、采集启用和播放转发链路尚未建立，HAL 功能开关/板型路由也需检查。当前没有证据认定 LT6911 芯片坏、I2S 电气故障、功放损坏或 Android16/14 兼容性为根因。硬件可能有直接送功放的旁路，原理图未知，不能用 Android 无输入流排除硬件直通方案。

## 下一条最小验证动作
确认连接设备就是故障板、HDMI画面正常与否、期望喇叭/耳机、本地播放结果；保持源播放时同步读取已授权可读的 LT6911 状态和音频策略。若走Android采集播放，先确认输入连接与采集触发；若硬件直通，先拿原理图核对BCT4699选择与功放使能，再测LRCK/BCLK/DATA。不可仅靠MUSIC=1或画面正常认定音频通。

## 修改与验证
SDK修改：无。构建目标与产物：无。实机只读快照完成；无录音、示波器、播放对照或修复验证。未创建/晋级可执行Skill。

## 用户补充证据与结论修订
用户确认：HDMI源正在播放音乐，画面正常；P2板单独接收HDMI时不出声；P2板打开一个音频后，HDMI源音乐会从P2出来。该证据优先于最初基于无输入流的推断。

新增源码事实：
- mt8189-mt6359p.c:623-626 将 I2SOUT0 playback backend 关联 ACM8625P 与 ACM8628。
- codecs/acm8625p/acm8625p.c:328-340 仅在本地PCM START/RESUME/PAUSE_RELEASE时 schedule_work；do_work:355-379 初始化DSP，置is_powered并refresh进入PLAY。
- 同文件:382-413 在DAPM PRE_PMD时将功放设为HIZ；442-455的mute_stream跟随本地音频流状态更新软静音。
- 同文件:523-550在probe时打开DVDD/PVDD、释放PDN，因此当前源码不能把本地播放前无声简单断言为功放电源GPIO未拉高。应优先区分DSP未启动、HIZ/softmute和时钟。
- LT6911上电仅持有共享mux regulator，没有通过上述功放驱动建立HDMI播放会话。

修订后的首要假设：HDMI与本地音频共享功放，而功放启动/解除静音与DAPM播放生命周期只跟随本地PCM；HDMI独立播放未保持功放DSP/PLAY状态。用户现象与此高度吻合，但没有实机寄存器/时钟对照，仍不能排除本地播放补齐BCLK/LRCK或mux供电/选通。Android没有HDMI输入流不能再单独当作根因；硬件直通可能无需Android采集。

下一最小验证：HDMI持续播放，比较本地音频关闭、开启、停止后等待三状态；观察停止后HDMI声音是否消失，并在已授权访问条件下同步比较两颗功放PLAY/HIZ/softmute、DAPM、I2S BCLK/LRCK和mux供电选通。寄存器读取需避免自行切页干扰驱动，不直接使用i2c写命令。未执行此区分实验。

## 用户补充：本地播放停止后的时钟测量
用户报告：P2本地音乐停止后，BCLK、LRCK会在1秒内停止。该测量为用户报告，未由代理直接观察；实际测点、两颗功放覆盖情况、频率和LT6911端时钟对照未知。

该证据确认最小修复不能仅保持功放PLAY或绕过HIZ，必须同时保证HDMI播放所需的I2S时钟持续到达功放。与本地PCM关闭后的输出通路释放高度吻合，但不能凭此单独认定时钟源一定为SoC，仍需区分源端停钟和mux断路。修复方向为板级统一保持HDMI输出通路：有效HDMI会话持有正确时钟、mux及功放DSP/PLAY状态；本地PCM停止不能释放仍被HDMI使用的资源。HDMI失效/拔出且无本地需求时再关闭。若当前硬件依赖SoC提供时钟，可评估复用现有hostless/dummy I2S通路，但必须核实该路径真实驱动的时钟/数据和功放启停回调，不能盲目开启或令两端同时驱动时钟。

当前用户仅反馈测量结果，未授权实施新修改。本轮仅更新案例；未写SDK、未构建、未操作设备配置。两模式方案不属于当前最小修复的必要内容。

## 用户授权实施后的源码修复与构建结果
用户明确要求“给出修改方案并执行修改”。实施最小独立出声功能，不实现之前讨论的两模式接口或混音。

修改8个源码/配置文件：LT6911驱动和头文件（缓存状态阻塞notifier）、MT8189 machine（P2独立DAPM时钟路径/状态工作/PM和卸载保护）、AFE头文件及I2S驱动（复用正常48kHz/32bit/stereo/256fs配置，运行中不重编程）、ACM862x驱动（独立HDMI IN源、复用DSP启动、保持DAC和绕过本地流软静音）、P2 DTS和acm8625p.dtsi（3处opt-in）。新增Documentation/mt8391-hdmi-audio-keepalive.md说明范围、构建和验收。跟踪源码diff保存为implementation.patch；文档在工程内。

已确认SSH用户xiejihua，项目Linux路径/raid0/xiejihua/mt8391。实际Git project为u-V7/kernel。Windows映射Git曾报dubious ownership，仅使用一次性safe.directory只读检查，未写全局配置。后续在Linux project内检查；不触碰既有其他变更。

验证：
- git diff --check通过；checkpatch 0 errors / 0 warnings，532行检查。
- Linux增量构建vnd_aiot8391p2_64_bsp-userdebug：make vnd_images krn_images -j16，退出0，build completed successfully，15:42。日志u-V7/hdmi_audio_build.log。
- 构建期间check_kernel_config.py出现IndexError；旧build_u.log和build_vndk.log也有同样异常。脚本未修，故不能把退出0表述为配置检查全项无异常。
- 最终config确认LT6911_CONTROL、SND_SOC_ACM8625P、SND_SOC_MT8189_MT6359P均为m。
- vendor_dlkm/lib/modules/modules.dep包含machine->lt6911/AFE依赖，modinfo校验vermagic为6.1.145-android14-11-gde1f86d44945。
- 对最终dtbo.img解析FDT，声卡mediatek,hdmi-audio-keepalive共1处，两颗功放acme,hdmi-audio-keepalive共2处；编译overlay也已反编译核对。
- vnd.target_files.zip和krn.target_files.zip中4个变更模块逐字节匹配安装目录产物，见packaging_validation.txt。已确认两包均含DTBO。
- 产物目录u-V7/out/target/product/aiot8391p2_64_bsp/images/，本次未做pac合并到out_load，未刷机、未热插模块或更改运行设备。

尚未验证：冷启动仅HDMI出声、停止本地播放后BCLK/LRCK保持、拔插/信号失效/休眠恢复、实际mux与时钟电气连接；先以48kHz stereo PCM验证。valid video用于资源保持，不等同于已证实audio lock；任意源采样率和压缩编码不在本次实现范围。案例仍为“源码与构建验证通过，实机修复待验证”，没有晋级正式可执行Skill。
