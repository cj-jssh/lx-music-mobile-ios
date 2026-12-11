## 1. 身份字段

- [ ] 1.1 `package.json`：`name` = `lx-music-mobile-ios`、
      `author.name` = `cj-jssh`，`repository` / `bugs` / `homepage`
      指向新仓库
- [ ] 1.2 `package-lock.json`：根 `name` 与 `packages[""].name` 同步

## 2. 产物路径

- [ ] 2.1 `.github/actions/upload-artifact/action.yml` 5 个 APK 路径
- [ ] 2.2 `.github/workflows/release.yml` 5 个 Release 附件路径
- [ ] 2.3 确认无残留的 Android `lx-music-mobile-v*` 路径

## 3. 文档

- [ ] 3.1 `README.md` 本仓库下载入口与 fork 声明
- [ ] 3.2 `NOTICE` 仓库标识
- [ ] 3.3 `docs/update-channel-analysis.md` 补迁移说明

## 4. 建仓库与推送

- [ ] 4.1 `gh repo create cj-jssh/lx-music-mobile-ios --public`
- [ ] 4.2 新 remote 推送 `main`（含同步提交与身份提交）
- [ ] 4.3 GitHub 侧 `ios-verify` 5 个 job 与 `Build` 实跑结果
- [ ] 4.4 匿名请求新仓库的 `publish/version.json` 返回 200
