# Android 驱动 Agent 计划工作区

此目录保存跨平台 Android 驱动工程 Agent 的设计与知识，不是 BSP 源码目录。

## 用户要求

- 面向 MediaTek、Unisoc、Rockchip、高通等平台；MT8391 只是首个验证项目。
- 用户当前要求不修改 SDK 代码。计划、知识记录和用户自有 Skill 可以维护；该权限不扩展到构建、刷写或设备配置变更。
- 已知 SDK 是 `Y:\mt8391`；其他项目必须单独绑定，不沿用其目录或命令。

## 自动沉淀

用户希望 Codex 主动完成案例归档和 Skill 提炼，自己只补充必要的实机结果或物理操作。

在 Android BSP/驱动工程任务形成新证据、完成验证或收到用户测试反馈后，交付前使用 `android-engineering-learning` Skill。若尚未出现在技能列表，可读取 `C:/Users/Administrator/.codex/skills/android-engineering-learning/SKILL.md`。公共知识目录为本工作区 `knowledge/`。

没有新工程证据时不制造案例。候选方法保存在知识目录，只有有证据支持且范围明确的方法才晋级到可发现的用户 Skill。保持每次更新可追溯、可回退，不自动修改 SDK 内的 AGENTS.md。

此规则仅适用于本工作区；其他项目需要由其入口规则调用该流程。Skill 的全局可发现性不代表每个聊天都会执行，也不是后台任务。
