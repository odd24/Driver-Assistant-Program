# HDMI IN 本机扬声器音量
project_id：mt8391-main。源码参考基线为 MT8391/MT8189，Android 16 system（mt8391-b-V4.32）、Android 14 vendor（u-V7）、ACK 6.1.145。本次实机板型、镜像版本和 fingerprint 未核实。
2026-11-26 当前对话用户实测：HDMI IN 由本机喇叭出声，信号源可调响度，本机调音量时响度无变化。本机播放音乐时进入 HDMI IN，原音乐不再可闻。未取得音频路由日志。
待区分：模式切换时播放器暂停、静音或输出路由切换。观察本机音量条是否变化及调至零时输入声音是否消失，以区分按键处理和播放增益问题。未修改源码，根因未验证。

## 2026-11-26 零档复现与只读诊断
用户确认零档响度不变。在线 P2 system 16/36，BP2A.250605.031.A3/202611241110，vendor 14/34，kernel 6.1.145-android14-11-gde1f86d44945。adb shell dumpsys audio：STREAM_MUSIC speaker=0、Muted=true。dumpsys media.audio_flinger 显示所见播放线程 standby、所列音轨无活动。LT6911 sysfs 报告 3840x2160、VIDEO=0x03、MUSIC=0x01。tinymix 显示 ACM8625 和 ACM8628 Master Playback Volume 均为 110 110；该值来自驱动缓存。TV10 20260921 原理图图纸 28、73 显示 HDMI I2S/本地 I2SOUT0、BCT4699 及 SPK_I2S 至功放。当前首要判断为 HDMI 硬件直通绕过媒体流增益。acm8625p_vol_put 仅在 is_powered 时立即刷新。各功放对 HDMI 实际声道的控制、掉电状态、板上选件与原理图一致性尚未通过写控件或测量验证。未修改 SDK 或设备配置。

## 2026-11-26 双功放独立衰减试听
证据来源为本次对话用户在逐路测试后的反馈：“两路都有变化，调低声变小，恢复声音变大”。测试指导为 HDMI 持续出声时分别对 ACM8625、ACM8628 的 Master Playback Volume 从 110 110 调到 90 90 再恢复；当前源码表对应 0 dB 到 −20 dB。结果为用户试听确认两路均能控制 HDMI 播放响度。未测各自覆盖的物理单元、频段、零档静音及 Android 音量联动；后续应将两路纳入 HDMI 音量控制，保留各自基准增益并验证退出 HDMI 后本地播放。未实施修复。
源码补证：mt8189-mt6359p.c 同时管理 ACM8625 HDMI IN 和 ACM8628 HDMI IN；acm8625p_hdmi_event 维护每颗功放的 hdmi_active，refresh 在 HDMI active 时忽略本地 DAI mute。可复用现有 DAPM 状态独立应用 HDMI 音量及静音。此为拟议设计，尚未实施验证。
客户反馈参考驱动有 HDMI IC 音量节点，尚未提供补丁。G520 图纸标注 LT6911UXE_U2；本地 LT6911UXE_I2CRegisterGuide_V1.0.pdf 列出了 audio ready/disappear 和 Audio_FS_Value（采样率），未找到可写音量档位；U2 datasheet R1.1 确认 I2S 输出。当前 202611241110 实机 lt6911_ctrl 类中仅同名状态节点，读数无信号；SDK 对应 store 为兼容空实现。客户 IC/固件及节点写入目标未知，未测试桥片增益。

## 2026-11-26 R716 历史固件 HDMI 音量节点

- 离线样本：\\192.168.16.22\firmware\MT8391-16.0\G520\MT8391_A16_R716_OTA_AUTO_userdebug_20260903-1522，包名标识 Android 16 userdebug，模块 vermagic 6.1.145-android14-11-maybe-dirty，system/vendor build.prop 未独立核实。该样本与上文实机及当前 P2 源码分开取证。
- DTBO 表项 0 的 fragment@55 应用于 i2c2，含 acme,acm8625s@0x2d 与 acme,acm8628@0x14。super.img 的 vendor_dlkm_a 含这两颗功放及 elink_lt6911uxe.ko，modules.load 第 31、32、58 行。acm8625s.ko SHA256 为 62712D8D2F990B9963D0D3287CD5CC6833FE9B0CB9D8744BE82EE33FB1F32CAD。
- ACM8625S probe 的 sysfs_create_group 注册 acm8625s_debug，hdmi_volume 属性权限 0644。show（.text+0x179c）打印缓存档位，初始化为 5。store（.text+0x17dc）使用 sscanf %d，接受 0–10，始终返回 count。有效值更新缓存，只在 HDMI-active 状态立即通过 regmap 写相同字节到 0x0F 和 0x10。未检查 regmap 写值的错误。档位映射 00 60 78 90 A0 A8 B0 B8 C0 C8 CF。缓存无持久存储。
- acm8625s_hdmi_switch(1) 在需要时给功放上电并加载配置，然后应用 HDMI 档；退出 HDMI 时使用独立的普通音量档位恢复 0x0F/0x10，按本地功放状态处理静音或掉电。桥驱动 hdmi_in_audio_switch 同时切换 ACM8625S 与 ACM8628；后者具有独立的 acm8628_debug/hdmi_volume，档位范围、默认和映射一致，两个 sysfs 写入各自生效。
- 已交叉核对设备树、ELF 重定位、ARM64 指令及查表字节。未刷 R716、写设备节点或测量 0 档静音及各档 dB，未定位 R716 里调用这些 sysfs 的上层应用。更新原案例，无 Skill 更新。

## 2026-11-26 P2 实现 hdmi_volume

- 基线：kernel g520 HEAD a4d98c3b4c00be5fd658033c80b1c2dc3dc60e0d，另有本次 acm8625p.c 修改。在线旧镜像为 aiot8391p2_64_bsp，system 16/36、vendor 14/34，fingerprint alps/vnd_aiot8391p2_64_bsp/aiot8391p2_64_bsp:16/BP2A.250605.031.A3/202611241110:userdebug/test-keys，kernel 6.1.145-android14-11-gde1f86d44945。确认两个 I2C 设备目录存在。
- P2 i2c2 上的 ACM8625P 0x2d 和 ACM8628 0x14 共享 acm8625p 驱动，均配置 acme,hdmi-audio-keepalive。新增 /sys/bus/i2c/devices/2-002d/hdmi_volume 与 /sys/bus/i2c/devices/2-0014/hdmi_volume，独立缓存，默认 5，沿用 R716 0–10 档和寄存器查表。输出为 hdmi_volume: N；无效输入及即时 I2C 错误显式返回错误。
- 复用 DAPM 状态、DSP 启动和现有互斥锁；上电且 HDMI active 时写页 0 的 0x0f/0x10。首次覆盖前保存每颗功放原左右声道增益，退出或 DAC 进入停播状态时恢复，保留项目原有 DSP Master Playback Volume 控制，不修改 DTS、模块装载清单或上层服务。
- git diff --check 和提取源码的 mock 测试通过，覆盖全部 11 档、掉电和 HDMI 非活动缓存、非法输入、I2C 错误、恢复重试与双实例独立性。未刷机或在带新版模块的板上实测；0 档实际静音、档位听感、切回本地播放、上层读取域写权限待验证。沿用现有 Skill，无 Skill 更新。
- P2 userdebug 远端 make krn_images -j32 成功（06:52），日志 /tmp/mt8391-hdmi-volume-build.jzo8SA。krn.target_files.zip 内 VENDOR_DLKM/lib/modules/snd-soc-acm8625p.ko 与暂存模块字节一致，含 hdmi_volume 回调，modules.load 第 36 行加载。模块 SHA256 371518a8fa0180fe0c1aaa6ed0f56f850808302d8569369519dfa7b627b344cb。
