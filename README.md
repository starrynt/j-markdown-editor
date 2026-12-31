<a name="readme-zh"></a>

[简体中文](#readme-zh) · [English](#readme-en)

<p align="center"><img src="assets/app-desktop.png" width="64" height="64" alt="Jote"></p>

<h1 align="center">Jote</h1>

<p align="center">**一站式 Markdown 知识工作台** 写作、阅读、知识整理、任务管理、AI 协作与成果输出。</p>

[**↓ 下载**](#下载) · [反馈](https://github.com/starrynt/j-markdown-editor/issues)

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/jote-065-workspace-hero.webp">
  <img src="assets/jote-065-workspace-hero.webp" alt="Jote 知识工作台" width="960">
</picture>

Windows · macOS · Linux · Android ／ 本地文件，标准 Markdown ／ 无需账号，打开就写

01 / NATIVE CORE · 桌面版

## 原生性能，长文档也流畅。

桌面与移动端功能范围不同；以下为桌面版 0.65.0 的功能概览。Android 版功能详见独立页面。

| **C++ / Qt** | **100 万+** | **≈ 43 MB** |
| :--- | :--- | :--- |
| 原生桌面性能 | 超长文档照常编辑 | 便携版依然小巧 |
| 编辑与渲染直接运行在本机。 | 按需加载，输入、滚动与查找保持响应。 | 体积小巧，公式与图表离线可用。 |

![官网功能示意](assets/long-document.png)

02 / EDIT WHAT YOU SEE

## 直接编辑，自然成稿。

![官网功能示意](assets/editing.png)

`### 所见即所得`

### 正文与源码，随时切换

切换模式保留光标，继续编辑不迷路。

![官网功能示意](assets/split-panes.png)

`### 像代码编辑器一样分栏`

### 资料、草稿和结果并排打开

分栏对照文档，光标与滚动同步。

![官网功能示意](assets/table-editing.png)

`### 行列级快速编辑`

### 表格直接编辑

点击录入，快捷增删行列、调整对齐。

03 / DOCUMENT MIND MAP · 桌面版

## 用脑图，整理文章结构。

标题自动生成脑图，拖动节点即可整理章节。正文与脑图共用一份 Markdown。

![官网功能示意](assets/document-mindmap.png)

卡片 / 最小模式 · 章节拖拽 · 键盘构思 · 大纲同步

文档脑图用于整理章节；Mermaid 思维导图属于正文图表。

04 / KNOWLEDGE & TASKS

## 整理知识，推进任务。

<img src="assets/jote-065-workspace-board.webp" alt="Jote 任务看板" width="100%">

Windows 0.65.0 实际界面，任务卡片的优先级、标签、截止日期及完成状态。

### 任务看板

把 Markdown 章节和任务转为卡片，排序、筛选、归档及跟踪完成进度。

- 同一份 Markdown 支持编辑、脑图与看板视图。
- 便笺支持颜色、自动保存、搜索、日历与时间轴视图。
- 独立工作区与灵活分栏，让不同项目拥有自己的工作环境。

05 / FORMULAS & DIAGRAMS

## 公式与图表，边写边看。

LaTeX 独立编辑器

<img src="assets/jote-065-workspace-formula.webp" alt="Jote 0.65 公式编辑器" width="100%">

Windows 0.65.0 实际界面，示例公式与实时预览。

### 直观编辑公式

搜索符号与公式模板，插入后直接填写占位内容，源码与预览同步。

搜索与收藏 · 最近使用 · 模板与占位输入

Mermaid 独立编辑器

<img src="assets/jote-mermaid-illustration.webp" alt="Jote 的 Mermaid 流程图" width="100%">

早期 Jote 实际界面 · 功能示意

### 轻松绘制图表

模板起步，支持节点改名、连线与键盘操作。

源码高亮与补全 · 实时预览 · 滚轮直接缩放

可视化操作因图种而异，复杂内容可编辑源码。

06 / WRITE WITH AI · 桌面版

## 在文档旁讨论，在光标处试改。

<img src="assets/jote-ai-revision-zh.webp" alt="Jote 的选区改写预览和保留、还原操作" width="100%">

早期 Jote 实际界面。使用本地演示回复展示选区改写流程，未调用在线模型。

### 先看结果，再决定保留

选中文字，按 `Ctrl` + `J` 试改。保留、还原或继续追问，由你决定。

- 对话随文档保存，侧栏与悬浮窗口切换。
- 自由配置模型，支持图片消息。
- 读取文档与执行操作需经批准。
- 可连接搜索服务，获取参考来源。
- 翻译、润色、摘要与解释；支持词典和生词记录。

### 本机 Agent 协作

默认关闭的本机 CLI / MCP 接入，按文档授权，支持任务卡片、状态和对话；敏感操作需要确认。

AI 需自行配置模型，费用与能力由服务商决定。

YOUR FILES / YOUR CLOUD

## 本地与云端，一处管理。

<img src="assets/jote-cloud-workspace-zh.webp" alt="Jote 云盘工作区的文件树、文件状态及正在编辑的文档" width="100%">

早期 Jote 实际界面。示例云盘使用本地测试服务与演示文件，不含真实账号或个人资料。

### 连接你已有的存储

连接 Nextcloud、WebDAV 或 SMB，与本地文件统一管理。

- 本地与云端互传，支持拖拽和批量操作。
- 文档与相对图片按需加载。
- 缓存、离线与云端模式分别设置。
- 同步异常保留本机修改，文件状态清晰可见。

需自有账号或共享权限；离线使用会下载所选内容。

07 / READ & PUBLISH

## 专注阅读，自在交付。

`阅读模式`

### 适合长文的阅读空间

自动宽度、专注阅读、连续阅读与独立分栏。

`打印预览`

### 分页与连续预览

单页、双页、连续滚动、缩放和页面总览。

`布局与工作区`

### 按自己的习惯工作

灵活停靠工具栏、侧栏和布局管理；不同工作区互不影响。

`导出与交付`

### 从 Markdown 到成品

导出 PDF、Word、HTML；标准 Markdown 文件仍可自由使用。

<img src="assets/jote-065-workspace-reading.webp" alt="Jote 打印预览" width="100%">

Windows 0.65.0 实际界面，双页打印预览与悬浮工具栏。

08 / YOUR WORKFLOW

## 从整理资料，到交付成稿。

`PDF / DOCX / HTML`

### 一篇文档，多种交付

导出 PDF、Word 与单文件 HTML。

`主题 → 文档风格`

### 让文档适合你的阅读习惯

调整字体、颜色与留白，保存自己的风格。

`Ctrl / Shift 多选`

### 把文件一起整理

多文件夹、批量操作与快速筛选，整理更高效。

`源码编辑`

### 细节仍由你控制

查找替换、行号与章节折叠，细节随你掌控。

<img src="assets/jote-theme-illustration.webp" alt="Jote 文档风格编辑器" width="100%">

早期 Jote 实际界面 · 功能示意

08 / README

## 常见问题

<details>
<summary>文档脑图与 Mermaid 思维导图有什么区别？</summary>

文档脑图直接使用文章的标题层级，修改节点就是修改原 Markdown 章节；Mermaid 思维导图是文档中的图表代码块，两者可同时使用。文档脑图已包含在当前桌面版中。

</details>

<details>
<summary>文档保存在哪里？</summary>

保存在你选择的本地目录，格式为标准 UTF-8 Markdown。粘贴的图片进入文档旁的资源目录。

</details>

<details>
<summary>需要联网吗？</summary>

本地编辑、公式和图表渲染无需联网。云盘同步、远程图片、更新检查及远程 AI 服务需要网络；本地模型的联网要求由其部署方式决定。

</details>

<details>
<summary>AI 是免费内置的吗？会自动上传文档吗？</summary>

软件不附带模型额度，需自行配置兼容的模型服务，费用由服务商决定。只有主动使用 AI 时才向所选服务发送消息；读取文档或发送选区默认需要批准。选择完全访问权限后，关联文档的技能操作不再逐项询问。详见 [隐私说明](https://markdown.wenlj.cn/privacy.html)。

</details>

<details>
<summary>公式和图表可以全部用鼠标编辑吗？</summary>

常用公式结构、矩阵和部分 Mermaid 图种支持直接编辑；不同图种的可视化能力不同。复杂语法可在独立窗口左侧编辑源码，右侧实时预览。

</details>

<details>
<summary>导出会保留全部效果吗？</summary>

支持 PDF、Word 和 HTML，表格、图片及已支持的公式和图表可随文档导出。Word 使用文档样式重建布局，不保证与屏幕逐像素一致；不同阅读软件的显示也可能有差别。

</details>

<details>
<summary>支持哪些系统？</summary>

桌面版的安装包和对应系统请见上方下载区。安卓版需要 Android 8.0 或更高版本。[查看安卓版介绍与下载](#安卓版)。

</details>

<details>
<summary>下载时提示“不常下载”怎么办？</summary>

这是 Edge SmartScreen 的下载信誉提示，不等于已检测出病毒。当前官网安装包和便携包中的程序尚未配置受信任的代码签名，新版本也可能缺少足够的下载信誉。

1. 确认从本仓库的 GitHub Releases 下载，并核对下方 [SHA-256 校验清单](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/SHA256SUMS.txt)；校验值一致仅说明文件与发布包一致。
2. 确认来源并决定继续时，可在 Edge 下载列表中打开该项的“…”菜单，选择“保留”；若还有确认页面，再选择“显示更多 → 仍然保留”（名称可能因版本不同）。
3. 若提示明确检测到病毒或恶意软件，不要按普通信誉提示处理，请记录检测名称并反馈。

保留下载不会解除 Windows 的安装拦截。了解 [微软 SmartScreen 下载检查](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-security-smartscreen)。

</details>

<details>
<summary>安装或更新提示“此应用的一部分已被阻止”怎么办？</summary>

若同时显示“无法确认是谁发布了这些功能”，可能是 Windows 11 智能应用控制拦截了未受信任的安装包或组件。软件内的“无法启动更新安装程序”也可能由此引起，不能只凭这一条软件提示确定原因。

1. 打开“Windows 安全中心 → 应用和浏览器控制 → 智能应用控制设置”，查看是否开启。
2. 需要确认被拦截文件时，按 Win+R 输入 `eventvwr.msc`，进入“应用程序和服务日志 → Microsoft → Windows → CodeIntegrity → Operational”，查看失败时间附近的记录，将文件路径和原因反馈给我们。这类记录可能不在病毒防护历史中。
3. 若确认是智能应用控制拦截，且你信任下载来源，可自行决定是否关闭该功能后重试。关闭会减少对不受信任应用的保护，影响所有应用；它不会同时关闭 Defender 杀毒及实时保护。不需要关闭其它安全功能。

受信任的代码签名是发布端的长期改进方向；更换下载地址或清理缓存不能解决签名策略拦截。详见 [微软智能应用控制问答](https://support.microsoft.com/en-gb/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions)。

</details>

<details>
<summary>能添加白名单，或安装后重新开启智能应用控制吗？</summary>

智能应用控制目前不支持单独放行某个应用。Defender 的病毒扫描排除项不能代替它的白名单；先安装成功，也不会让程序或后续更新永久受信任。

近期 Windows 更新允许符合条件的设备在上述设置中重新开启，无需重装。请先安装系统更新，再查看“开启”是否可用；旧版本或不满足条件的设备可能仍受限制。重新开启后，未受信任的程序、组件或新安装包仍可能被拦截。

以设备上的实际设置和 [微软最新说明](https://support.microsoft.com/en-gb/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions)为准。

</details>

## 安卓版

YOUR MARKDOWN · ON ANDROID

### 灵感在手边，<br>Markdown 随身写。

用手机继续写你的笔记。直接编辑成稿，也能切回源码；本地文件和自己的云盘，都在同一个资源管理器里。

所见即所得 · 公式 / Mermaid · WebDAV / Nextcloud · SMB 局域网共享 · 冲突三方合并

Android 8.0 及以上 · 建议保持 Android System WebView 最新

<img src="assets/android-editor.webp" alt="安卓浅色主题实机界面：任务列表、提示块、公式和代码在正文中渲染" width="320">

实际应用界面 · 浅色主题

MADE FOR YOUR PHONE

## 阅读轻一些，<br>编辑顺一些。

01 / 原位编辑

### 把注意力留给内容

标题、强调、任务列表、引用、表格、图片、脚注和提示块直接渲染。公式与 Mermaid 在原位修改源码；紧凑工具栏在阅读滚动时收起，点击或上滑时再出现。

02 / 文件始终属于你

### 一份标准 Markdown，随处接着写

保存为 UTF-8 .md 文件，切换渲染与源码。近期、文件夹、云盘左右滑动切换，保留浏览位置；按资源能力提供新建、重命名、复制、移动、删除、分享与排序。

03 / 云盘与局域网共享

### WebDAV、Nextcloud，直接连电脑共享

除了 HTTPS WebDAV 与 Nextcloud 浏览器登录，还能直连电脑的 SMB 共享文件夹——手机和电脑同一局域网就能互相编辑。云盘文件按需缓存，离线也能打开；退出编辑时本地文件自动保存。

04 / 冲突不丢内容

### 两台设备改同一篇，也能合到一起

同步前先比对云端版本：只有一边改过就直接同步；两边都改过时会做三方合并，互不重叠的修改自动合好，同一段被两边改写则保留两版标记，让你挑一份。冲突时可选择「自动合并 / 保留本机 / 使用云端」。

## 安装前了解

安卓版专注手机阅读和编辑，当前未包含桌面端 AI、文档脑图及 PDF / Word 导出。复杂文档的排版可能与桌面端存在差异。

当前安装包面向 arm64 设备，32 位机型暂不支持；首版单篇文档上限 4 MiB。文件夹复制和移动取决于系统提供商或同一服务端的能力。首次安装与更新使用同一签名，更新前正在编辑的内容会先写回文件或缓存。

[阅读隐私说明 →](https://markdown.wenlj.cn/privacy.html)

## 下载

<!-- jote-download-table:zh -->

| 系统 | 下载 |
| :--- | :--- |
| **Windows**<br><sub>v0.65.0</sub> | [![安装版 · x64](assets/download-exe.svg)](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/Jote-Setup-windows-x64-native-v0.65.0.exe)<br>[![便携版 · x64](assets/download-zip.svg)](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/Jote-windows-x64-native-v0.65.0.zip) |
| **macOS**<br><sub>v0.65.0</sub> | [![DMG · Apple Silicon](assets/download-dmg.svg)](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/Jote-Setup-macos-arm64-native-v0.65.0.dmg) |
| **Linux**<br><sub>v0.65.0</sub> | [![DEB · Debian 13 x64](assets/download-deb.svg)](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/Jote-linux-debian-ubuntu-x64-v0.65.0.deb)<br>[![RPM · Fedora 45 x64](assets/download-rpm.svg)](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/Jote-linux-fedora45-x64-v0.65.0.rpm) |
| **Android**<br><sub>v0.34.1</sub> | [![APK · arm64-v8a (Android 8.0+)](assets/download-apk.svg)](https://github.com/starrynt/j-markdown-editor/releases/download/android-v0.34.1/Jote-android-arm64-v8a-v0.34.1.apk) |

<!-- /jote-download-table -->

[Windows SHA-256](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/SHA256SUMS.txt) · [Android SHA-256](https://github.com/starrynt/j-markdown-editor/releases/download/android-v0.34.1/SHA256SUMS.txt)

---

<a name="readme-en"></a>

[简体中文](#readme-zh) · [English](#readme-en)

<p align="center"><img src="assets/app-desktop.png" width="64" height="64" alt="Jote"></p>

<h1 align="center">Jote</h1>

<p align="center">**Your all-in-one Markdown workspace** Write, read, organize knowledge, manage tasks, collaborate with AI and share finished work.</p>

[**↓ Download**](#downloads) · [Feedback](https://github.com/starrynt/j-markdown-editor/issues)

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/jote-065-workspace-hero.webp">
  <img src="assets/jote-065-workspace-hero.webp" alt="Jote Markdown workspace" width="960">
</picture>

Windows · macOS · Linux · Android ／ Local files, standard Markdown ／ Start writing without an account

01 / NATIVE CORE · DESKTOP

## Native performance. Smooth with long documents.

Desktop and mobile capabilities differ. This is an overview of desktop 0.65.0; see the Android page for its features.

| **C++ / Qt** | **1 million+** | **≈ 43 MB** |
| :--- | :--- | :--- |
| Native desktop performance | Edit very large documents | Compact portable edition |
| Editing and rendering run on your device. | On-demand loading keeps typing, scrolling, and search responsive. | Formulas and diagrams work offline in a compact package. |

![Feature illustration](assets/en-long-document.png)

02 / EDIT WHAT YOU SEE

## Edit in place and see the result as you write.

![Feature illustration](assets/en-editing.png)

`### WYSIWYG`

### Switch between rendered text and source

Your cursor stays where you left it when switching modes.

![Feature illustration](assets/en-split-panes.png)

`### Split panes like a code editor`

### Open references, drafts, and results side by side

Compare documents in split panes with synchronized cursors and scrolling.

![Feature illustration](assets/en-table-editing.png)

`### Quick row and column editing`

### Edit tables in place

Click a cell to type, and use shortcuts to add, delete, or align rows and columns.

03 / DOCUMENT MIND MAP · DESKTOP

## Use mind maps to organize your writing.

Headings generate a mind map. Drag nodes to rearrange sections. Both views edit the same Markdown document.

![Feature illustration](assets/en-document-mindmap.png)

Card and minimal modes · Drag sections · Keyboard navigation · Outline sync

Document mind maps organize sections. Mermaid mind maps are diagrams embedded in the text.

04 / KNOWLEDGE & TASKS

## Organize ideas and move work forward.

<img src="assets/jote-065-workspace-board.webp" alt="Jote task board" width="100%">

Actual Windows 0.65.0 task cards with priority, labels, due dates and completion status.

### Task board

Turn Markdown sections and tasks into cards; sort, filter, archive and track progress.

- Use editor, mind map and board views of the same Markdown file.
- Sticky notes support colors, autosave, search, calendar and timeline views.
- Independent workspaces and flexible splits give each project its own environment.

05 / FORMULAS & DIAGRAMS

## Edit formulas and diagrams with a live preview.

Dedicated LaTeX Editor

<img src="assets/jote-065-workspace-formula.webp" alt="Jote 0.65 formula editor" width="100%">

Actual Windows 0.65.0 interface showing a sample formula and live preview.

### Edit formulas visually

Search symbols and formula templates, fill placeholders directly, and keep source and preview in sync.

Search and favorites · Recently used · Templates and placeholder entry

Dedicated Mermaid Editor

<img src="assets/jote-mermaid-illustration.webp" alt="A Mermaid flowchart in Jote" width="100%">

Earlier Jote interface · Feature illustration

### Create diagrams

Start with templates, rename nodes, connect them, and work with the keyboard.

Source highlighting and completion · Live preview · Scroll to zoom

Visual editing controls vary by diagram type; edit source for more complex content.

06 / WRITE WITH AI · DESKTOP

## Discuss drafts and preview changes at the cursor.

<img src="assets/jote-ai-revision-en.webp" alt="Jote's selection-revision preview with keep and revert controls" width="100%">

Earlier Jote interface demonstrating revision with a local sample response; no online model was called.

### Review the result before keeping it

Select text and press `Ctrl` + `J` to preview a revision. Keep it, revert it, or ask a follow-up.

- Conversations are saved with the document. Switch between the sidebar and a floating window.
- Configure your own model and send image messages.
- Reading documents and performing actions require approval.
- Connect a search service to retrieve references.
- Translate, polish, summarize and explain; dictionary and vocabulary notes are available.

### Local agent collaboration

Opt-in local CLI / MCP access with document-scoped authorization, task cards, status and conversation; sensitive operations require confirmation.

AI requires a model you configure. Pricing and capabilities depend on your provider.

YOUR FILES / YOUR CLOUD

## Manage local and cloud files in one place.

<img src="assets/jote-cloud-workspace-en.webp" alt="Jote's cloud workspace with the file tree, state icons, and open document" width="100%">

Earlier Jote interface demonstrating cloud files using a local test service; no real accounts or personal information.

### Connect your existing storage

Manage Nextcloud, WebDAV, SMB, and local files in one place.

- Transfer files between local and cloud storage with drag-and-drop and batch actions.
- Documents and relative images load on demand.
- Configure cached, offline, and cloud-only modes separately.
- Sync issues preserve local changes and display file status.

An account or share permission is required. Offline mode downloads selected content.

07 / READ & PUBLISH

## Focus on reading. Deliver in the format you need.

`Reading mode`

### A workspace for long reads

Automatic width, focused reading, continuous reading and independent panes.

`Print preview`

### Paged and continuous preview

Single or double pages, continuous scrolling, zoom and page overview.

`Layout and workspaces`

### Work your way

Flexible toolbar docking, sidebars and layout management; workspaces stay independent.

`Export and share`

### From Markdown to finished work

Export to PDF, Word or HTML while keeping standard Markdown files.

<img src="assets/jote-065-workspace-reading.webp" alt="Jote print preview" width="100%">

Actual Windows 0.65.0 two-page print preview and floating toolbar.

08 / YOUR WORKFLOW

## From collecting references to delivering finished work.

`PDF / DOCX / HTML`

### One document, multiple output formats

Export to PDF, Word, or a self-contained HTML file.

`Themes → Document Styles`

### Make documents comfortable to read

Set fonts, colors, and margins, and save your own styles.

`Ctrl / Shift to select multiple files`

### Organize files in batches

Manage several folders, apply batch actions, and filter files quickly.

`Source editing`

### Control the details

Find and replace, show line numbers, and fold sections.

<img src="assets/jote-theme-illustration.webp" alt="Jote document style editor" width="100%">

Earlier Jote interface · Feature illustration

08 / README

## Frequently Asked Questions

<details>
<summary>How do document mind maps differ from Mermaid mind maps?</summary>

Document mind maps follow the heading hierarchy. Editing nodes changes the associated Markdown sections. Mermaid mind maps are diagram blocks embedded in the document. You can use both in the desktop app.

</details>

<details>
<summary>Where are my documents saved?</summary>

Documents use standard UTF-8 Markdown and are saved in the local folder you choose. Pasted images go in an assets folder next to the document.

</details>

<details>
<summary>Do I need an internet connection?</summary>

Local editing, formulas, and diagrams work offline. Cloud sync, remote images, update checks, and remote AI services require a network connection. Connectivity for local models depends on their setup.

</details>

<details>
<summary>Is AI included for free? Does it upload documents automatically?</summary>

Configure a compatible model service to use AI. The provider sets the price. Messages are sent only when you actively use AI. Reading a document or sending selected text requires approval by default. Full access lets tools act on a linked document without prompting for each action. See the [Privacy notice](https://markdown.wenlj.cn/privacy.html?lang=en).

</details>

<details>
<summary>Can I edit every formula and diagram with a mouse?</summary>

Common formula structures, matrices, and some Mermaid diagram types support direct editing. Visual tools vary by diagram type. For complex syntax, edit the source on the left and see the live preview on the right.

</details>

<details>
<summary>Does export preserve the layout exactly?</summary>

PDF, Word, and HTML exports can include tables, images, and supported formulas and diagrams. Word rebuilds the layout from document styles. Appearance can vary across viewers.

</details>

<details>
<summary>Which platforms are supported?</summary>

See the downloads above for supported desktop systems. The Android edition requires Android 8.0 or later.[Explore and download the Android app](#android).

</details>

<details>
<summary>What if Edge says the download is uncommon?</summary>

Edge SmartScreen shows a download reputation warning. The current installer and portable package lack trusted code signing, and a new release may have limited download reputation.

1. Download from this repository’s GitHub Releases and check the [SHA-256 checksum list](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/SHA256SUMS.txt). A match confirms that the file matches the release artifact.
2. Once you have verified the source and chosen to proceed, open the download's menu in Edge and select Keep. If prompted again, select Show more, then Keep anyway. Labels may vary by version.
3. If the browser reports a malware detection, note the detection name and report it.

Keeping a download does not remove Windows installation restrictions. Learn about [Microsoft SmartScreen download checks](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-security-smartscreen).

</details>

<details>
<summary>What if Windows says part of the app was blocked during installation or update?</summary>

If Windows also says it could not verify the publisher, Windows 11 Smart App Control may have blocked an untrusted installer or component. An update installer failing to start can have the same cause, among others.

1. Check whether Smart App Control is on under Windows Security → App & browser control → Smart App Control settings.
2. To identify the blocked file, press Win+R and enter `eventvwr.msc`. In Applications and Services Logs → Microsoft → Windows → CodeIntegrity → Operational, check records around the time of failure and report the file path and cause. These records may be absent from Protection History.
3. If you confirm Smart App Control caused the block and trust the source, Windows lets you decide whether to turn it off before retrying. Turning it off reduces protection for all apps. Defender antivirus and real-time protection stay on.

Trusted code signing is a long-term release improvement. Changing mirrors or clearing your cache does not resolve signing-policy blocks. See the [Microsoft Smart App Control FAQ](https://support.microsoft.com/en-gb/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions).

</details>

<details>
<summary>Can I allow a single app or turn Smart App Control back on after installing?</summary>

Smart App Control currently has no per-app allowlist. Defender antivirus exclusions apply separately. A successful installation does not permanently trust the app or later updates.

Recent Windows updates let eligible devices turn Smart App Control back on without reinstalling. Update Windows and check whether On is available. Older or ineligible devices may still be restricted. Untrusted apps, components, and installers may be blocked again.

Check your device settings and [Microsoft's current guidance](https://support.microsoft.com/en-gb/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions)for details.

</details>

## Android

YOUR MARKDOWN · ON ANDROID

### Capture ideas on the go.<br>Take Markdown with you.

Keep working on your notes on your phone. Edit rendered text or switch to source. Browse local files and cloud storage in one explorer.

WYSIWYG · Formulas / Mermaid · WebDAV / Nextcloud · SMB network shares · Three-way conflict merge

Android 8.0 or later · Keep Android System WebView up to date

<img src="assets/en-android-editor.svg" alt="Android editor illustration showing tasks, callouts, formulas, and code in light mode" width="320">

Editor illustration · Light theme

MADE FOR YOUR PHONE

## Easy to read.<br>Easy to edit.

01 / IN-PLACE EDITING

### Focus on your writing

Render headings, emphasis, tasks, quotes, tables, images, footnotes, and callouts. Edit formula and Mermaid source in place. The compact toolbar hides while scrolling and returns when you tap or swipe up.

02 / YOUR FILES

### Work anywhere with standard Markdown

Save UTF-8 .md files and switch between rendered text and source. Swipe between recent files, folders, and cloud storage without losing your place. Create, rename, copy, move, delete, share, or sort where supported.

03 / CLOUD AND NETWORK SHARES

### Connect to WebDAV, Nextcloud, or a shared folder

Connect using HTTPS WebDAV, Nextcloud browser sign-in, or SMB on your local network. Cloud files are cached on demand for offline access. Local files save automatically when you leave the editor.

04 / CONFLICT HANDLING

### Merge edits from two devices

Before syncing, the app compares the remote version. If only one copy changed, it syncs directly. Three-way merge combines non-overlapping edits and marks both versions of conflicting passages. Choose Auto-merge, Keep local, or Use cloud.

## Before you install

The Android app focuses on mobile reading and editing. Desktop AI, document mind maps, and PDF or Word export are desktop features. Complex documents may render differently across platforms.

The APK requires an arm64 device. The app initially supports documents up to 4 MiB. Folder operations depend on system provider or server capabilities. Initial installs and updates use the same signature. Edits are written to the file or cache before an update.

[Read the privacy notice →](https://markdown.wenlj.cn/privacy.html?lang=en)

## Downloads

<!-- jote-download-table:en -->

| OS | Download |
| :--- | :--- |
| **Windows**<br><sub>v0.65.0</sub> | [![Installer · x64](assets/download-exe.svg)](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/Jote-Setup-windows-x64-native-v0.65.0.exe)<br>[![Portable · x64](assets/download-zip.svg)](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/Jote-windows-x64-native-v0.65.0.zip) |
| **macOS**<br><sub>v0.65.0</sub> | [![DMG · Apple Silicon](assets/download-dmg.svg)](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/Jote-Setup-macos-arm64-native-v0.65.0.dmg) |
| **Linux**<br><sub>v0.65.0</sub> | [![DEB · Debian 13 x64](assets/download-deb.svg)](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/Jote-linux-debian-ubuntu-x64-v0.65.0.deb)<br>[![RPM · Fedora 45 x64](assets/download-rpm.svg)](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/Jote-linux-fedora45-x64-v0.65.0.rpm) |
| **Android**<br><sub>v0.34.1</sub> | [![APK · arm64-v8a (Android 8.0+)](assets/download-apk.svg)](https://github.com/starrynt/j-markdown-editor/releases/download/android-v0.34.1/Jote-android-arm64-v8a-v0.34.1.apk) |

<!-- /jote-download-table -->

[Windows SHA-256](https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/SHA256SUMS.txt) · [Android SHA-256](https://github.com/starrynt/j-markdown-editor/releases/download/android-v0.34.1/SHA256SUMS.txt)

<!-- jmarkdown-readme:{"downloads":{"android":{"files":[{"name":"Jote-android-arm64-v8a-v0.34.1.apk","sha256":"fa38e355f852da80b587db05844665bb163080ceafb18a145960861343dabd24","url":"https://github.com/starrynt/j-markdown-editor/releases/download/android-v0.34.1/Jote-android-arm64-v8a-v0.34.1.apk"}],"version":"0.34.1"},"windows":{"files":[{"name":"Jote-Setup-windows-x64-native-v0.65.0.exe","sha256":"33afeb410dcdfab00ec144cf45d4d65a39811f7524df960b577a83ab3d694998","url":"https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/Jote-Setup-windows-x64-native-v0.65.0.exe"},{"name":"Jote-windows-x64-native-v0.65.0.zip","sha256":"3faafc5a2521ed318d6e5dbc7e8e5fc926069b6e7745ae433e43839cd262f2a8","url":"https://github.com/starrynt/j-markdown-editor/releases/download/v0.65.0/Jote-windows-x64-native-v0.65.0.zip"}],"version":"0.65.0"}},"schema":1} -->
