# 首页与首次引导的离线导入复验

修前版本为 `df9072b48b`，修后版本为 `68df13dd64`。每个入口使用独立的 Claude Code 合成 JSONL、空 SQLite、Electron profile 和隐藏窗口。测试点击产品的入口按钮和复选框，随后在测试壳中切换到产品的「设置 → 任务导入」组件，点击「停止」「完成」「仅选目录仍在的」和下一次导入。

| 实点结果 | 空首页 | 首次引导 |
| --- | --- | --- |
| 修前提交 | offline-A、offline-B、drops，本地任务被挤出 | 按工具提交全部 4 项，local 排队 |
| 修前点击停止后 | 5514 ms 时仍为 running | 5513 ms 时仍为 running |
| 修后预览及提交 | drops、local | 最近列表和按工具选择均为 drops、local |
| drops 在提交后读不回来时点击停止 | 7 ms 结束取消，local 已落库 | 9 ms 结束取消，local 已落库 |
| 恢复连接和重扫后再次导入 | drops、Atlas 均 native/ready | drops、Atlas 均 native/ready |

- [首页修前回执](before-home.json) · [首页修后回执](after-home.json) · [修前停止后](before-home-after-stop.png) · [修后停止后](after-home-after-stop.png) · [重扫选择](after-home-rescan.png) · [下一次导入结果](after-home-retry.png)
- [引导修前回执](before-guide.json) · [引导修后回执](after-guide.json) · [修前最近任务](before-guide-entry.png) · [修后最近任务](after-guide-entry.png) · [按工具提交](after-guide-source.png) · [下一次导入结果](after-guide-retry.png)

进程运行真实扫描、Claude Code 适配器、导入执行器、原生历史复制、验证和 SQLite 导入事务。隔离数据库的 sessions、messages、session_imports 来自项目 0177 schema 快照，启用外键和唯一索引。每次取消后查询只剩已完成的 local 会话。新的 requestId 成功导入两个任务，每项写入一条历史消息。JSON 包含目录检查、提交键、作业状态、SQLite 查询及读请求时间。初扫为 2 个 offline 返回未确认，gone 是实盘上确实不存在的目录。点击完成触发强制重扫，约 3 秒恢复的 slow 按 .git 回到 Atlas，快捷选择仅选中它和重新连上的 drops。

这四次对照在 macOS 的隐藏 Electron 窗口执行。测试在指定合成目录的 fs.stat 边界接入回环 HTTP，服务端对离线请求持续不返回。其他路径直接使用系统文件 API。合成资料、账号和模型路由均与真实账号隔离。[真实系统 WebDAV 冷读、读取回执和快慢顺序交换](../README.md) 属于前一轮同一 PR 的验收。Windows 11 WebClient、真实 SMB 和打包版没有实测。
