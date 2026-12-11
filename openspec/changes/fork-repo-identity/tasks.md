## 1. 身份字段

- [x] 1.1 `package.json`：`name` = `lx-music-mobile-ios`、
      `author.name` = `cj-jssh`，`repository` / `bugs` / `homepage`
      指向新仓库
- [x] 1.2 `package-lock.json`：根 `name` 与 `packages[""].name` 同步

## 2. 产物路径

- [x] 2.1 `.github/actions/upload-artifact/action.yml` 5 个 APK 路径
- [x] 2.2 `.github/workflows/release.yml` 5 个 Release 附件路径
- [x] 2.3 确认无残留的 Android `lx-music-mobile-v*` 路径（仅剩
      未签名 IPA 的两处，按设计不动）

## 3. 文档

- [x] 3.1 `README.md` 本仓库下载入口
- [x] 3.2 `NOTICE` 仓库标识
- [x] 3.3 `docs/update-channel-analysis.md` 补迁移说明

## 4. 建仓库与推送

- [x] 4.1 `gh repo create cj-jssh/lx-music-mobile-ios --public`
- [x] 4.2 新 remote 推送 `main` + 全部 tags（`v1.9.2.1` 存在，
      `Build` 的 CheckVersion 按预期跳过发布，首次推送不产出
      Release）
- [x] 4.3 GitHub 侧 `ios-verify` 5 个 job 与 `Build` 实跑结果：首跑
      冒烟 job 在 `version_update_release` 假失败（断言里写死旧仓库
      名），改为按 `package.json` 拼接后全绿（run 48752443454）
- [x] 4.4 匿名请求
      `raw.githubusercontent.com/cj-jssh/lx-music-mobile-ios/main/publish/version.json`
      返回 200，内容 `1.9.2.1`
