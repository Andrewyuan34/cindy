# OpenRouter image catalog reproduction

Use a checkout of makecindy/cindy at `658266a9b23137066e62cd8a9541b89055be2cc7` with the repository dependencies installed and a headless Chromium available. The before side is `42f1e5092b4e589f939ba73dbb08c24dd71a7904`. Unzip this archive into `apps/desktop/scripts/fixtures/fb0158/` in the checkout.

From the repository root, run:

```sh
git clone --no-checkout https://github.com/makecindy/cindy-official-plugins.git ../fb0158-art-source
git -C ../fb0158-art-source checkout --detach 8354b48bf79dbcc7b6a098955ea873103a9b1941
node apps/desktop/scripts/fixtures/fb0158/build-host.mjs
FB_ART="$PWD/../fb0158-art-source/cindy-art" FB_EVIDENCE="$PWD/artifacts/FB-0158/scenes" pnpm ui:check --page fb0158 --case all --theme all --engine chromium --compare 42f1e5092b4e --timeout 30000
```

The fixture exercises the production desktop wizard, refresh dialog, model list and new-chat picker with in-memory storage and synthetic catalogs. Art 1.15.7 loads its settings page in a fresh browser context. Its catalog uses the named production functions extracted by build-host.mjs. The device, channel availability, plugin manifest, switches and KV are supplied by the fixture. No account, API key or generation endpoint is required. For the saved-connection receipt race, run the IPC test from apps/desktop:

```sh
pnpm exec vitest run src/main/maker-ipc/__tests__/providerHandlers.test.ts -t 'binds overlapping OpenRouter image discoveries'
```
