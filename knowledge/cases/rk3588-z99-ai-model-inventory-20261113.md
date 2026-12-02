# RK3588 Z99 SDK 模型与镜像核对

- 日期 2026-11-13，服务器 192.168.10.250，SDK 根目录 /raid0/xiejihua/rk-linux-6.2。实物型号、PCB revision、运行内核与镜像身份待确认。
- 工作树 output/.config 为 rockchip_rk3588_z99_v10_defconfig、rk3588-z99-v10-linux、Debian arm64。kernel-6.12/.config 中 CONFIG_ROCKCHIP_RKNPU=y，生成的 Z99 DTB 中 /npu@fdab0000 的 compatible 为 rockchip,rk3588-rknpu，status 为 okay。
- SDK 内 external/rknpu2（014bdd5）包含 RK3588 的 MobileNet v1/v2 和 YOLOv5s 模型，external/rknn-toolkit2 有 RK3588 ResNet18 示例，external/iva/models/rockiva_data_rk3588 有目标检测和人脸分析模型。external/rknn-llm（426b4e8）包含 Linux arm64 RKLLM Runtime、转换工具及语言和多模态示例，README 指向另行获取或转换权重。app/rkai 有 LLM/VLM 源码，示例配置含其他 SoC 的模型路径。RKNN3 Model Zoo 文档将 RK3588 作为 RK1820/RK1828 协处理器的宿主。
- 通过不带 -w 的 debugfs 读取 output/firmware/rootfs.img（指向 debian/rockchip-rootfs.img，5148508160 字节，2026-11-12 10:45:42 +0800，ext4 UUID 606f665b-d35e-4d0d-a0e3-95afd5630402）。/usr/lib/os-release 显示 Debian 13.7 Trixie。镜像文件项如下。

```text
/usr/share/model/RK3588/mobilenet_v1.rknn  4693865 bytes
/rockchip-test/npu2/model/RK3588/vgg16_max_pool_fp16.rknn  4403510 bytes
/usr/lib/librknnrt.so  7726232 bytes
/usr/bin/rknn_common_test  7004824 bytes
/usr/bin/rknn_server  455600 bytes
```

- Debian 的 rknpu2.tar 提供 MobileNet、运行库与测试程序，post-debian.sh 有按 DTB 条件解包的逻辑。VGG16 位于 Debian 的 overlay-debug。oem.img 与 userdata.img 的根目录仅见媒体样例和文件系统目录。
- 在 SDK 相关源码与当前 Debian 安装树的可读范围未找到 .rkllm、.gguf、.safetensors 大模型权重。镜像两个常规库目录均未发现 librkllmrt.so。安装树部分受保护目录不可读。没有逐项比对 update.img 内嵌分区，没有执行设备推理，也未验证 NPU 节点、权限或服务状态。

复用方法：先按有效产品配置定位 rootfs，再直接核对 ext4 镜像中的实际路径。运行库、模型、测试程序分别取证，生成 DTB 和内核配置只证明构建配置层。区分 RK3588 片上 NPU 与外接协处理器。