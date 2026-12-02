# G520 最高亮度 PWM 上限
project_id: mt8391-main

2026-12-02 静态核对。Y:/mt8391，Android 16 system / Android 14 vendor / kernel 6.1.145，P2。当前实机身份和镜像未核对。用户反馈最亮时电流偏小，测点和数值未知。

u-V7/kernel/kernel_device_modules-6.1/arch/arm64/boot/dts/mediatek/aiot8391p2_64_bsp.dts 的 backlight 节点配置 9090 ns、范围 163..1555、满量程 2047。drivers/leds/leds-mtk-pwm.c 按范围映射非零亮度，最高约 76%。G520 TV10 20260921 图纸 PDF 第 23 页 U6910 为 BIT3368。80% 对应 1638，仅为待测值。核对实际波形、灯串电流与屏规格后再定上限。未修改 SDK、编译或实测。
后续实测准备：用户改为 <163 1834>，P2 m -j24 dtboimage 完成，overlay 合并通过，最终 dtbo.img 反编译为 <0xa3 0x72a>，SHA256 016baead68515e996a255c25384190ea573f48df3526076f3c97856a0ac8601a。设备 0123456789ABCDEF、构建 202611301049、槽 A、locked/green/enforcing。当前启动 vbmeta digest 与 out_load 已有发布包一致，其 dtbo 描述符属于旧镜像。未刷写，亮度、电流未验证。
2026-12-02 16:28 完成实机刷写。以保存的 1834 DTBO 为输入，在隔离目录执行 MTK sign_flow.py 生成 67408 字节 dtbo-verified.img，再按发布包 META/misc_info.txt 添加 AVB footer 并生成根 vbmeta。与设备基线相比，根描述符仅 dtbo 的 salt/digest 改变。avbtool verify_image 通过。最终 dtbo.img SHA256 e4ebff6690f99713ac31b0c8db8bda8d89e3ede9204da6af8957ec936b27bbd7，vbmeta.img SHA256 be14e7ab2ad6b25b1b3f0109e0ab6001cec19aae890fdb9e2078ebb1ecb61af3。SP Flash Tool V6 Download Only 仅写 vbmeta_a、dtbo_a。日志 C:/ProgramData/SP_FT_V6_Logs/SP_FT_V6_Dump_12-02-2026-16-28-06/QT_FLASH_TOOL_V6.log。序列号 0123456789ABCDEF，系统 36、vendor 34、6.1.145。A 槽启动完成、locked/green，设备根链摘要与新包一致。运行时 DT 属性为 00 00 00 a3 00 00 07 2a。读取后恢复 adbd shell 身份。未实测波形、亮度或灯串电流。
