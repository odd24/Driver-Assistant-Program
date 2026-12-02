# UMS9360 STK3BCX 客户评审复核

2026-12-01，QogirL8_CH / ums9360_1h10。客户文档日期 2026-11-30。本次只读核查当前工作区、历史构建输出和一台 ADB 设备。未改源码、未刷机、未写标定。

## 设备观察

Android 16 / Vendor 15，系统显示版本 Lyra_20260728，Vendor AP3A.240905.015.A2，内核 6.6.98-android15-8-4k，活动槽 _a。adb shell dumpsys sensorservice 显示 prox_stk3bcx（0x6c）和 light_stk3bcx（0x05、唤醒 0x69）。PS 最近 30 条历史事件首字段全部为 0.00，框架时间 01:45:23.432 至 01:45:29.078。ALS 历史中可见 591.00、591.50、592.50、592.88 lx。采集时无法确认历史事件对应的遮挡、照度或标定状态。PS 框架事件的其余两列不能当作芯片 raw。普通 shell 读取 /sys/class/sprd_sensorhub/sensor_hub/raw_data_ps 和 version 返回 Permission denied。缺运行 MCU 镜像摘要、寄存器回读、工装距离及照度参考。

## 逐项判定

编号沿用客户正文。PS 行号为 sensor_driver_proximity_stk3bcx.c，ALS 行号为 sensor_driver_light_stk3bcx.c。

| 项 | 判定及修订 |
|---|---|
| 1 共用初始化 | 成立。默认同为 I2C_0 / 0x48。ALS 表以掩码 0x70 将 0x4E 的 C 通道设为 512×，PS 表对该地址全字节写零，设回 1×。历史 map 的 ALS/PS 入口为 0x2a084/0x2a08c，base_sensor_device.c:69 按地址递增调用。ALS 开启了软件 AGC，enable 读取 0x02 的 RGB 增益，后续调增益的代码也会写 0x4E。初始 C/RGB 可能失配；持续时间、lux 偏差和屏幕亮度需实测。反序复位属于另一种条件。ALS:190 附近对 0x80 的调用传 mask=0，底层先读再原值回写且调用方未查返回；复位是否触发取决于芯片写触发语义和事务成功，不能认定必然清空 PS。 |
| 2 raw 失败 | 成立，优先修。PS:655 在正常路径漏查返回，可能更新远近、原始值缓存甚至动态阈值。自动清零下通常得到零；阈值与事件路径决定最终输出。标定专用路径已检查失败并提前返回，common.c:321 的累加也受 INPROCESS 门控。“每次抖动必送一帧错误标定样本”缺少依据。 |
| 3 envi | 成立。PS:656 首次使用只影响 DEBUG 文案，真正的环境判断在重新赋值之后，前三次计数直接跳到上报。宜将日志移到有效环境读取之后，避免给首帧增加总线访问。 |
| 4 标定晚到 | 成立，有时序条件。enable 先按 flag 取值并计算增量，无有效标定时增量为零；运行中 set_cali_data 更新三项原始值，留下零或旧增量。还须满足环境及动态更新条件才会改写阈值。setter 直接解码，私有 valid 只检查数值顺序，公共层还检查 flag，两侧接受条件需一致。宜统一校验、更新增量及已启用状态下的硬件阈值。 |
| 5 回退阈值 | 1800/1500 分支成立。“空气底噪 6000+”证据不足。6286/6114 是默认阈值，8200/8000 也出现在初始阈值字段。确认量产值需要已知未标定板在无遮挡、目标距离、不同环境光下的 raw 分布。暂缓修改常量。 |
| 6 void 带值返回 | 三处成立。read_byte/read_word 失败后输出未写，当前 flag 和阈值回读主要用于日志；远近主判断使用 word_data。前三次计数还可能直接在上报日志中引用从未读取的 flag_reg。读函数应返回可检查状态，诊断失败单独标记。 |
| 7 初始化表 | 成立。两个数组各 25 个显式值，长度 26，额外下发 0x00=0x00。首项已写相同值。更应先修的是任一有效配置写失败仍报成功并返回可注册对象。建议寄存器和值用同一张表，写失败上报寄存器和错误。 |
| 8 阈值加法 | 成立，表现为计算结果赋给 uint16_t 时回绕。用宽类型校验范围并维持 HT>LT；把两个值都钳成 65535 会丢失迟滞。 |
| 9 disable 减法 | 成立，触发条件含标定有效且 psi_set==0。两项都减 ps_smudge_ht，只检查高阈值，低阈值可能回绕并写入芯片。是否应减 ps_smudge_lt 还须核对算法意图。 |
| 10 头文件数组 | 成立，带初始化的外部定义被多个翻译单元包含会重复，与 -fno-common 无关。当前未见该链接故障。 |
| 11 同名变量 | 同一 C 翻译单元内，带初始化定义后的暂定定义合法。可删冗余行，按可读性处理。 |
| 12 公共原型 | 公共实现 proximity_common.c:438 存在，对应公共头缺原型。应补与定义一致的 void 声明。 |
| P2-1 日志 | 多条普通 TRACE 位于采样路径，另有周期寄存器回读。可以降频。实际功耗、日志吞吐未测。 |
| P2-2 环境读取 | 首次读取的 0xA7 数据未使用，lii 未用；失败 -5 经 uint8_t 返回为 251，与强红外同走非零路径，跳过动态更新。宜区分错误和环境状态；删读前确认寄存器有无读副作用。 |
| P2-3 字节拼装 | 成立，客户的 uint8_t 指针修法不完整。即使字节无符号，提升为 32 位 int 后，高字节大于等于 0x80 左移 24 位仍超出有符号表示范围。先转 uint32_t 再移位，或复用协议解码。 |
| P2-4 事件 | data[3] 加 accuracy 源布局共 13 字节，目的 union 有 6 个 float。PS:805 后事件剩余数据区没有显式赋值，wakeup 队列会复制整个事件。目标历史编译有自动清零，尚无设备上传垃圾数据的证据。另须确认 sensor_data->data[1] 的来源和有效性。 |
| P2-5 check_id | 每个候选 PID 会发起一次读取，命中即停，最多三次。读取 ret 随即被比较结果覆盖。建议一次成功读取后比对候选列表，失败保留总线错误。 |
| P2-6 状态和采样率 | 滤波主体被注释，部分变量仍用于日志。set_rate/set_mode 不配置硬件。110000 us 是驱动初值；abstract_sensor_batch 会处理请求，base_sensor_batch 在 set_rate 成功后更新软件轮询周期。“base 强制 110 ms”与当前实现不符。AP 请求和事件间隔也不能证明芯片转换周期。 |

## 证据位置与验证边界

- 当前源码目录为 vnd/bsp/contexthub/modules/sensorhub/sensor_hub_sprd/public/system/，含 sensor_driver/{prox_drivers,light_drivers}/stk3bcx、sensor_driver/hal/{base_sensor_device,abstract_sensor_device}.c、ixc_driver/i2c_driver/sensors_i2c_operate.c、sensor_manager.c、sensors.h。当前 PS 源码 SHA-256 为 54FDC2EF0D81DD59DFC6992A1F50E24C476D3B5977D2AA6B5E6884A823A746E5。
- 产品配置 vnd/bsp/contexthub/device/CH/QogirL8_CH/ums9360_1h10/ums9360_1h10_defconfig 启用两个 STK 驱动和栈变量初始化。历史产物目录 vnd/bsp/contexthub/out/QogirL8_CH/ums9360_1h10/，其中 QogirL8_CH.map 第 98875、98879 行及 modules/sensorhub/sensor_hub_sprd/public/CMakeFiles/sensor_hub_sprd.dir/flags.make 可核对入口及真实编译参数。QogirL8_CH.bin SHA-256 为 12A7E3BAAF3595EB12F1B76228581BC869CC3FFE41476D9DB82519058BDBA5CC。当前源码、历史产物、在机固件三者尚无同版闭环，本次未重编。
- 优先处理原始读取及初始化错误传播，明确共享寄存器归属；标定晚到按两种顺序做回归。产品复测应在同一时间轴记录遮挡/移开、raw、标定 flag、CT/HT/LT、近远事件；照度问题单独用固定光源、参考照度及 C/RGB 增益验证。
