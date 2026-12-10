# 任务导入慢目录复验 · #17596

macOS 27.0 arm64，Electron 42.11.12，无可见窗口。修前构建 `bf2d2a6542`，修后构建 `9271e736f9`。Windows 11 原环境记录见 [#17596](https://github.com/makecindy/cindy/issues/17596)。

Playwright 点击真实设置侧栏的「任务导入」页签，触发初扫，再点击「重新扫描」和「仅选目录仍在的」。另起空首页卡片。每个用例使用独立 profile、临时主目录和三个合成 Claude Code JSONL 文件。页面装配只开放 Claude 读取，历史去重库为空。扫描、辅助进程、工作树分组、选中逻辑和卡片均运行仓库实现。

慢路径经系统 mount_webdav 挂载到本机回环服务，快路径读本机文件系统。每轮令同一历史 cwd 指向新的冷目录别名，保留相同的 .git 工作树映射。服务对慢目录的每次 PROPFIND 等待 3 秒，包括扫描后的独立读取。修后先令 alpha 慢、beta 快，再互换，两个任务分别归入 Atlas 与 Birch。gone 为真正缺失的本地路径。

下表单位为毫秒。扫描耗时包括读取 JSONL、启动辅助进程、探测及返回。回执取每次扫描期间慢路径的首个 Depth 0 响应。界面取证后，同一阶段再从同一 cwd 执行 fs.stat 和 readdir，均确认是目录且读到 .git。完整时间戳、目录响应、分组、勾选状态及界面文字均在 [receipts.json](receipts.json)。

| 截图 | 扫描 | WebDAV 207 | 独立读取 |
| --- | ---: | ---: | ---: |
| [before-alpha-settings-initial](before-alpha-settings-initial.png) | 3704 | 3005 | 3019 |
| [before-alpha-settings-rescan](before-alpha-settings-rescan.png) | 3165 | 3001 | 3008 |
| [before-alpha-home-initial](before-alpha-home-initial.png) | 3301 | 3006 | 3008 |
| [after-alpha-settings-initial](after-alpha-settings-initial.png) | 3353 | 3003 | 3029 |
| [after-alpha-settings-rescan](after-alpha-settings-rescan.png) | 3219 | 3005 | 3009 |
| [after-alpha-settings-repeat](after-alpha-settings-repeat.png) | 3199 | 3001 | 3036 |
| [after-beta-settings-initial](after-beta-settings-initial.png) | 3411 | 3001 | 3011 |
| [after-beta-settings-rescan](after-beta-settings-rescan.png) | 3387 | 3006 | 3008 |
| [after-beta-settings-repeat](after-beta-settings-repeat.png) | 3435 | 3002 | 3008 |
| [after-alpha-home-initial](after-alpha-home-initial.png) | 3419 | 3005 | 3015 |
