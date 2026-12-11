## 背景与约束

`v1.9.2..v1.9.4` 只有 11 个提交、13 个文件，与上次同步
（`sync-upstream-v192`）同量级。fork 与上游的最近共同基线是
`v1.8.4`（`d295604`），v1.9.0 以后的提交在 fork 侧都以压平的
形式存在，直接 `git merge v1.9.4` 会把 v1.9.0~v1.9.2 全部重放
一遍并大面积冲突。继续沿用 cherry-pick 实质提交的做法。

## 决策

1. **只 cherry-pick 实质提交。** 四个版本号提交
   （`223a2ee0`、`c327852a`、`94a9dd3c`、`c7ea485b`）只含版本号、
   CHANGELOG 与 `publish/` 元数据，与 fork 后辍规则和单源发布
   通道冲突，跳过。
2. **`94a9dd3c` 里的依赖行单独取。** 该提交主体是版本号，但夹带
   `react-native-track-player` 的 fork commit 升级
   （`d76fe8f → 755501d`）。依赖升级属于同步内容，按行手工应用，
   不整提交 cherry-pick。
3. **`1847bd04` 不重复应用。** fork 的 `src/core/music/utils.ts`
   已经是去掉 `as any` 的版本（与 `v1.9.4` 内容一致），再
   cherry-pick 只会产生空提交。
4. **`package-lock.json` 取上游 hunk 后由 `npm ci` 复核。**
   `lrc-file-parser` 与 track-player 的 resolved/integrity 随上游
   一并落地，再用干净安装验证锁文件自洽。
5. **同步与发布拆两个提交。** `release.yml` 的 CheckVersion 门闩
   在 `package.json` 版本对应 tag 不存在时触发完整签名发布。版本
   号与代码同步一起进 `main` 会让 push 即发布，拆开后代码先验证，
   发布时点单独控制（同 `sync-upstream-v192`）。
6. **版本号取 `1.9.4.1`。** 上游版本号 + fork 递增后缀，与
   `1.9.1.1` / `1.9.1.2` / `1.9.2.1` 规则一致；`versionCode`
   81 → 82（上游 v1.9.4 自身也用 81，fork 必须继续递增以免与已
   发布版本号重复）。

## 验证策略

- 同步提交后：`npm ci`（干净依赖树）、`npm test`、
  `npm run lint`、`tsc --noEmit`（对比基线 21 个错误，不新增）、
  `openspec validate --all`
- CI：推送后 `ios-verify` 五个 job 全绿，再提交发布
- 真机：音频卸载迁移与 wy 歌单加载均为运行期网络/Android 行为，
  本地无法实证；由 CI 的 android-regression 与 js-verify 覆盖
  静态部分，运行期留作剩余风险
