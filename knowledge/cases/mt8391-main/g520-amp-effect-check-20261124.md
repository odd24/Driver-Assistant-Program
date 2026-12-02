# G520 P2 功放输出功率测试前的音效核对

- project_id：mt8391-main
- 日期：2026-11-24
- 检查范围：Y:\mt8391 当前工作树，b Android 16/API 36 system 基线，u-V7 Android 14/API 34 vendor 基线，ACK/GKI 6.1.145。ADB 未枚举设备，本次设备身份、实际镜像版本及效果状态未知。
- 用户需求：测 1 kHz 功放输出功率前，在现有镜像上关闭可关闭的音效，避免改代码。

## 源码证据

- u-V7/device/mediateksample/aiot8391p2_64_bsp/ProjectConfig.mk:51,57–58 选择 smartpa_acm_acm86xxx，MTK_BESLOUDNESS_SUPPORT=no。
- 同目录 device-vext.mk:38–40 打包两款 G520 ACM DSP tuning 固件。kernel_device_modules-6.1 的 aiot8391p2_64_bsp.dts 包含 acm8625p.dtsi，节点分别指定 g520_8625s 和 g520_8628。
- sound/soc/codecs/acm8625p/acm8625p.c:308 的 codec mixer 只注册 Master Playback Volume，约 375–380 行在 DSP 启动时写入板级或默认参数。检查到的 codec 控件未提供 DSP bypass。
- b/packages/apps/MusicFX/src/com/android/musicfx/ActivityMusic.java:282–302,354–369 依据调用包和 session 打开面板并控制该包的 global_enabled。应从测试播放器入口操作，直接从 shell 拉起可能因无调用包而退出。
- b/frameworks/av/services/audioflinger/Effects.cpp:514–527 输出 Effect 状态。播放时检查扬声器输出线程的 Effect Chains、播放 session 与 output mix session 0，可核对 AudioFlinger 可见音效。该结果无法覆盖播放器内部处理或功放芯片 DSP。

## 结果与验证边界

建议用播放器音效总开关关闭增强，播放本地 1 kHz WAV 时执行 adb shell dumpsys media.audio_flinger，核对相关链路的 Enabled。若要确认芯片 DSP 真正旁路，需要适用该芯片和固件的厂商测试模式或厂商工具，当前未确认有可用入口。没有运行设备写操作、测功率、修改 SDK 或更新 Skill。实机方法未执行。
