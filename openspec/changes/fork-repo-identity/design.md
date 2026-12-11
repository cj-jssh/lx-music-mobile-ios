## 背景与约束

`src/utils/version.js:17`、`version.ios.js:9` 的更新检查地址由
`${author.name}/${name}` 拼成，APK 下载地址
（`version.js:66`）与产物文件名（`android/app/build.gradle:103`
读 `package.json` 的 `name`）用同一个 `name`。三处是同一条链，
仓库改名必须一次改完，否则更新检查或下载会 404。

## 决策

1. **`name` 跟随仓库名。** 地址拼接把 `author.name` 当 owner、
   `name` 当仓库名，两者必须等于新仓库的 `cj-jssh` 与
   `lx-music-mobile-ios`，不能让 `name` 停在 `lx-music-mobile`。
2. **产物名随 `name` 自动变，工作流路径手工对齐。** APK 文件名
   由 `applicationName`（即 `name`）派生，工作流里的路径是硬编码
   字符串，必须同步改 `upload-artifact/action.yml` 与
   `release.yml`，否则上传步骤找不到文件。
3. **IPA 命名不动。** 未签名包由 `release.yml` 的 `zip
   lx-music-mobile-v$PACKAGE_VERSION-unsigned.ipa` 直接指定，不参与
   应用内下载拼接；改名只会让 `README` 与用户既有认知错位。
4. **上游署名与链接不动。** `contributors`、`NOTICE` 的版权段、
   `README` 的上游链接保留，只改「本仓库」指向的地址。
5. **历史文档不改写。** `docs/update-channel-analysis.md` 记录的是
   2026-09 的现状，加一行迁移说明，不把旧文改成新名，避免伪造
   当时的分析依据。

## 验证策略

- `node -p` 读 `package.json` 确认 `name` / `author.name` /
  `repository.url` 自洽，`package-lock.json` 根 `name` 一致
- `python -c` 或 `grep` 核对工作流路径与新 `name` 一致，不残留
  `lx-music-mobile-v` 的 Android 路径
- 仓库创建后推送 `main`，由 `ios-verify`（5 个 job）与 `Build`
  在 GitHub 侧实跑；本机不是 macOS，iOS 打包不进本地验证
- 更新通道实测：推送后请求
  `raw.githubusercontent.com/cj-jssh/lx-music-mobile-ios/main/publish/version.json`，
  确认匿名 200 且内容为 `1.9.2.1`
