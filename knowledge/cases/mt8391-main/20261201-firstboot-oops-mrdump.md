# 首启 Oops 后 LK2 转储进度刷屏
project_id 为 mt8391-main。工作区 MT8391/MT8189，system Android 16，vendor Android 14，日志内核 6.1.145-android14-11-maybe-dirty #1。设备命令行 SKS321，slot _a，本轮未匹配 fingerprint 或符号。
证据文件 E:/Users/Administrator/xwechat_files/wxid_nsc42xofvstx22_704d/msg/file/2026-12/12-01-serial-com3-921600.log
9814–9831 行为启动约 114 秒后的内核地址访问异常，PC do_wp_page+0x8c，LR handle_mm_fault。10012 行任务 awei.connection。13743 行 KERNEL-OOPS 触发 8192M 转储。11:28:29 至 11:36:35 LK2 压缩并写入分区，最终 3585118676 字节。35059 行后续启动原因 kernel_panic。
LK2 app/aee/mrdump_log.c 输出三行进度，mt8189/disp/mt_maindisp_drv.c 配置双路 eDP。复核先看 Written 前的首个 Oops。尚未确认异常指针来源或首次启动特异性，需同构建 vmlinux 和转储。本次仅核对串口和源码。

## 同日 vmlinux 复核
同串口目录 vmlinux，GNU Build ID bc393b215c58b420d2e92e8963919003a50d5583。去除 KASLR 后 PC 0xffffffc008317d40，对应 memory.c:3527，folio_test_anon 读取 folio->mapping。串口指令 394062a8，x21+0x18 与 FAR 去顶字节后一致。x8=ff61ff6e0724006f，减 1 后恰为 x21，符合 page->compound_head 低位标志分支。vmf->page 的现场值 0xfffffffe07cd6700。已有证据指向异常页元数据或选错页描述符，尚未确定破坏来源；需同次 SYS_COREDUMP 核对原始页描述符及页表。
补充设备 AEE 目录 D:/BaiduNetdiskDownload/aee/data/vendor/aee_exp。db_history 与 ZZ_INTERNAL 一致：00 包 16:24:01 为 __list_del_entry_valid+0xcc/0xd4，01 包 16:41:33 为 unmap_page_range+0x534/0x934。两条主异常签名均与上午 do_wp_page 不同。仅核对索引和构建信息，尚待解码日志核对各次首错与调用栈。

## 两份 DEC 实际复核
同原 DB 目录各自 .dbg.DEC 内 SYS_KERNEL_LOG、kernel.cmm 和 SYS_COREDUMP。以各自 TTBR1 走表，用 ELF PT_LOAD 读取现场，均与日志一致。00 包启动 25.478s，__rmqueue_pcplist 摘页，next->prev 应 fffffffe0556b348 实 ff00ff020500b301，异常描述符物理基址 0x22956b380。01 包 34.353s，zap_pte_range (memory.c:1462)，描述符物理基址 0x229e3b000，+8 原值 ff6dff690520f369；减一后在 +0x18 读取 mapping，完全吻合 FAR。01 与上午首启故障机制一致；00 为不同链表消费路径。两份物理地址为元数据存储地址；未定位写入者、硬件根因或首次写坏时间。
进一步逐字节复核：两处描述符前 32 字节按 16 字节分组，偶数偏移的 8 个字节在第二组原样重复。00 序列 01 00 02 00 80 2c 80 ff，01 序列 61 2e 2a 76 69 20 69 6d。此描述为转储快照中的排列，未取得破坏前镜像或写事务，不能据此确定 CPU/DMA、缓存或 DRAM 来源。
