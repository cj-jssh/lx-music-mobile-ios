## 1. 同步上游实质提交

- [x] 1.1 cherry-pick `e9ae9146`（迁移函数拆分 + `2.1` 迁移），
      `publish/changeLog.md` 冲突取 fork 侧
- [x] 1.2 cherry-pick `a9e769fb`（歌词时间标签补零 +
      `lrc-file-parser` `^2.5.0`），保留 fork 版本号与
      `publish/` 内容
- [x] 1.3 cherry-pick `514be98f`（kg 搜索子项唯一标识）
- [x] 1.4 cherry-pick `dfa893e7`（wy 歌单改用 `eapi/batch`）
- [x] 1.5 cherry-pick `5e349763`（`eapiRequest` 支持 cookie）
- [x] 1.6 cherry-pick `d0e74cfa`（设置版本 `2.2`）
- [x] 1.7 手工升级 `react-native-track-player` fork commit
      `d76fe8f → 755501d`（`package.json` + `package-lock.json`
      依赖行）
- [x] 1.8 确认 `1847bd04` 已在 fork 内，无差异残留
- [x] 1.9 提交同步变更（版本号保持 `1.9.2.1`，提交 `f8032df8`）

## 2. 验证

- [x] 2.1 `npm ci` 干净安装成功（本机 npm 12 默认禁 git 依赖，
      需 `--allow-git`；改用 `npm@10.9.4 ci` 通过，CI 用 Node 22
      自带的 npm 10 不受影响）
- [ ] 2.2 `npm test`：本机红。根因是 Windows 下 vite 8.3.0 不匹配
      `vitest.config.mjs` 的 `'@/'` 别名（换成 `'@'` 后单文件
      6 用例通过），与本次改动无关，需 CI 侧确认。`npm run lint`
      绿；`tsc --noEmit` 22 错，与 `f05c4ea3` 基线逐文件一致（基线
      文档记的 21 是旧数）；`openspec validate --all` 15 项通过
- [x] 2.3 推送后 `ios-verify` 五个 job 全绿（run 48752443454：首跑两个
      iOS job 因 macOS 托管 runner 容量不足被取消，`gh run rerun
      --failed` 后五个 job 全绿）

## 3. 发布提交（同步验证通过后）

- [x] 3.1 版本号 `1.9.2.1 → 1.9.4.1`、`versionCode` 81 → 82、
      pbxproj `MARKETING_VERSION` = `1.9.4`、
      `CURRENT_PROJECT_VERSION` = 82
- [x] 3.2 `publish/changeLog.md` 与 `CHANGELOG.md` 补段落。
      `publish/version.json` 暂不推进到 `1.9.4.1`：新仓库没有签名
      secrets，Android 产物建立不起来，先推进会让存量 Android 客户端
      检查到新版本后去下 APK 而 404
- [x] 3.3 `chore(release): 发布 v1.9.4.1` 提交并推送（`6a1b557b`）
- [x] 3.4 `release.yml` 触发（run 48763662213）：iOS job 产出未签名
      IPA，`Android` job 因新仓库未配 `KEYSTORE_STORE_FILE_BASE64`
      与 4 个 `KEYSTORE_*` secrets 失败（脚本里 `> app/` 即
      `app/: Is a directory`），`Release` job 被跳过。IPA 已手工
      挂到 `v1.9.4.1` Release（md5 `8bbb0d85c656e285a6421f4e1d0f2f6d`）
- [ ] 3.5 配齐 5 个签名 secrets 后发 `1.9.4.2`：`v1.9.4.1` tag 已存在，
      `CheckVersion` 会让 1.9.4.1 的推送跳过发布；届时同时把
      `publish/version.json` 从 `1.9.2.1` 推进到 `1.9.4.2`，补齐
      5 APK + 1 IPA
