## Why

上游已发布 v1.9.3 与 v1.9.4（`v1.9.2..v1.9.4` 共 11 个提交），fork 的
`main` 停在 v1.9.2.1（上游 v1.9.2 已同步）。这段区间的实质内容是
四类修复：设置迁移逻辑重写（音频卸载被重置为关闭的根因）、歌词
时间标签解析、wy 歌单加载与 kg 搜索子项唯一标识，外加两个依赖
变化。音频卸载这一条对 Android 用户可见，其余为在线源与歌词
解析修复，fork 用户同样受影响，应当跟进。

## What Changes

- 同步上游 5 个实质提交：`e9ae9146`（迁移函数拆分，`2.0 → 2.1`
  链式迁移，修复每次启动把音频卸载改回关闭的问题）、
  `a9e769fb`（歌词时间标签补零改为定长两位，`lrc-file-parser`
  `^2.4.2 → ^2.5.0`）、`514be98f`（kg 搜索子项键取子项自身
  `Audioid`/`FileHash`）、`dfa893e7`（wy 歌单详情从 linuxapi
  转发改为 `eapi/batch`）、`5e349763`（`eapiRequest` 支持 cookie
  参数）、`d0e74cfa`（设置版本 `2.1 → 2.2`）
- 跟进依赖：`react-native-track-player` fork commit
  `d76fe8f → 755501d`。该变化夹在上游版本号提交 `94a9dd3c` 里，
  单独拆出，只改 `package.json` / `package-lock.json` 的依赖行
- 跳过：`223a2ee0`、`c327852a`、`94a9dd3c`、`c7ea485b` 四个纯
  版本号/CHANGELOG/`publish/` 元数据提交；`1847bd04` 的
  `as any` 移除在 fork 中已存在，无需重复应用
- 解冲突时保留 fork 身份：`package.json` 的 `author.name`、
  `repository.url` 不改回上游；`publish/version.json` 与
  `publish/changeLog.md` 走 fork 单源发布通道，上游段落不直接
  覆盖
- 发布提交（第二步）：版本号 `1.9.2.1 → 1.9.4.1`，`versionCode`
  81 → 82，pbxproj `MARKETING_VERSION` 对齐 `1.9.4`、
  `CURRENT_PROJECT_VERSION` 对齐 82，`publish/version.json` 与
  CHANGELOG 补 fork 段落

不改变：更新通道与发布流水线、Rust 加密核心、iOS 曲库与下载
功能、自定义源沙箱、分支模型。

## Capabilities

### Modified Capabilities

- 无。本变更是上游代码同步与版本发布，不改变已记录能力的契约；
  音频卸载默认值不变（v1.9.2 起已默认关闭），本次修的是「关闭
  状态在重启后被迁移逻辑改写」这一缺陷，属上游缺陷修复。

## Impact

- 代码：`src/config/migrateSetting.ts`、`src/config/setting.ts`、
  `src/config/defaultSetting.ts`、`src/core/music/utils.ts`（无实际
  差异，已在 fork 内）、`src/utils/musicSdk/kg/musicSearch.js`、
  `src/utils/musicSdk/wy/songList.js`、
  `src/utils/musicSdk/wy/utils/index.js`、
  `android/.../lyric/LyricPlayer.java`、`package.json` /
  `package-lock.json`、`publish/`、`CHANGELOG.md`
- 依赖：`lrc-file-parser` `2.4.2 → 2.5.0`（上游修复歌词标签解析
  的配套版本）；`react-native-track-player` fork commit
  `d76fe8f → 755501d`，差异仅 `MusicManager.java` 一行注释（关闭
  无缝播放与变速支持），纯 Android
- 设置迁移：存量用户首次启动会跑 `2.1 → 2.2` 迁移，`version` 字段
  被抬到 `2.2`，其余设置值不变
- Android：音频卸载保持默认关闭，且不再被启动流程改写
- iOS：代码侧无行为变化（依赖差异不含 iOS 文件）；歌词时间标签
  解析在两端共用 `lrc-file-parser`，属共享修复
- 风险：`eapi/batch` 是上游对 wy 接口的又一次改动，接口侧若再
  变化需再次跟进，fork 无额外兜底
