## Why

fork 当前挂在 `wtfdelphia/lx-music-mobile`。要迁到自建仓库
`cj-jssh/lx-music-mobile-ios`（public），由该仓库的 Actions 承担
构建与发布。应用内检查更新与 APK 下载地址由 `package.json` 的
`author.name` / `name` 拼出（`src/utils/version.js`、
`src/utils/version.ios.js`），Android 产物名同样取自 `name`
（`android/app/build.gradle:103`）。仓库名一变，这三处必须同时
对齐，否则更新检查 404、APK 下载 404。

## What Changes

- `package.json`：`name` 改为 `lx-music-mobile-ios`，`author.name`
  改为 `cj-jssh`，`repository.url` / `bugs.url` / `homepage` 指向
  新仓库；`contributors` 保留上游署名
- `package-lock.json`：根 `name` 与 `packages[""].name` 同步
- 构建产物名：`.github/actions/upload-artifact/action.yml` 的 5 个
  APK 路径与 `.github/workflows/release.yml` 的 5 个 Release 附件
  路径改为 `lx-music-mobile-ios-v*`，与 `package.json` 的 `name`
  保持一致。未签名 IPA 的命名不动（它由 `zip` 直接指定，不经
  `package.json`）
- `README.md`：本仓库下载入口、fork 声明改为新仓库地址；上游
  署名与上游链接不动
- `NOTICE`：仓库标识改为新地址，派生关系与版权声明不动
- `docs/update-channel-analysis.md`：补一行迁移记录，原文的
  `wtfdelphia` 是 2026-09 的事实，不改写

不改变：应用包名（`cn.toside.music.mobile`）、Bundle ID、签名
配置、工作流触发条件与门禁、上游同步方式。

## Capabilities

### Modified Capabilities

- `update-channel`：更新通道的仓库归属从 `wtfdelphia` 改为
  `cj-jssh/lx-music-mobile-ios`。协议不变，仍是单源读
  `main` 分支的 `publish/version.json`

## Impact

- 代码：`package.json`、`package-lock.json`、`README.md`、`NOTICE`
- CI：`release.yml` 的 Release 附件路径、`upload-artifact`
  复合 action 的 APK 路径；`ios-verify.yml`、`rust.yml`、
  `build-test.yml` 的触发条件与命令不变
- 更新通道：地址从
  `raw.githubusercontent.com/wtfdelphia/lx-music-mobile/main/...`
  变为 `.../cj-jssh/lx-music-mobile-ios/main/...`
- 已装 1.9.2.1 的用户仍读旧地址；旧仓库不再继续发版后，这批
  用户不会收到新版本提示，需手动换装。这是迁移的固有余留风险
- 新仓库要跑签名发布，需自配 `KEYSTORE_STORE_FILE_BASE64`、
  `KEYSTORE_STORE_FILE`、`KEYSTORE_KEY_ALIAS`、
  `KEYSTORE_PASSWORD`、`KEYSTORE_KEY_PASSWORD` 五个 secrets
