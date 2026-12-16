Read this before merging upstream. Every item must still work after the merge.

# Fork features

What the `djnesmith` branch changes in `FrigadeHQ/yogurt`. Last synced with upstream
`4c4bcb78` (`v0.3.121`, merged 2026-12-16). Merge upstream in, never rebase. The list comes from `git log upstream/main..djnesmith`.
Every new fork change adds its entry here in the same commit.

No app source changes: signing and the updater are set by build commands, and `.gitignore` gains one line (section 3).

Build (Apple Silicon). pnpm is run through npx because Node 26 has no corepack:

```sh
npx --yes pnpm@10.7.0 install --frozen-lockfile
cd app
node scripts/notification-native.mjs && sh scripts/native.sh   # helpers, whisper.cpp at d1be6fde, VAD model
npx electron-vite build
CSC_NAME="<your Apple Development identity>" npx electron-builder --mac dir --arm64 \
  --publish never -c.publish=null -c.mac.notarize=false
node scripts/mac-uuid.cjs dist/mac-arm64/Yogurt.app
node scripts/asar-check.mjs dist/mac-arm64/Yogurt.app/Contents/Resources/app.asar
mkdir -p ../build/dd.noindex && rm -rf ../build/dd.noindex/Yogurt.app && mv dist/mac-arm64/Yogurt.app ../build/dd.noindex/
```

Output stays in `app/dist`: upstream says another output folder packs the whole project
(`app/electron-builder.yml`, `directories`). The app is then moved to `build/dd.noindex`, which
Spotlight skips. Flag each heavy folder for Dropbox right after creating it:
`xattr -w com.dropbox.ignored 1 <dir>`. That covers every `node_modules`, `app/dist`, `app/out`,
`app/resources/bin`, `app/resources/vad`, `app/native/.whisper-build`,
`app/native/.notification-headers` and `build`.

The checks below take `Yogurt.app` as `build/dd.noindex/Yogurt.app`, or `/Applications/Yogurt.app`
once installed.

## Bundle ids stay upstream's, on purpose

The app keeps `so.yogurt.app`, and the helpers keep `so.yogurt.audio-helper`, `so.yogurt.mac-helper`
and `so.yogurt.mcp` (David, 2026-12-15). `app/native/yogurt-mcp/main.swift` launches the app
by `so.yogurt.app`, so keeping the ids keeps upstream merges clean. The catch: if upstream's own
Yogurt were ever installed too, two signers would share one id, and macOS could open either copy
and move permission grants between them. Don't install upstream's build.

## 1. Sign as David

Builds sign with David's Apple Development identity, team `CHJ32A2B4N`, through upstream's
`app/scripts/sign.cjs` (per-helper entitlements, hardened runtime). No provisioning profile is
needed. Upstream signs with Developer ID team `2JNSQVN3N8` and notarizes. Don't use
`app/scripts/release-mac.sh`: it fails any build not signed by team `2JNSQVN3N8` (its `verify_identity`).

- Files: none (the `CSC_NAME` in the build command).
- Check: `codesign -dv --verbose=4 Yogurt.app` shows `Identifier=so.yogurt.app` and
  `TeamIdentifier=CHJ32A2B4N`. `codesign --verify --deep --strict Yogurt.app` passes. Every
  program in `Contents/Resources/bin` shows `TeamIdentifier=CHJ32A2B4N`.

## 2. Updater off

Upstream's electron-updater checks `github.com/FrigadeHQ/yogurt/releases` every day and would offer
upstream builds over ours (`app/src/main/updates.ts`). It only runs when
`Contents/Resources/app-update.yml` exists (`app/src/main/index.ts`, `updatesOn`).
`-c.publish=null` stops electron-builder from writing that file.

- Files: none (the `-c.publish=null` in the build command).
- Check: `ls Yogurt.app/Contents/Resources/app-update.yml` says no such file. Settings shows the
  version only, with no update switch.

## 3. Local build folder ignored

- Files: `.gitignore` (`/build/`, anchored so `app/build` stays tracked).
- Check: after a build, `git status --short` doesn't list `build/`.
