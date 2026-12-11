本版本同步上游 v1.9.4。Android 行为变化仅来自上游同步；iOS 无行为变化。

### 变更（同步上游 v1.9.3 / v1.9.4）

- 修复音频卸载开关在应用启动后被重置为关闭的问题（设置版本升至 2.2）
- 修复某些歌词时间标签解析错误（`lrc-file-parser` 升级到 2.5.0）
- 修复 wy 歌单无法加载的问题
- 修复 kg 搜索结果子项唯一标识生成错误
- 升级 track-player 播放依赖（Android）

### 其他

- 仓库迁到 cj-jssh/lx-music-mobile-ios，应用内检查更新与 APK 下载
  地址随之变更；APK 签名沿用同一 keystore 才能覆盖安装
- iOS 包为未签名 IPA，需 AltStore / SideStore 重签安装
