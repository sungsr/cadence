# Cadence

Android 音乐播放器（Subsonic / Navidrome 客户端），Jetpack Compose 实现。

本仓库目前只作为**发布通道**：应用内「设置 → 检查更新」先读 `updates/latest.json`，
读不到再回落 GitHub Releases，最后用浏览器打开发布页下载 APK。源码暂未公开。

- 当前版本：0.2.0
- 更新清单：`updates/latest.json`，只有 `version` / `notes` / `url` 三个字段
- 发版流程：打 tag → Draft a new release → 贴更新说明 → 拖入 APK → Publish release
- 声明：Cadence 是独立第三方播放器，与 Navidrome 官方无关；只播放你自有且拥有合法权利的音乐。
