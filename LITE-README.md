# 解题簿 Lite 2.0.3

面向老设备的原生 Android 解题客户端，最低支持 **Android 4.0（API 14）**。  
这一版向完整版靠拢：支持一图多题拆分、题目标签切换、历史对话、推理过程和 KaTeX 完整公式。

## 这版有什么

- 默认接入 **DeepSeek**（`deepseek-flash`），设置里可改 Base URL / Model，兼容 OpenAI Responses 服务
- 默认 **32K 上下文**（按字符裁剪历史）；思考强度默认 **高**，设置里按服务商切换档位
- **一图多题拆分**：拍一整页，先拆成多个题目标签，再逐题自动解答
- **题目标签**：显示原题号，可切换回看；停止后可继续未完成的题
- **历史对话**：本地保存题目、解答和追问；从左上角历史按钮进入
- **KaTeX 公式**：WebView + 本地 KaTeX 资源；块级公式先合并再渲染，失败时会显示提示
- **数学提示词**：与完整版共用同一份最新规范（又∵、另解、禁 ∑/阶乘、数轴作图）
- 附带 `scripts/check_latex.js`：用同一份 KaTeX 离线检查 Markdown 里的公式
- 文字提问、最多 3 张图片、连续追问
- 首页右上角三点图标：**API Key、Base URL、Model、思考档位、输出上限、深/浅主题**
- 不内置任何 API Key
- 安装包约 **4.9 MB**，arm64-v8a + armeabi-v7a

## 和完整版相比仍精简的地方

- 最多可附 3 张图（第一版实现为逐张添加）；没有多图队列
- 历史是弹窗列表，不是完整版的侧边栏
- 不提供导出/分享、错题本、完整版侧边栏动画
- 切换主题会重建界面；对话会从本地恢复
- 拍照仍使用系统相机的低清缩略图；相册图片压缩到 1280px
- Android 4.0 的系统 TLS/根证书环境很老，已内置 Conscrypt；如连接失败，建议在 4.4+ 设备上确认

## 安装

侧载 `jietibu-lite-2.0.3.apk`，允许“未知来源”。首次打开点右上角三点，填 DeepSeek API Key。

## 构建（arm64 Linux 已验证）

```bash
# 需要 JDK 21、Android SDK（android.jar 36）和 arm64 aapt2/d8
aapt2 compile --dir res -o build/res/resources.zip
aapt2 link -o build/base.apk -I $ANDROID_HOME/platforms/android-36/android.jar \
  --manifest AndroidManifest.xml --min-sdk-version 14 --target-sdk-version 28 \
  --version-code 5 --version-name 2.0.3 -R build/res/resources.zip \
  -A assets --java build/gen --auto-add-overlay
javac -source 8 -target 8 -bootclasspath $ANDROID_HOME/platforms/android-36/android.jar \
  -cp deps/classes.jar -d build/classes @build/sources.txt
d8 --min-api 14 --lib $ANDROID_HOME/platforms/android-36/android.jar --release \
  --output build/dex build/classes.jar deps/classes.jar
# 将 classes.dex、deps/jni/<abi>/libconscrypt_jni.so 加入 APK，zipalign 后 apksigner 签名
```

依赖：`org.conscrypt:conscrypt-android:2.5.2`（Apache-2.0），KaTeX 0.11.1（MIT）。

## LaTeX 检查脚本

源码里的 `scripts/check_latex.js` 使用同一份 KaTeX 检查公式：

```bash
node scripts/check_latex.js answer.md
# 或
cat answer.md | node scripts/check_latex.js
```

它会列出无法编译的公式、行号和块级/行内类型，发现错误时退出码为 1。
