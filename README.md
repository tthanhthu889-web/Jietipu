<div align="center">
  <img src="icon.png" width="96" alt="解题簿" />
  <h1>解题簿 · Jietibu</h1>
  <p><strong>AI 学科解题工作台</strong><br />完整版 + Lite</p>
  <p>
    <img alt="Android 4.0+" src="https://img.shields.io/badge/Android-4.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white" />
    <img alt="Flutter" src="https://img.shields.io/badge/Flutter-3.47-02569B?style=flat-square&logo=flutter&logoColor=white" />
    <img alt="Full 1.4.7" src="https://img.shields.io/badge/Full-1.4.7-7E3C50?style=flat-square" />
    <img alt="Lite 4.9MB" src="https://img.shields.io/badge/Lite-4.9MB-7E3C50?style=flat-square" />
  </p>
</div>

> 拍一整页作业，按题号拆开，逐题讲清楚。  
> 一个给主力机，一个给旧安卓。

## ⚠️ 实验性功能：批改模式

**批改模式目前是实验性功能。** 手写体识别、题号切分和判分都可能出错，连笔、涂改、低清晰度、阴影和倾斜会明显放大误差。

建议搭配视觉/推理能力更强的模型使用，例如 **Qwen Max**、**GPT Sol**；使用前在设置中切换对应服务与模型。生成结果务必人工复核，不要直接作为最终成绩。

## 两个版本

| | 完整版 | Lite |
| --- | --- | --- |
| 定位 | 主力机、整页作业、批改 | 旧机、备用机、快速提问 |
| 最低系统 | Android 7.0 · API 24 | Android 4.0 · API 14 |
| 安装包 | 约 95 MB | 约 4.9 MB |
| 技术 | Flutter 3.47 | 原生 Java |
| 模型 | DeepSeek / Qwen / OpenAI 兼容 | 默认 DeepSeek，可配置兼容接口 |
| 图片 | 最多 10 张，多题自动拆分，支持跨页拼接 | 最多 3 张，多题自动拆分 |
| 公式 | 完整 LaTeX + MathJax / TikZ 示意图 | 本地 KaTeX 排版 |
| 上下文 | 全部历史，不裁剪 | 约 32K 字符裁剪 |
| 输出上限 | 4K–32K 可调 | 4K–32K 可调 |
| 思考强度 | 按服务商切换档位 | 按服务商切换档位，默认「高」 |
| 历史 | 历史记录页，日期分组 + 学科筛选 | 历史弹窗 |
| 主题 | 深色 / 浅色 + 六种强调色 | 深色 / 浅色 |
| API Key | 用户自备 | 用户自备 |

完整版没有单独的“上下文长度”设置，也不在客户端裁剪历史：每轮会带当前对话的全部历史，再带当前追问；实际可用窗口由所接模型决定。Lite 则按约 32K 字符裁剪历史。

完整版还独占：**跨页题多图拼接、题图高度调节、错题本、题图裁剪和批改模式**。

## 界面

<p align="center">
  <img src="github-cover.jpg" width="300" alt="解题簿封面" />
  <img src="github-math.jpg" width="300" alt="解题簿数学示意图" />
</p>

<p align="center"><sub>完整版：拍照解题与数学示意图渲染</sub></p>

## 为什么有两个版本

完整版用 Flutter 写成，界面和交互更完整，但 Flutter 已经不支持 Android 4.x，最低只能覆盖 Android 7.0。

Lite 用原生 Java 重写，才能下探到 Android 4.0，并把安装包压到 4.9 MB。Lite 2.0 已经补上一图多题、题目标签、历史对话和 KaTeX 公式，但老系统的 WebView、TLS 和性能仍不如完整版稳定。

不是「完整版删几个按钮」，而是两条独立的技术路线。

## 核心能力

### 完整版

- **打开即搜题**：取消空白首页，启动后直接进入拍题相机；拍完显示题图 + 答案面板
- **打开即新对话**：每次冷启动或点「继续拍」都会新开对话，旧对话留在历史
- **整页拆题**：一张图里有多道题，先按题号切分，再逐题解答；底部题号切换，原题号保留
- **跨页题**：连拍或相册多选至少 2 张照片，按拍摄/选择顺序上下拼接成一张图，再交给模型
- **三科预设**：语文、数学、英语分别使用对应的长提示词
- **统一答案格式**：三科都不写试卷大标题；先写加粗的 `**答案**:`，换行写答案，`---` 分隔，再写加粗的 `**解析**`
- **LaTeX 公式**：支持 `$...$`、`$$...$$`、`\(...\)`、`\[...\]`，长公式可横滑
- **MathJax 示意图**：模型用带 `mathjax` 标记的代码块输出数轴、几何示意图，回答里直接渲染为 SVG；复杂图可用 `tikz` 代码块
- **TikZ 示意图**：内置 TikZJax，`tikz` 代码块在 Android 端编译为 SVG；普通公式仍走本地公式排版
  - TikZ 首次编译会加载约 6 MB 本地引擎，可能等待数秒；Android 7 的老 WebView 若不支持 WebAssembly，会回退为 LaTeX 原文
  - Web 版不支持 TikZ/MathJax 的 WebView 编译，显示 LaTeX 原文
- **思考强度**：DeepSeek（无/低/高/最高）、Qwen（无/低/高/极高）、OpenAI（无/低/中/高/极高/最高）
- **回答卡片**：不显示助手名/思考徽标/用时；思考过程居中放在答案卡片上方，复制与重新生成在卡片底部
- **题图可调**：答案面板顶部的小横条可上下拖动，最低约 18%，最高随屏幕保留答案区最小高度自动限制；高度会保存
- **历史记录页**：按日期分组，显示题图缩略图、学科、共 N 题；支持学科筛选、重命名、删除、新建
- **六种强调色**：雾蓝 / 黛青 / 暮紫 / 松石 / 琥珀 / 石墨
- **拍题相机**：顶部选科目，左上角设置（思考强度也在里面）与历史，支持拍单题 / 拍整页 / 跨页题与作业批改
- **错题本**：从题目菜单收录题干与解答，按时间查看、删除或清空
- **题图裁剪**：发送前拖动取景框，裁掉无关区域后重新编码
- **批改模式（实验性）**：上传已完成作业，AI 逐题判对错，拖动 ✔ / ✕ 标记，生成原图批改图并分享
- **流式解答**：逐字输出，可停止、重试、复制
- **思考过程优化**：展开后纯文本限高滚动，长思考不再反复排版 LaTeX
- **深色 / 浅色主题**

### Lite

- **4.9 MB**，Android 4.0 起可安装
- **一图多题拆分**：先拆题，再按题号逐题自动解答
- **题目标签 + 历史对话**：可切换题目、回看旧对话
- **KaTeX 公式**：本地资源，支持块级和行内公式
- **完整设置**：API Key、Base URL、Model、思考档位、输出上限、深/浅主题
- **32K 上下文**：按字符裁剪历史
- 文字、最多 3 张图片、连续追问
- 内置 Conscrypt，为 Android 4.0 补 TLS 1.2

## 更新记录

当前完整版 **v1.4.7**，上一版 **v1.3.3.1**。这一轮主要变化：

- 新相机、答题页、历史记录页与六种强调色
- 跨页题多张照片按顺序上下拼接
- 题图高度可拖动调节，答案区随之增减
- 语文 / 数学 / 英语提示词统一为加粗 `**答案**:` → `---` → 加粗 `**解析**`
- 冷启动和「继续拍」新开对话，旧对话保留
- 移除重复的历史按钮和竖排题号

完整说明见 Release 页面：[V.1.4.7](https://github.com/tthanhthu889-web/Jietipu/releases/tag/V.1.4.7)。

## 快速开始

> 两个版本都**不内置 API Key**。请自备 API Key，API 按量计费。

1. 在 [Releases](https://github.com/tthanhthu889-web/Jietipu/releases) 下载 APK：
   - 完整版：`jietibu-v1.4.7-android-arm64.apk`
   - Lite：`jietibu-lite-2.0.3.apk`
2. 允许「未知来源」，侧载安装。
3. 打开 App：
   - **完整版**：点拍题页左上角「设置」，填 API Key、Base URL、Model；思考强度也在设置里。
   - **Lite**：点右上角 `⋮`，填 API Key、Base URL、Model，可切换思考档位与深/浅主题。
4. 顶部选语文 / 数学 / 英语，用相机拍题或从相册选图，开始解答。
5. 历史对话从拍题页左上角的时钟入口进入；错题本在拍题页右上角；批改模式在「拍题答疑 / 作业批改」里切换，结果请人工复核。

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
- API Key、对话记录和错题本保存在本机。换机、卸载或清空数据会丢失，当前没有云同步。
- AI 生成内容可能出错，尤其是计算和步骤；请把它当作学习参考，关键结论自己核对。
- **批改模式的手写识别和判分误差较大**，建议使用 Qwen Max / GPT Sol 等模型，并逐题人工复核。
- 错题本目前只保存题干和解答文本，不保存题图。
- 跨页题建议控制在 2–4 页；图片越多，拼接文件和请求体越大。
- 拆题由模型按文本拆分，题图不会被自动切成每道题各一张独立图片。
- Lite 的 Android 4.0 能安装，但老系统的 TLS/根证书环境很旧；连接失败时建议换 Android 4.4+ 设备。
- Lite 切换主题会重建界面；对话会从本地恢复。

## 已知限制 / Roadmap

- [x] 完整版：三科预设、整页拆题、LaTeX、历史记录页、思考强度、错题本、题图裁剪、批改模式、跨页题多图拼接、题图高度调节、六种强调色
- [x] Lite：Android 4.0+、4.9 MB、多题拆分、历史对话、KaTeX、完整设置
- [ ] 批改模式：更稳的手写识别、自动题号定位、批量批改
- [ ] 导出 PDF / 长图 / 分享（除批改图外）
- [ ] 错题本保存题图、按学科筛选、全文搜索
- [ ] 透视校正、文档矫正
- [ ] 正式 release 签名与 AAB
- [ ] iOS（暂未支持）

## License

仓库尚未添加 `LICENSE`；发布前请选择许可证。第三方依赖遵循各自许可证，包括 Flutter（BSD-3-Clause）、Conscrypt（Apache-2.0）、KaTeX（MIT）、MathJax（Apache-2.0）、TikZJax（GPL-3.0+，公开发布前需评估 GPL 合规）和 Noto Sans SC（SIL OFL 1.1）。

<details>
<summary>English</summary>

**Jietibu** is an AI homework workspace with two Android builds:

- **Full** — Flutter, Android 7+, ~95 MB. Photo-to-multi-question splitting, cross-page photo stitching, Chinese/math/English presets, full LaTeX with MathJax/TikZ diagrams, history page, six accent colors, draggable image height, wrong-question notebook, image cropping, and an **experimental grading mode**.
- **Lite** — native Java, Android 4.0+, ~4.9 MB. One-page multi-question splitting, question tabs, history, KaTeX rendering, configurable provider/model/effort/output, and up to 3 images.

Both ship without an API key. Conversations stay on-device; requests go directly to the model endpoint you configure. A killed-and-relaunched app or a tap on “继续拍” starts a new conversation while old ones stay in history. AI output is for study reference only.

> ⚠️ **Grading mode is experimental.** Handwriting recognition, question splitting and verdicts can be wrong. Use stronger vision/reasoning models such as **Qwen Max** or **GPT Sol**, and review every result manually.

</details>
