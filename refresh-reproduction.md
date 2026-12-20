# FB-0158 连续刷新复跑

项目 makecindy/cindy，验证提交 `f0c95888b4c0e73dd3db7d6ab45c4c419df1509b`，修前 `43bd09b0cefd94dbc511210f4092a74d60ad42e2`，共享基线 `42f1e5092b4e589f939ba73dbb08c24dd71a7904`。所有型号、连接和帐号数据均为合成输入。文件 `observations.json` 记录实际返回值，`scenes` 保留每个阶段的完整选择器截图。

## 保存与投影

安装仓库依赖后，在指定提交运行：

```sh
pnpm --dir apps/desktop exec vitest run src/main/maker-host/__tests__/custom-provider-store.test.ts -t 'keeps confirmed image output'
```

相同测试覆盖设置刷新和登录后发现两条路径，每次均用 SQLite 保存再读回后投影。先确认两种混合型号，再让图像目录超时，再让第一页确认第三种型号、下一页超时，最后让图像目录完整返回空列表。最后一步同时让语音目录超时，以区分图像目录和总目录的完整性。每一步都核对聊天、图像模式、输出、报价和原有开关。在修前源码上这两条测试均在第二步失败，实得零个图像型号，预期两个。

## Art 可见结果

将同目录的 refresh-evidence.zip 解压到独立目录。在安装本仓依赖和无头 Chromium 的隔离检出中，把归档内 fixture-source 目录复制为 apps/desktop/scripts/fixtures/fb0158。下列命令从仓库根目录运行。Art 源码来自官方插件仓固定版本。

```sh
git clone --no-checkout https://github.com/makecindy/cindy-official-plugins.git ../fb0158-art-source
git -C ../fb0158-art-source checkout --detach 8354b48bf79dbcc7b6a098955ea873103a9b1941
node apps/desktop/scripts/fixtures/fb0158/build-host.mjs
FB_ART="$PWD/../fb0158-art-source/cindy-art" FB_EVIDENCE="$PWD/artifacts/FB-0158/recurring/scenes" node apps/desktop/scripts/ui-page/cli.mjs --page fb0158 --case sequence --theme all --engine chromium --compare 43bd09b0ce --timeout 40000
```

设置页和 Art 1.15.7 使用实际组件。宿主目录函数从源码提取，浏览器内的目录响应、KV 和 IPC 为测试替身。首次刷新时点击 Prism 可保存选择。第二次图像超时，修前选择器漏项，修后仍可选；第三次图像目录完整返回空列表，两边均只保留两个对照连接的 Canvas。三个阶段聊天均保留 Prism。明暗主题均回放了修前与修后，侧栏合成连接名称在两侧均有截断提示。

## 共享目录和宿主边界

从本仓根目录运行归档中的 `python3 share-probe.py` 可在独立导出的基线、修前及修后源码运行同一条备用设备目录断言。它只构造已经获准的合成成员，分别核对发布前、已报价给成员、接收后可聊天的型号集合。基线三处均有 allowed；PR 中本地和成员目录仍有 allowed，接收端聊天列表缺项。待维护者确认的最小方案是仅在已授权已提供的条目上，由受信源携带并校验混合型号聊天资格，覆盖无标记、纯图像及非官方来源。该方案尚未实施。

旧提交的 Windows Host 7/8 首错来自 wave4-worker-lifecycle 的直系子进程终止测试，terminate-agent 返回 500。verify 汇总了这个失败；本轮提交没有涉及该文件。未验证跨版本 Desktop/Host、真实账号 OAuth 媒体执行及生成。
