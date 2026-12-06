# 解题簿 · Jietibu

AI 学科解题工作台，完整版 + Lite 双版本。

![Android](https://img.shields.io/badge/Android-4.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-3.47-02569B?style=flat-square&logo=flutter&logoColor=white)
![Lite](https://img.shields.io/badge/Lite-3.7MB-7E3C50?style=flat-square)

## 两个版本

| | 完整版 | Lite |
|---|---|---|
| 系统 | Android 7+ | Android 4.0+ |
| 包大小 | 约 92 MB | 约 3.7 MB |
| 技术 | Flutter | 原生 Java |
| 模型 | DeepSeek / Qwen / OpenAI 兼容 | 仅 DeepSeek |
| 图片 | 多图、多题拆分 | 单图、一图一题 |
| 公式 | 完整 LaTeX | 轻量排版 |
| 上下文 | 4K-32K可修改 | 约 32K |
| 思考 | 按服务商可调 | 固定高 |
| 历史 | 侧边栏 | 不保存 |
| Key | 自备 | 自备 |

**完整版**：拍整页作业，按题号拆开逐题讲；三科预设；LaTeX；历史对话；可调思考强度。

**Lite**：3.7 MB，Android 4.0 起；DeepSeek-only；32K 上下文；固定高思考；右上角三点设置 Key 与主题；内置 Conscrypt 补 TLS。

## 快速开始

1. 在 Releases 下载 APK。
2. 允许未知来源安装。
3. 完整版：侧边栏底部设置；Lite：右上角三点。
4. 填自己的 DeepSeek Key，选学科，拍题或输入。

> 不内置 API Key，API 按量计费。目前仅 Android。

## 构建

完整版：Flutter 3.47+ / JDK 17/21 / Android SDK 36

```bash
cd jietibu
flutter pub get
flutter build apk --debug --target-platform android-arm64
```

Lite：`aapt2 + javac + d8 + zipalign + apksigner`，详见 `lite/LITE-README.md`。

## 隐私与边界

- 无账号、无广告、无后端；题目直接发送到你配置的模型接口。
- Key 与对话保存在本机，卸载会丢失。
- AI 会出错，请核对；Lite 的 Android 4.0 TLS 环境较老，建议 4.4+。
- 当前 APK 为调试签名，正式上架需 release keystore。

## License

尚未添加 LICENSE；第三方依赖遵循各自许可证（Flutter BSD-3-Clause、Conscrypt Apache-2.0、Noto Sans SC SIL OFL 1.1）
