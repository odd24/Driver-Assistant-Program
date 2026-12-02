# MT8391 P2 MMI 用 tinycap 分轨采集 MIC 和 DL2

- project_id：mt8391-main
- 日期：2026-11-25
- 源码基线：Y:\mt8391，b manifest mt8391-b-V4.32，u-V7 API 34 vendor 与 6.1.145 device kernel。
- 实机：aiot8391p2_64_bsp，ADB 0123456789ABCDEF，system Android 16/API 36，vendor Android 14/API 34，内核 6.1.145-android14-11-gde1f86d44945，fingerprint alps/vnd_aiot8391p2_64_bsp/aiot8391p2_64_bsp:16/BP2A.250605.031.A3/mp5V432:userdebug/test-keys。

## 路由与命令

- 实机 /proc/asound/pcm 显示 card 0 device 21 为 Capture_9。mt8189-mt6359p.c 将它接到 UL_CM0，Playback_2（device 2）接到 DL2。
- 设备 /vendor/etc/audio_device.xml 与源码 u-V7/device/mediatek/mt8189/audio_device.xml 的 CAPTURE_CM0_FROM_ADDA 和 CAPTURE_CM0_ECHOREF_FROM_DL2 声明分轨。主模拟 MIC 使用 PGA_L_Mux=AIN0、ADC_L_Mux=Left Preamplifier、UL_CM0_CH1 ADDA_UL_CH1=1。实机 MISO0_MUX=UL1_CH1、UL_SRC_MUX=AMIC。DL2 通过 UL_CM0_CH3 DL2_CH1=1、UL_CM0_CH4 DL2_CH2=1 接入。CM0_UL_MUX 选 CM0_8CH_PATH 使能多路，tinycap 实际请求 4 通道即可。
- 每个 tiny 工具使用 su 0 直接调用。普通 shell 账号读不到混音器，su 0 sh -c 包住整段在本机也不能打开 mixer。
- 短测命令参数：su 0 tinycap /data/local/tmp/mmi_mic_system.wav -D 0 -d 21 -c 4 -r 48000 -b 16 -T 10。测试前置路由仍需配置，结束恢复原值。

## 实机结果

- 3 秒录音实际生成 143360 帧、48 kHz、16 bit、4 通道。裸 tinyplay 未给 DL2 设置播放 backend 时，内核报 no backend DAIs enabled for Playback_2，CH3/4 为零。
- 临时打开 ADDA_DL_CH1/2 到 DL2_CH1/2 作为播放 backend，用 tinyplay 向 device 2 播放 48 kHz 32-bit 合成测试音，左右分别为 997 Hz 和 1499 Hz。录音 CH1 峰值 300，记录到 MIC 环境输入；CH2 全零；CH3 峰值 3500、检出 997 Hz；CH4 峰值 2500、检出 1499 Hz。临时测试文件已清理，mixer 已恢复。
- 内核历史日志也有 DL2 48 kHz 播放记录。当前实测覆盖 DL2 数字回采和主 MIC 输入。MMI APK 的实际播放路径及现场录音待用 APK 验收。最小验收动作是在 MMI 实际播放时录一份 WAV，独立试听 CH1 与 CH3/CH4。近场外放会被 MIC 拾取。
- 无 SDK 改动、构建或通用 Skill 更新。结论适用于当前板型和 DL2 路由。

### 用户 WAV 与 DL3 修正

- 用户 WAV 为 360448 帧（7.509 秒），48 kHz/16 bit/4 通道，SHA256 1F364978BF572412866A18FED6636797A5349E055EA2635E41971D3BF7D4591E。CH1 首秒峰值 400，其余各秒峰值 3，未确认有效人声。CH2、CH3、CH4 逐样点全零。
- 同版同 ADB serial，transport_id 94。内核侧 VUL_CM0 2551.181–2558.630 秒；DL3 2541.547–2564.378 秒覆盖该窗口，DL2 在 2542.643 停止，2563.371 才再次开始。录音时的播放走 DL3，旧 DL2 回采取不到该流。采样阶段 codec 日志显示 ADC_L/Mic Bias 0/MTKAIF 启动。
- 新路由：DL3 左右接 HW_SRC_0_IN_CH1/2，HW_SRC_0_OUT_CH1/2 分别送 UL_CM0_CH1/2，ADDA_UL_CH1 改送 UL_CM0_CH3，CH4 留空。关闭旧 DL2 及 CH1 MIC 控件。PCM 仍为 -D 0 -d 21 -c 4 -r 48000 -b 16，CM0_UL_MUX=CM0_8CH_PATH。源码依据 mt8189-dai-src.c:1185-1186 与 mt8189-afe-pcm.c:2728,2744-2745。
- 实机直灌 DL3（tinyplay -D 0 -d 3、48 kHz/32 bit、左右 997/1499 Hz）通过；新 WAV CH1/2 峰值 3512/2514 且各自检出指定频率，CH3 峰值 327，CH4 全零。
- 实机 Android VLC 播放 4 秒双频 WAV 复验。内核确认 DL3 在采集中启动，抓得 434176 帧，CH1/2 峰值 28/20 并分别检出 997/1499 Hz。CH3 峰值 322，CH4 全零。播放回采取到的电平较低，需在 MMI 实际音量下复验。房间无人配合说话，MIC 有效人声未验证。设备临时文件已清理，混音控件已恢复到本轮开始时的用户配置。无 SDK 或通用 Skill 改动。

### 第二份 WAV 与电平复验

- 用户文件 mmi_mic_system_dl3.wav，SHA256 492d520fac6e525471eecb8273596d0b2d927dd72228c6dd79803460cf9bd904，48 kHz/16-bit/4ch，299008 帧，6.229 秒。CH1/2 全程连续约 1007.19 Hz，峰值 261（-41.98 dBFS），RMS 约 184，约 99.3% 样点相等。CH3 首秒峰值 335，其余每秒峰值 2–3，未确认人声。CH4 全零。
- 同版同设备 transport_id 94。dmesg 显示 DL3 从 3058.379 到 3096.356 秒，覆盖 VUL_CM0 3085.094–3091.324 秒。路由控件已正确开启。AudioService 扬声器 STREAM_MUSIC 1/15、未静音；PGA1 Volume=0（0 dB），codec 驱动 capture_tlv 每档 6 dB、设备允许 0–4。
- 使用 VLC 播放同一 997/1499 Hz 参考 WAV 进行 A/B。同一路由，媒体音量 1 时 CH1/2 峰值 28/20，媒体音量 8 时为 313/224，约 +21 dB。MIC PGA 档位从 0 调到 4（+24 dB），CH3 启动瞬态峰值从 315 到 1830，但后续未检出播放测试音，也未进行人工说话验证。ADC/Mic Bias 已启动，当前无法仅凭数字瞬态确认 MIC 声学链路。
- 设备音量和 PGA 均恢复原值，测试文件已清理。由附件 CH1/2 生成 outputs/mmi_system_dl3_playback_amplified.wav，数字放大约 36 dB 供标准双声道播放器试听，原 WAV 未修改。下一步保留 DL3 路由，提高媒体音量与 MIC PGA 后现场对主 MIC 讲话并确认 CH3。无 SDK 或通用 Skill 修改。

### 提高播放音量后的用户 WAV 与 MIC 路径分流

- 新附件同名，SHA256 b35b9aa9e3a0acd094ec12a5a0741b4a62b8612714f0b06ae9cfe08e2a5ca046，48 kHz/16 bit/4ch/548864 帧（11.435 秒）。CH1/2 前约 8.5 秒为测试音，峰值 3036（-20.7 dBFS），比上一份 261 高 21.3 dB。CH3 起录头半秒峰值 329，随后峰值不超过 4（约 -78 dBFS）；无可确认人声。CH4 全零。
- 同一 P2 fingerprint/kernel，transport 96；现场读取媒体音量 8、PGA1 Volume 0。VUL_CM0 3486.503–3497.890，DL3 在 3476.856 启动，3495.846 停止。系统声 DL3 回采在用户复测中通过。
- G520 TV10 原理图 PDF 第 27 页 75_ES7210、P2 DTS 及实机 sysfs 对照：2-0040 和 2-0043 均已绑定 es7210，机器驱动 I2SIN0 BE 绑定 ES7210 并把物理 TDM 固定为 8 槽。既有 WAV 的 CH3 取的是 MT6359P AIN0 内部 ADC，未覆盖外置 ES7210 麦阵。
- 实机 tinycap -D 0 -d 28 -c 8 -r 48000 -b 32 -T 2 成功，90112 帧，内核实际启动 ES7210 和 I2SIN0。CH3–CH7 存在非零值，CH4/CH5 有满幅码值。未做近讲，不能把非零或满幅认定为语音，也未确认实际语音槽位；下一步关闭外放，在麦阵前讲话，单独验证 d28 的有效槽位，再确定同文件聚合方案。测试文件已删除，无 SDK 或 Skill 更新。

### ES7210 用户 WAV 定位有效 MIC 槽位

- 附件 mmi_mic_es7210.wav，SHA256 4e3dc48be0f613cff1553134cd37900d99001c5bb8e57baff0667fd034b432db，48 kHz/32-bit/8ch/229376 帧（4.779 秒）。CH3 无削波，峰值约 -3.7 dBFS，0.6–3.6 秒多个片段检测到约 135–162 Hz 的变化基频，且有明显语音包络。CH1/2/8 为零，CH4/5 长时间高能且有削波，CH6 约 -87 dBFS，CH7 电平近乎恒定在 -37 dBFS，未据此认定其他槽位具有可用语音。
- 输出 outputs/mmi_es7210_ch3_mic.wav，将原 CH3 无额外增益转换为 48 kHz/16-bit 单声道供试听。保持原附件。
- 相同实机 fingerprint/kernel，ADB transport 96。用户文件关联 ETDM_IN0 3883.057–3887.793 秒，I2SIN0 BE forced 8 channels。另在未播放系统测试音时验证并行启动 d21 和 d28，均成功生成合规 WAV，分别为 143360 和 139264 帧；内核触发起点 4023.664101 与 4023.818702 秒，相差约 155 ms。仅验证并行采集，没把不同轮录音当成同步素材。后续若交付单 WAV，需从同轮采集提取 d21 CH1/2 和 d28 CH3，并验证起点对齐。当前源码中 UL_CM0 未暴露 ES7210 TDM 第 3 槽的直连控件。
- 无 SDK 或通用 Skill 更新，设备并行探测临时文件已删除。

### 2026-11-26 双 PCM 采集与单 WAV 合成

- 复核 UNC 源码中 DL3 → HW_SRC_0 → UL_CM0 与 ES7210 I2SIN0 → ETDM_IN0 的路由。今日 ADB 未枚举设备，设备证据沿用上一轮明确记录的 P2 实测。
- 新增 SDK 工作区 outputs/merge_mmi_audio.py 测试辅助脚本。输入同一轮的 system.wav、mic.wav、pcm.log，按内核两个 PCM trigger 的相对时间裁剪重叠段，输出 48 kHz/16-bit 三声道 WAV（系统左、系统右、MIC）。触发时间只用于估计相对起点，未校准 ADC/SRC 固定延迟。
- 主机使用已知通道样点和正反两种 100 ms 启动偏移，逐样点校验了声道映射与对齐结果。未完成实机同轮采集并合成验收，无 BSP/固件或通用 Skill 更新。

- 用户只需区分系统声与 MIC，合成脚本最终输出改为 48 kHz/16-bit 立体声，左声道为 DL3 L/R 平均，右声道为 ES7210 CH3。用两种 PCM 启动顺序和有差异的系统/麦克风样值逐样点校验。此次仅做主机验证，未改动 SDK 源码或通用 Skill。

- 复核最少通道数。UL_CM0 与 UL_ETDM_IN0 前端均声明 1–8 通道，ETDM_IN0 MEMIF 按 PCM 请求写入通道数，ES7210 的 I2SIN0 后端仍固定 8 槽。前后端通道数不是同一参数。d21 已绑定 CH1/2 的 DL3 路由可验证 -c 2，保留 CM0_8CH_PATH；d28 可从 -c 3 验证 CH3 布局。ADB 未连接，不能把候选参数作为实测最小值，现行采集仍使用已验证 4/8。

### 精简通道数实测

- P2 transport 134，build fingerprint 末尾 202611252116:userdebug/test-keys，system API36/vendor API34，内核 6.1.145-android14-11-gde1f86d44945。
- 并行试 2+3，5 秒的 d28 产生 622592 帧（约 13 秒）并且三个通道出现满幅，不能用于验收；约等于 8/3 的帧率比例，推断 TDM 槽位步进不匹配。该次 CM0 日志也出现 FE 请求 2、CM0 配置 3 的不一致，源码存在共享的 g_channel，启动交错是可能原因。
- d21 单独用 -c 2，临时 ADDA 播放 backend 下 tinyplay 从 DL3 注入 997/1499 Hz，左右各自检出；与 -c 4 对照结果一致。
- 确认 VUL_CM0 trigger 后启动 d28 -c 8，2+8 并行生成 192512/188416 帧（4.01/3.93 秒），CM0 配置 2，左右各自检出 997/1499 Hz。当前系统板未做人工近讲确认，8 通道布局与上次用户实测需区别。临时文件与控件恢复。合成脚本兼容 system 2 或 4 声道，主机逐样点校验通过。无 BSP/通用 Skill 修改。

### 2026-11-27 客户录音接口四项复核

- 通道口径：ES7210 d28 是 8 槽 TDM，当前用户 WAV 确认 CH3 人声，CH1/2/8 全零，其他槽位未确认为可用 MIC，不能将其他槽位声明为填充或对外承诺 2 MIC。DL3 d21 的 2 声道是 CH1 REF-L、CH2 REF-R。
- 同步：独立 PCM 的历史内核 trigger 起点差分别约 154.601 ms（4023.664101 与 4023.818702，旧版 4+8并行）及 275.491 ms（223.979332 与 224.254823，精简 2+8 顺序启动）。这些是启动差，非音频样点端到端时延。现无重复同步验收数据，不能承诺 <20 ms；可用共同宽带脉冲、多轮互相关并考虑传播距离和路径固定延迟来验证。
- 源码声明 UL_CM0、UL_ETDM_IN0、HW_SRC_0 支持 16 kHz/S16_LE，es7210/es7210.c 的 DAI formats 与 hw_params 也处理 S16_LE，I2SIN0 BE 继续固定 8 槽。只能确认驱动宣告能力。实测基准为 d21 48k/16、d28 48k/32。当前 ADB 未枚举，16k/16 原生双路和 WAV 内容未验收。
- 功放位置：mt8189-dai-src.c:1185–1186 和 mt8189-afe-pcm.c:2744–2745 给出 DL3→HW_SRC_0→UL_CM0；audio_device.xml:617–620 和机器驱动 I2SOUT0 的 ACM8625/ACM8628 codec 绑定确认扬声器功放是另一支路。当前 REF 是功放前数字数据，未覆盖功放芯片 DSP、增益/限幅和扬声器输出。
- 无设备操作、SDK 或通用 Skill 修改。

### 2026-11-30 板级回采接线复核

- G520 TV10 原理图 PDF 第 5、20、26、27 页交叉核对。第 27 页 75_ES7210 中，U7506 的 SDOUT1/TDMOUT 经 TDMIN 网络送 U7501 的 SDOUT2/TDMIN，U7501 的 SDOUT1/TDMOUT 经 I2SIN0_DI 送 MT8189。两颗 ES7210 共用 I2SIN0_MCK/BCK/LRCK。ES7210 采集链路进入 SoC 只占一组 TDM 输入。
- 第 27 页同页标出功放后模拟回采。SPK_L1±、SPK_R1± 分别经衰减及交流耦合接 U7501 MIC3/MIC4 的差分输入。另一路 SPK± 经模拟网络接 U7506 MIC1。它们与 ES7210 路径下的 MIC 信号通过同一组 I2SIN0 上传。板上 I2SOUT0 经切换电路送功放的支路是播放输出。
- P2 机器驱动 mt8189-mt6359p.c 的 I2SIN0 后端使用 DSP_A 且固定 8 槽。此前 MMI 验证的 DL3 → HW_SRC_0 → UL_CM0 则是 SoC 内功放前数字回采，不占用外部 I²S 输入。不能把 PCM 数量、TDM 槽数或历史 WAV 槽位直接解释成物理接口数。
- 本次为原理图与源码静态核对。沿用本案例的 P2 源码基线和历史实机记录。未重新连接设备，未核实客户板物料实装、功放后回采的实际槽位或电平。若需验收，播放可区分的左右测试音并逐槽分析 ES7210 8 通道原始采集。无 SDK、构建或 Skill 改动。

### 2026-11-30 采样标志位与帧同步复核

- ES7210 驱动 es7210.c:118、440–448 配置单 LRCK 的 DSP-A TDM，MT8189 的 mt8189-dai-i2s.c:1596–1614 设为对应接收格式并接收整帧时隙。按 ES7210 手册图 2g，LRCK/FSYNC 在独立引脚标识帧起点，首时隙 MSB 晚一个 BCLK；数据按固定时隙顺序发送，无每路 MIC/REF 自定义前缀或标志位。
- MMI 合成脚本 outputs/merge_mmi_audio.py:61–69 将 DL3 左右平均值写入 WAV 左声道、ES7210 CH3 写入右声道，以标准 16-bit 双声道 PCM 交错存储，无自定义标志位。此次为静态协议和源码复核，无新实机波形及功放后 REF 槽位验证。无 SDK、构建或 Skill 改动。
