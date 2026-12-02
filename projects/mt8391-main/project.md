# mt8391-main 项目档案

登记日期：2026-11-03。用途：关联 SDK 与公共知识中心；不是设备操作授权。

| 字段 | 值 |
|---|---|
| project_id | mt8391-main |
| SDK | Y:\mt8391 |
| 厂商/产品 | MediaTek MT8391；工作区使用 MT8189 底层命名 |
| 结构 | b/ 为 system；u-V7/ 为 vendor/kernel |
| 项目规则 | Y:\mt8391\AGENTS.md 及任务涉及目录下的子级规则 |
| 案例目录 | ../../knowledge/cases/mt8391-main/ |
| 验证清单 | ../../evals/suites/mt8391-main/ |
| 验证结果 | ../../evals/results/mt8391-main/ |

## 历史盘点与当前状态

2026-11-02 只读盘点：实机 system 为 Android 16/API 36，vendor 为 Android 14/API 34，运行内核为 6.1.145-android14-11-gde1f86d44945。型号为 aiot8391p2_64_bsp，ADB 序列号为 0123456789ABCDEF。以上是历史观察，后续任务必须重新核对设备与版本，不将该序列号视为已完成物理身份绑定。

详细来源：[首轮只读盘点](../../MT8391首轮只读盘点与实施调整.md)。源码、运行镜像与符号的精确对应关系尚未验证；构建、刷写和恢复流程尚未实际验证。SSH 用户与服务器 Linux 项目绝对路径待确认。

本轮只接入知识规则和项目档案，未进行设备查询、源码修改、构建或部署。后续执行范围依据用户当前任务明确判断，不从知识共享推导权限。

## 接入记录

2026-11-03：向 SDK 根 AGENTS.md 追加“公共工程知识中心与自动沉淀”章节，保留已有规则。修改前副本见 [AGENTS.before-link-20261103.md](AGENTS.before-link-20261103.md)，仅用于比较或按需恢复，不作为另一份活动项目规则。

2026-11-03 GPIO86实施任务确认：SSH为xiejihua@192.168.10.250，Linux源码绝对路径为/raid0/xiejihua/mt8391/u-V7；已实际完成P2 vendor/kernel增量构建及包内DTBO/模块核对。本轮没有设备身份确认、刷机或实机功耗验证。详见 [GPIO86案例](../../knowledge/cases/mt8391-main/gpio86-vbus-20261103.md)。
