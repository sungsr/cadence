# Cadence

Android 音乐播放器（Subsonic / Navidrome 客户端），Jetpack Compose 实现。

本仓库目前只作为**发布通道**：应用内「设置 → 检查更新」先读 `updates/latest.json`，
读不到再回落 GitHub Releases，最后用浏览器打开发布页下载 APK。源码暂未公开。

- 当前版本：0.9.1
- 更新清单：`updates/latest.json`，含 `version` / `notes` / `url` / `apkUrl` 四个字段
- 发版流程：打版本 tag → 建 Release 并上传安装包附件 `Cadence-<版本>.apk` → 同步 `updates/latest.json` → 刷新 CDN 缓存
- 声明：Cadence 是独立第三方播放器，与 Navidrome 官方无关；只播放你自有且拥有合法权利的音乐。
