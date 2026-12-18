# macOS 消息页顶栏修复验证

- 代码 HEAD `8703f04743849acd498460186c96acdc8a7caa69`
- 对照基线 `201ae432143e8810c0acc17b340dee5498ce729d`
- 已用 Git 三方合并检查确认可无冲突合入复查时的主干 `988bc5efeeaabedbbedeb4216e576fd947c79b11`，与 #21876 的 `3072b2cc39b993e00408a429098a08ac96f640ca` 也无文本冲突。

## 原生命中

macOS Electron 42.11.16，隐藏且无焦点的 BrowserWindow，使用独立 profile、产品渲染器和合成数据。以 AppKit `NSView.hitTest` 查询每个按钮的 28×28 CSS px。修前四个按钮的顶部 18 行均命中拖窗区，只有下方 280/784 个采样点命中渲染器。修后每颗按钮的 784/784 个采样点均命中渲染器。消息页和人员页各 5 个空白点修前后均命中拖窗区。

在命中项上用 CDP 向测试窗口内部递送点击，验证打开人员页、打开消息设置、打开加人弹层和返回消息页。修前使用按钮下缘，修后在距上缘 3 px 处验证相同动作。浅色与深色均通过。两种主题的消息页和人员页顶栏裁剪逐像素一致。

[热区对照](overview.png) · [原图裁剪](appearance.png) · [原生命中记录](native-hit-results.json)

## 自动检查

- 回归测试先在旧实现上捕获缺少 `no-drag`，修后通过。定向 Vitest 共 4 个文件、22 项通过。回归所在测试文件的 2 项耗时合计 279 ms。
- `pnpm --filter desktop typecheck` 四个分片通过。
- `pnpm check:engineering-guards`、`pnpm check:test-hygiene`、`pnpm check:dco --base origin/main`、`git diff --check origin/main...HEAD` 通过。
- Vitest 范围为 renderer 消息页测试目录、`MainLayout.windowsSidebarTrigger.test.tsx` 以及 main 的 `windowDrag.test.ts`。

## 验证范围

使用了没有账号或真实通讯录的隔离渲染。未在正在使用的 Cindy 客户端、前台实体鼠标、Windows 或 Linux 上执行，也未用前台键鼠实际移动窗口。
