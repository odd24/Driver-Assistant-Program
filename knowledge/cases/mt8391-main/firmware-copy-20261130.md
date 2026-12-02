# MT8391 P2 固件发布目录拷贝核对

- 日期：2026-11-30
- project_id：mt8391-main
- 基线：MT8391 P2，MT8189 平台。按项目工作区记录，b 为 Android 16/API 36（manifest mt8391-b-V4.32），u-V7 为 Android 14/API 34，ACK/GKI 内核源码为 6.1.145。本次未把这些源码版本与两个现存产物目录逐项绑定。
- 设备：本次为主机侧验证，未连接或识别设备。

## 事实与改动

- `Y:/mt8391/zbuild_8391.sh` 的 PAC 以 `out_load` 为合并输出。默认产物的 TXT 和 XML scatter 均覆盖 EMMC、UFS，两份清单各引用 23 个非 NONE 文件，文件均存在且非空。
- 默认产物还包含 `download_agent/DA_BR.bin`、`flash.xml`、`flash.xsd`、两个 APDB、`vendor_boot-debug.img`、`vmlinux` 与 `target_files.zip`。`flash.xml` 使用相对于代理目录的 XML scatter 路径。诊断产物目录 `out_load_lt6911_id_diag_20261124` 也通过清单检查，目录中没有 `vmlinux`。
- 新增 `Y:/mt8391/copyimages_8391.sh`。以两份 scatter 的文件名集合为发布依据，保留下载代理相对布局。可选 OTA 构建包复制到发布目录自身的 `fota/`，符号只取自所选合并目录。repo 可用时记录当前两棵检出的版本，当前检出记录不能证明与历史产物对应。

## 验证与待验证

- Git Bash 语法检查通过。`--check` 对 `out_load` 与 `out_load_lt6911_id_diag_20261124` 均通过，未复制真实镜像。
- 临时样本实测含空格的源和目标、CRLF scatter、带多段扩展名的 verified 镜像、多个 APDB、MDDB、OTA、下载代理和符号文件复制。用 cmp 对关键复制结果逐字节比对通过。模拟 repo 覆盖两棵树的版本记录路径。已有目标和缺失必需镜像均返回失败。
- Linux 服务器上的真实 repo 版本指令、完整固件复制、刷机以及 OTA 安装未执行。没有发布或升级通用 Skill。


## 同日跟进：逐仓库 Git 日志

- 用户移除 FOTA 发布复制，本次同时清理 `--check` 中残留的 OTA 路径。用 `u-V7/.repo/project.list` 与 `b/.repo/project.list` 枚举检出，按树和仓库相对路径写入 `build_version/<tree>/<project>/git.log`，内容为该检出当前 HEAD 的最新一条 Git 提交日志。缺失仓库或日志命令失败时中止发布。
- 两棵树各 28 个 project。Windows 网络盘命中 Git ownership 检查，以每个仓库精确 UNC 路径的一次性 `git -c safe.directory=…` 读到了全部 56 个 HEAD，未更改 Git 全局配置。
- 临时 Git 仓库测试验证了同名与嵌套仓库逐份写入，与直接运行 Git 的输出逐字节一致，并覆盖 CRLF 清单、缺少仓库时不发布和 FOTA 残留清理。真实默认产物通过 `--check`，本次未全量复制或刷机。Skill 状态无变化。


## 同日跟进：按源码树汇总 Git 日志

- 参考旧版发布包的 s_version 格式，将逐仓库文件改为 build_version/u-V7_version 与 build_version/b_version。按各自 project.list 顺序，以 project <仓库路径>/ 分段记录完整的 HEAD 最新提交。
- 临时仓库实测两份汇总文件与逐段预期输出逐字节一致，覆盖嵌套仓库、清单顺序、多段提交说明和缺失仓库时撤销暂存发布。默认产物通过 --check。未全量复制真实固件，Skill 状态无变化。
