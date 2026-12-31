![七拍 应用横幅与一周示意课表](assets/cover.svg)

# 七拍

原生、无广告的 Android 课程表应用（原名「课间」），课表数据保存在本地。

作者 [@chongbiaoying](https://github.com/chongbiaoying)

## 下载最新稳定版

当前稳定版本为 v1.6.1，支持 Android 8.0 及以上系统，公开版不含个人课表。

- [直接下载 KeJian-Android.apk](https://github.com/chongbiaoying/kejian-updates/releases/latest/download/KeJian-Android.apk)
- [查看最新 Release 说明与校验文件](https://github.com/chongbiaoying/kejian-updates/releases/latest)

原「课间」老用户及旧版本升级请直接覆盖安装，原有仓库与下载链接保持兼容，切勿先卸载，以免清除本地课表。

## 核心特色

| 特性 | 说明 |
| --- | --- |
| 多视图课表 | 主界面底部切换「周课表」「日课表」「列表」，顶部选周或左右翻周，灰色区分非本周课程。 |
| 作息与时间 | 直接输入数字如 `830` 得 `08:30`，支持 ±5 分钟微调、时长联动下课与按原课间顺推同段节次。 |
| 教务与手动排课 | 支持教务 PDF 与岭南师范学院教务导入，也可点击空白格手动添加课程并管理多学期。 |
| 桌面小组件 | 提供 4x4 一周与 2x2 当日组件，支持放大尺寸及「透明」「轻透」「实色」外观。 |
| 本地与无广告 | 原生应用无广告，课表数据存于设备本地，检查更新不上传课表。 |

## 快速上手

1. 下载并安装 `KeJian-Android.apk`，首次安装按系统提示授予安装应用权限。
2. 点击右上角齿轮进入「开学日期」，选择真实开学日即可，应用会自动以所在周周一作为第一周起点。
3. 进入「节次与作息」自动推算整天作息并保存。
4. 点击右下角导入课表，或点击空白格手动添加课程，再按需添加桌面小组件。

## 文档导航

- [使用指南](docs/GUIDE.md) 涵盖初次设置、课表浏览、教务导入、桌面小组件与应用内更新。
- [隐私与联网说明](docs/PRIVACY.md) 说明本地存储、联网场景、权限提示与安全建议。
- [更新日志](CHANGELOG.md) 查看各版本主要变化与发布记录。

## 仓库说明

本仓库仅发布签名 APK 与配套文档，不包含应用源代码。

仓库默认分支保持为 `main`，根目录仅保留最新 `KeJian-11.apk` 与 `version.json` 以配合手机应用内更新。常规下载请使用 [最新 Release](https://github.com/chongbiaoying/kejian-updates/releases/latest) 中的 `KeJian-Android.apk`，历史版本可在 [Releases](https://github.com/chongbiaoying/kejian-updates/releases) 中查阅。
