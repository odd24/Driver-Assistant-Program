# G520 HDMI IN HDCP 接收端密钥存储位置

- project_id: mt8391-main；日期：2026-11-24；MT8391/MT8189 P2。静态基线为 b/ mt8391-b-V4.32 Android 16/API 36 system、u-V7 Android 14/API 34 vendor、kernel 6.1.145（kernel HEAD 81cf9322e12f5da272a51ab551b44df913738794，以当前工作树文件为准）。本轮设备身份与镜像版本未核对。
- 板级证据：项目档案所指 G520 TV10 20260921 原理图 PDF 第 20 页（图纸 28_LT6911），版面与文本都标注 HDMI INPUT 接收芯片 LT6911UXE_U2。P2 的 aiot8391p2_64_bsp.dts:966 定义 lt6911@2b。
- 芯片证据：龙迅 LT6911UXE_U2 Product Brief R1.1 第 1 页将片内 SPI Flash 列为固件和 HDCP 密钥存储。厂家链接 https://www.lontiumsemi.com/uploadfile/202410/37b16937b1fbabc.pdf 的搜索索引可读，直接取文档返回 404。
- 软件证据：lt6911_control/lt6911.c:269 的现有 sysfs 回调返回视频状态、分辨率和音频状态。客户示例 hdmiin_upgrade 的状态来源尚未在 P2 板级链路中定位。
- 结论：设计存储位置是 HDMI RX 桥芯片的片内 SPI Flash。客户要求的节点或属性承载烧录状态；板上是否实际烧入、由供应商预烧还是整机产线烧、以及如何获取可信的已写入状态，仍需该料号的出货/产线记录或厂商提供的状态接口核实。
- 验证仅覆盖原理图、厂商索引及 P2 源码。未接设备、构建、烧录或验证 HDCP 握手。保留案例级方法：将芯片存储位置、个体烧录状态、运行时握手分别取证。无 Skill 更新。

## 2026-11-25 hdmiin_upgrade 状态接口核对

- 目标是为 P2 提供只读 HDCP 密钥烧录状态，确认已烧录时返回 1，明确未烧录时返回 0，读取失败或状态未知应单独报错。
- 新证据：G520 本地龙迅资料位于 E:/xjh_work_files/work/G520/lt6911/lt6911/。LT6911UXE_U2 Datasheet R1.1 第 2 页确认片内 Flash 保存 HDCP 密钥；I2CRegisterGuide V1.0 两页只列芯片 ID、固件版本、信号参数及 MIPI 控制；EDID Flash V1.1 描述 EDID 写入和校验。上述文件未定义该板固件的 HDCP 密钥已烧录或校验结果接口。
- 当前 P2 链路为 lt,lt6911 → lt6911_probe → CONFIG_LT6911_CONTROL=m → lt6911.ko → Kleaf 模块清单和 P2 vendor 模块表。现有 lt6911_ctrl 状态来自视频/音频事件，桥芯片可因无输入而断电。P2 驱动检索未找到 hdmiin_upgrade 或 HDCP 密钥校验。拟在已有 lt6911_ctrl class 注册只读属性，等待厂商提供适配板上固件的状态寄存器或产线提供逐板验签/烧录校验结果。
- ADB 仅枚举到 RK3588S，未连接经确认的 G520。SDK 无改动，未构建、刷机或执行目标设备验证。仅更新原案例，无 Skill 更新。

## 2026-11-25 R716 固件旧节点追踪

- 只读样本：\\192.168.16.22\firmware\MT8391-16.0\G520\MT8391_A16_R716_OTA_AUTO_userdebug_20260903-1522。包名标识 Android 16 userdebug，模块 vermagic 为 6.1.145-android14-11-maybe-dirty。包内 system/vendor build.prop 和目标板当前指纹未独立核实。R716 与当前 P2 的 lt6911_control 为不同驱动实现，未建立 R716 源码提交映射。
- dtbo.img 表项 0 的 fragment@0 通过 odm fixup 添加启用的 hdmi_in，compatible 为 mediatek,hdmi_in_dev；该表项另有启用的 elink,lt6911uxe I2C 节点 0x2b。其余三个表项均有该 I2C 节点，但未见相同 hdmi_in 节点；目标板实际采用的表项未实测。
- super.img → vendor_dlkm_a → lib/modules/elink_lt6911uxe.ko（modules.load 第 58 行，SHA256 087EF65CEEFCAF876E91BC59F15F1F8612068FCE7CCE50361AE8D5A007E49F10）。ELF 重定位确认 hdmi_in_probe .text+0x720 调用 device_create_file 传入 dev_attr_hdmiin_upgrade（.data+0x410，权限 0644），show 和 store 分别指向 .text+0x6138 与 .text+0x6144。
- show 仅为 mov x0,xzr; ret，返回写入 sysfs 缓冲区的字节数 0，用户态 cat 读取 EOF/空内容。store 仅为 mov x0,x3; ret，原样返回 count，不处理输入也不更新状态。另有独立 lt6911uxe_is_upgrade_fw 根据固件版本 0x1605 比较及 sensor_fw_upgrading 状态计算结果；sysfs 回调未调用该函数。此旧节点不能作为 HDCP 烧录状态来源。
- 已完成离线 DTBO、模块加载列表、ELF 重定位与 ARM64 指令交叉核对。未构建、刷机、向节点写入或实机验证。更新原案例，无 Skill 更新。

## 2026-11-25 FAE 状态定义及 P2 实现

- FAE 经用户转述确认 LT6911UXE_U2 的 0xE980 bit 1 表示 HDMI RX HDCP 烧录状态，1 已烧录、0 未烧录。依据为本次用户消息，未在旧 R716 空回调中观察到该定义。
- P2 修改 lt6911_control/lt6911.c，在 /sys/class/lt6911_ctrl/hdmiin_upgrade 提供只读二值。驱动暂按龙迅寄存器指南的 I2C 控制开关序列执行跨 bank 读取，事务受原有 lt6911_lock 串行保护，结束时恢复 bank E0 并关闭 I2C 控制。无输入导致桥断电时复用现有上电时序，读取后恢复断电，期间不启动视频工作。suspend、移除及 I2C 失败返回错误。
- 当前 SDK 基线：kernel HEAD 81cf9322e12f5da272a51ab551b44df913738794 加本次驱动改动。ADB 连接时识别为 aiot8391p2_64_bsp，system 16/API 36，vendor 14/API 34，fingerprint alps/vnd_aiot8391p2_64_bsp/aiot8391p2_64_bsp:16/BP2A.250605.031.A3/mp5V432:userdebug/test-keys，运行旧内核 6.1.145-android14-11-gde1f86d44945；之后设备断连。
- 静态 git diff --check 通过。提取同一读取函数做主机模拟，覆盖 256 种寄存器字节、六个 I2C 操作位置的错误、上电失败、休眠及退出。尚无目标板带新版模块的寄存器读值、确信已烧录与明确未烧录样机的成对结果、量产读取域 SELinux 权限验证。无 Skill 更新。
- 远程 P2 userdebug make krn_images -j32 通过（11:52），日志 /tmp/mt8391-hdmiin-upgrade-build.log。产物 u-V7/out/target/product/aiot8391p2_64_bsp/images/krn.target_files.zip。包内 VENDOR_DLKM/lib/modules/lt6911.ko 与本轮暂存模块逐字节一致，含 hdmiin_upgrade，modules.load 第 56 行列出该模块。SHA256 71e53107ed3b31355f63c8e2716d1c5e33d8673ff4bc2c52f01b1d77f4156534。标准构建使用当前工作树，已有摄像头按键改动也在该基线中。未刷写、测试新镜像或组装完整发布包。
