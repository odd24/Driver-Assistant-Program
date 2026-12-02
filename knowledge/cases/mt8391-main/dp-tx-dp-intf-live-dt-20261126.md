# MT8391 P2 实机 DP TX 与 DP INTF 设备树状态

- project_id: mt8391-main
- 日期：2026-11-26
- 设备：ADB 本轮仅枚举到 aiot8391p2_64_bsp，序列号 0123456789ABCDEF。底层平台 MT8189。
- 版本：system Android 16/API 36，vendor Android 14/API 34，运行内核 6.1.145-android14-11-gde1f86d44945。
- Fingerprint：alps/vnd_aiot8391p2_64_bsp/aiot8391p2_64_bsp:16/BP2A.250605.031.A3/202611252116:userdebug/test-keys
- 源码对照：工作区 u-V7/kernel 所属仓库 HEAD 为 a4d98c3b4c00be5fd658033c80b1c2dc3dc60e0d。mt8189.dts 中节点名与 compatible 均可对应实机，两个 base 节点默认为 disabled。相邻 aiot8391p2_6637.dts 中两者为 okay。未核实运行镜像对应的源码提交与独立 DTB/DTBO。

## 实机证据

| DTS label | 生效节点（相对于 /proc/device-tree） | compatible | status |
| --- | --- | --- | --- |
| dp_tx | soc/dp-tx@11b60000 | mediatek,mt8189-dp-tx | disabled |
| dp_intf | soc/disp-dp-intf@14018000 | mediatek,mt8189-dp-intf | disabled |

通过 ADB shell 读取上述路径的 status 和 compatible，用 tr 将 NUL 转为换行。/proc/device-tree 指向 /sys/firmware/devicetree/base。在 /sys/bus/platform/devices/ 中按两个寄存器地址核对，无匹配条目。

验证结果：两个设备树节点均未启用。验证范围为当前启动实例的实时设备树及平台设备枚举。未测试 DP 链路或显示输出。无源码修改、构建或设备配置变更。

复用方法：用源码节点名、地址和 compatible 将 DTS label 对应到实机节点，读取运行设备树的 status。源码变体的设置用于对照，实机状态以本次启动的设备树属性为准。
