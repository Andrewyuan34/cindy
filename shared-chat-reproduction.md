# 共享聊天和编辑连接回归

仓库为 makecindy/cindy。修前提交为 `f0c95888b4c0e73dd3db7d6ab45c4c419df1509b`，修后为 `ef1198edc3b2c6c1ac433c382a838a2ae76d760b`，沿用验证基线 `42f1e5092b4e589f939ba73dbb08c24dd71a7904`。在独立检出安装仓库依赖及无头 Chromium，把 shared-editor-evidence.zip 解压到仓库的 artifacts/FB-0158/shared-chat/。

## 共享目录

实际路径依次经过供应商投影、备用共享发布、成员可见清单、接收端目录和聊天选择器。测试替代了目录传输和成员服务，按真实发布的成员清单返回获准的条目。Prism 是已获准的双输出型号，Paper 是可聊天的对照。未获准的 Private 始终不出现在成员目录。截图源数据见 standby-before.json 和 standby-after.json，均由 capture-standby.py 调用生产代码导出。

## 编辑连接

在设置里刷新合成连接，首次图像目录确认 Prism 可以出图。接着打开该连接的编辑菜单，模拟图像目录超时，确认已选型号并保存。重新打开聊天选择器，修前只剩 Image Reader，修后也可选 Prism。完整空图像目录、开关、换连接后旧响应迟到，以及纯出图、显式仅出图、非官方来源和成员撤权的结果见定向测试。另将两版页面实际提交的配置通过生产 SQLite 更新和读回入口重放，核对可选资格与原开关。

## 从修后提交复跑

```sh
pnpm --dir apps/desktop exec vitest run src/main/device-link/__tests__/providerShareAvailability.test.ts src/renderer/__tests__/customProviderDialogPresetLocale.test.tsx -t 'locally confirmed chat|correct chat and image|late editor catalog'
python3 artifacts/FB-0158/shared-chat/parent-red.py
python3 artifacts/FB-0158/shared-chat/capture-standby.py
cp -R artifacts/FB-0158/shared-chat/fixture-source apps/desktop/scripts/fixtures/fb0158
FB_GUEST="$PWD/artifacts/FB-0158/shared-chat" FB_EVIDENCE="$PWD/artifacts/FB-0158/shared-chat/scenes" node apps/desktop/scripts/ui-page/cli.mjs --page fb0158 --case share,editor --theme all --engine chromium --compare f0c95888b4 --timeout 30000
python3 artifacts/FB-0158/shared-chat/reload-editor.py
```

相同代码中的七项定向断言在修前有三项失败，分别是已授权混合型号的共享聊天、编辑后超时及完整空目录的聊天资格。在修后全部通过。归档包含两种主题的完整前后截图和实际选项。页面回放中侧栏两个合成连接名均有原有截断提示。控件和共享目录生成、解析逻辑为生产代码，网络、设备和凭据为夹具。未验证真实跨设备服务、跨版本 Desktop/Host、真实 OAuth 或生成。
