# 系统 WebDAV 挂起时停止实际导入

macOS arm64，隐藏 Electron 窗口。每个入口独立的 profile、合成 Claude Code 历史和 SQLite。初扫中两条离线记录在指定路径的 stat 边界用回环服务保持无响应，一条任务的目录确实不存在。另两条在初扫时可用。点击空首页「导入最近任务」或首次引导「按工具全部」后，将其中一个已确认目录切到冷的系统 WebDAV 挂载路径。该路径走系统文件接口，服务端收到 Depth 0 PROPFIND 后保持请求挂起，直至界面已显示取消结果才允许响应。

| 现象 | 空首页 | 首次引导 |
| --- | ---: | ---: |
| 最终提交 d904cc7294，从停止 IPC 到作业 cancelled | 3 ms | 3 ms |
| 从停止 IPC 到界面出现「完成」 | 8 ms | 8 ms |
| 取消结果出现时，挂载目录是否已经回包 | 否 | 否 |
| 放行后该目录 HTTP 207 请求耗时 | 327 ms | 405 ms |
| 取消后的 SQLite 可见会话 | 仅 local | 仅 local |
| 下一个 requestId 完成的原生导入 | drops、Atlas | drops、Atlas |

- [首页 IPC、HTTP、SQLite 和界面时间戳](webdav-final-home.json) · [停止后](webdav-final-home-after-stop.png) · [重扫](webdav-final-home-rescan.png) · [下一次导入](webdav-final-home-retry.png)
- [引导 IPC、HTTP、SQLite 和界面时间戳](webdav-final-guide.json) · [按工具选择](webdav-final-guide-source.png) · [停止后](webdav-final-guide-after-stop.png) · [下一次导入](webdav-final-guide-retry.png)
- [68df13dd64 的同条件失败回执](webdav-after-home.json)。点击停止后 Electron 同步回收辅助进程，等到服务端放行才返回，历时 8083 ms。
- [不点击停止的单独试验](timeout-final-home.json)。目录持续不回包，5006 ms 时导入作业完成，已导入的历史标为待处理，显示「目录状态尚未确认」。同时提交的 local 为 ready。[界面](timeout-final-home-result.png)

## 初扫的独立边界

把挂起的系统 WebDAV 路径提前到初扫，而不是在提交之后才中断，原有扫描器回收 Electron 辅助进程时也会等待内核。服务端保持请求至少 6.5 秒，目标分支基线和修复分支都只在放行后结束初扫。这是另一条执行路径，和导入作业的停止按钮分开验收。

| 版本 | 初扫总耗时 | 服务器放行前返回 |
| --- | ---: | --- |
| [目标分支对照 b653538e1b](held-scan-mainbase-home.json) | 6972 ms | 否 |
| [修复分支 d904cc7294](held-scan-final-home.json) | 8588 ms | 否 |

没有实测 Windows 11 WebClient、SMB 断网或打包客户端。在线慢目录的两种返回顺序和同次读取回执见[原始 WebDAV 证据](../../README.md)。
