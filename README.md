<div align="center">
  <img src="icon.png" width="96" alt="解题簿" />
  <h1>解题簿 · Jietibu</h1>
  <p><strong>AI 学科解题工作台</strong><br />完整版 + Lite</p>
  <p>
    <img alt="Android 4.0+" src="https://img.shields.io/badge/Android-4.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white" />
    <img alt="Flutter" src="https://img.shields.io/badge/Flutter-3.47-02569B?style=flat-square&logo=flutter&logoColor=white" />
    <img alt="Lite 3.7MB" src="https://img.shields.io/badge/Lite-3.7MB-7E3C50?style=flat-square" />
    <img alt="No bundled key" src="https://img.shields.io/badge/API%20Key-BYOK-9A6A2F?style=flat-square" />
  </p>
</div>

> 拍一整页作业，按题号拆开，逐题讲清楚。  
> 一个给主力机，一个给旧安卓。

## 两个版本

| | 完整版 | Lite |
| --- | --- | --- |
| 定位 | 主力机、整页作业 | 旧机、备用机、快速提问 |
| 最低系统 | Android 7.0 · API 24 | Android 4.0 · API 14 |
| 安装包 | 约 92 MB | 约 3.7 MB |
| 技术 | Flutter 3.47 | 原生 Java |
| 模型 | DeepSeek / Qwen / OpenAI 兼容 | 仅 DeepSeek |
| 图片 | 最多 3 张，多题自动拆分 | 单张，一图一题 |
| 公式 | 完整 LaTeX 排版 | 轻量符号/分式排版 |
| 上下文 | 自动裁剪最近对话 | 约 32K 字符 |
| 思考强度 | 按服务商切换档位 | 固定「高」 |
| 历史 | 侧边栏多对话 | 仅当前会话，不保存 |
| 主题 | 深色 / 浅色 | 深色 / 浅色 |
| API Key | 用户自备 | 用户自备 |

## 界面

<p align="center">
  <img src="full-home.png" width="300" alt="解题簿首页" />
  <img src="full-reasoning.png" width="300" alt="思考强度设置" />
</p>

<p align="center"><sub>完整版：首页与思考强度设置</sub></p>

## 为什么有两个版本

完整版用 Flutter 写成，界面和交互更完整，但 Flutter 已经不支持 Android 4.x，最低只能覆盖 Android 7.0。

Lite 用原生 Java 重写，才能下探到 Android 4.0，并把安装包压到 3.7 MB；代价是不做多题拆分、历史会话和完整 LaTeX。

不是「完整版删几个按钮」，而是两条独立的技术路线。

## 核心能力

### 完整版

- **整页拆题**：一张图里有多道题，先按题号切分，再逐题解答
- **三科预设**：语文、数学、英语分别使用对应的长提示词
- **LaTeX 公式**：支持 `$...$`、`$$...$$`、`\(...\)`、`\[...\]`，长公式可横滑
- **思考强度**：DeepSeek（无/低/高/最高）、Qwen（无/低/高/极高）、OpenAI（无/低/中/高/极高/最高）
- **历史侧边栏**：新建、切换、重命名、删除对话；记录保存在本机
- **流式解答**：逐字输出，可停止、重试、复制
- **深色 / 浅色主题**

### Lite

- **3.7 MB**，Android 4.0 起可安装
- **仅 DeepSeek**：接口和 `deepseek-flash` 模型固定
- **32K 上下文**：按字符裁剪历史
- **思考强度固定「高」**
- 文字、单张图片、连续追问
- 右上角一个三点图标：API Key + 深/浅主题
- 内置 Conscrypt，为 Android 4.0 补 TLS 1.2

## 快速开始

> 两个版本都**不内置 API Key**。请自备 DeepSeek Key（完整版也支持其他 OpenAI Responses 兼容接口），API 按量计费。

1. 在 [Releases](https://github.com/tthanhthu889-web/Jietipu/releases) 下载 APK：
   - 完整版：`jietibu-v1.2.2-android-arm64.apk`
   - Lite：`jietibu-lite-1.0.0.apk`
2. 允许「未知来源」，侧载安装。
3. 打开 App：
   - **完整版**：侧边栏底部「设置」填 API Key、Base URL、Model；首页右上角切换思考强度。
   - **Lite**：点右上角 `⋮`，填 DeepSeek API Key，可切换深/浅主题。
4. 选学科、输入题目或添加图片，开始解答。

> 当前 APK 为调试签名，适合个人侧载；正式上架需要 release keystore 与 AAB。

## 从源码构建

### 目录

```text
jietibu/    完整版（Flutter）
lite/       Lite（原生 Android）
```

### 完整版

环境：Flutter 3.47+、JDK 17/21、Android SDK 36。

```bash
cd jietibu
flutter pub get
flutter build apk --debug --target-platform android-arm64
```

Web 预览：

```bash
flutter build web --release
```

ARM64 Linux / PRoot 构建时，需要原生 aarch64 build-tools，并在 `~/.gradle/gradle.properties` 指向 aarch64 `aapt2`：

```properties
android.aapt2FromMavenOverride=/path/to/build-tools/36.0.0/aapt2
```

可参考 [ADT](https://github.com/soobujmiah/adt) 安装原生 Android build-tools。

### Lite

Lite 的构建链路是 `aapt2 + javac + d8 + zipalign + apksigner`，不依赖 Gradle。完整步骤见 Lite 目录中的 `LITE-README.md`。

依赖：

- JDK 21
- Android SDK（`android.jar` 36）
- 原生 aarch64 `aapt2`、`d8`
- [`org.conscrypt:conscrypt-android:2.5.2`](https://search.maven.org/artifact/org.conscrypt/conscrypt-android/2.5.2/aar)（Apache-2.0）

## 隐私与边界

- 没有账号系统、广告、分析 SDK 和后端服务器；题目直接发送到你配置的模型接口。
- API Key 和对话记录保存在本机。换机、卸载或清空数据会丢失，当前没有云同步。
- AI 生成内容可能出错，尤其是计算和步骤；请把它当作学习参考，关键结论自己核对。
- Lite 的 Android 4.0 能安装，但老系统的 TLS/根证书环境很旧；连接失败时建议换 Android 4.4+ 设备。
- Lite 切换主题会重建界面，当前会话不保留。

## 已知限制 / Roadmap

- [x] 完整版：三科预设、整页拆题、LaTeX、历史侧边栏、思考强度
- [x] Lite：Android 4.0+、3.7 MB、DeepSeek-only、32K 上下文
- [ ] 导出 PDF / 长图 / 分享
- [ ] 错题本、收藏、全文搜索
- [ ] 拍照裁剪、透视校正、多页合并
- [ ] 正式 release 签名与 AAB
- [ ] iOS（暂未支持）

## License

仓库尚未添加 `LICENSE`；发布前请选择许可证。第三方依赖遵循各自许可证，包括 Flutter（BSD-3-Clause）、Conscrypt（Apache-2.0）和 Noto Sans SC（SIL OFL 1.1）。发布时请一并补充 `NOTICE`。

<details>
<summary>English</summary>

**Jietibu** is an AI homework workspace with two Android builds:

- **Full** — Flutter, Android 7+, ~92 MB. Photo-to-multi-question splitting, Chinese/math/English presets, full LaTeX, history sidebar, provider-specific reasoning effort.
- **Lite** — native Java, Android 4.0+, ~3.7 MB. DeepSeek-only, 32K context, fixed high reasoning, one image per question, lightweight formula formatting.

Both are BYOK: no API key is bundled. Conversations stay on-device; requests go directly to the model endpoint you configure. AI output is for study reference only.

</details>
