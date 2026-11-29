# 更新日志

## v0.69.0 — 2026-11-29（移除：移动端语音输入）

### 变更

- **彻底移除移动端语音输入**：删除系统 ASR 的前端入口、会话状态机、Tauri Channel API、Rust Command、`Transcriber` 平台接缝、Android JNI 与 iOS `SFSpeechRecognizer` 实现，以及对应测试。
- **清理平台声明与依赖**：移除 Android `RECORD_AUDIO` 权限和 `RecognitionService` 查询、iOS 麦克风与语音识别用途声明、Android R8 JNI keep 规则，以及 `objc2-speech` / `objc2-avf-audio` 依赖。
- **恢复移动编辑器工具栏**：移除语音按钮后恢复为单行标题与操作栏，撤销仅因语音入口加入而引入的两行布局。
- **同步移除功能文档**：PRD、Roadmap 与 Architecture 中不再保留语音输入需求、架构与里程碑说明；历史 `v0.68.x` 更新日志作为既有 Release 记录保留。

### 跨端影响

- **Desktop Impact**：无变化，桌面端原本没有语音入口。
- **Mobile Impact**：Android / iOS 编辑器不再请求麦克风或语音识别权限，不再创建语音 IPC 会话；其余移动编辑、同步与工具栏能力不变。

### 验证

- 全仓扫描确认运行时代码与当前功能文档不再引用语音输入；仅历史 Release 日志保留旧版本记录。
- `pnpm build && pnpm test && pnpm lint` 通过（262 个测试文件通过，1 skipped；1660 passed，1 skipped）。
- `cargo test --manifest-path src-tauri/Cargo.toml --locked` 通过（562 + 4 passed，7 ignored）。
- `pnpm exec playwright test e2e/mobile-shell.spec.ts` 通过（7 passed）。
- Android Release 构建确认 `versionName=0.69.0`、`versionCode=69000`，Manifest 不再含 `RECORD_AUDIO` 或 `RecognitionService` 查询。

## v0.68.3 — 2026-11-28（修复：移动语音入口布局与服务不可用反馈）

### 修复

- **语音按钮不再覆盖笔记标题**：移动编辑器工具栏固定为两行，首行完整显示可编辑标题，次行承载语音、导航、视图切换与更多菜单；标题输入框不再按内容撑出容器，长按提示也改为向下弹出。
- **联网识别不再假进入聆听状态**：Android 能力探测与启动现在校验系统实际选择的默认语音识别服务，仅发现第三方 `RecognitionService` 包不再视为可用。
- **无默认识别服务时给出明确提示**：当 `voice_recognition_service` 为空或指向不可用服务时，不再弹出联网确认后卡在“聆听中”，而是提示用户先在系统设置中选择语音识别服务并回到空闲态。

### 跨端影响

- **Desktop Impact**：无变化，桌面端仍不渲染语音入口。
- **Mobile Impact**：移动编辑器工具栏布局在 Android / iOS 共用修复；系统语音识别服务校验仅影响 Android，iOS 行为不变。

### 验证

- `pnpm build`、`pnpm test`、`pnpm lint` 通过（264 个测试文件通过，1 skipped；1674 passed，1 skipped）。
- `pnpm exec playwright test e2e/mobile-shell.spec.ts` 通过（7 passed）。
- `pnpm android:build --target aarch64 --apk` 通过，Android 产物版本为 `0.68.3`（versionCode `68003`）。
- 在 OPPO PGJM10 / Android 14 上确认原问题由 `voice_recognition_service` 为空触发，系统日志为 `no selected voice recognition service`。

## v0.68.2 — 2026-11-28（修复：Android 语音 JNI 桥接被 R8 移除）

### 修复

- **Android 语音入口恢复**：Release 混淆阶段显式保留 `dev.ainote.app.VoiceInput` 的 `probe` / `start` / `stop` / `poll` JNI 方法。v0.68.1 已补齐系统识别服务的包可见性，但 R8 仍会删除这些仅由 Rust 按名称调用的方法，导致能力探测失败并继续提示“当前设备或系统语音服务不可用”。修复后 Release 包会保留完整 JNI 契约。

### 跨端影响

- **Desktop Impact**：无变化。
- **Mobile Impact**：仅 Android Release 混淆规则变化；iOS 行为不变。

### 验证

- `pnpm build && pnpm test && pnpm lint` 通过（264 个测试文件通过，1 skipped；1673 passed，1 skipped）。
- `cargo test --manifest-path src-tauri/Cargo.toml --locked` 通过（572 + 4 passed，7 ignored）。
- `pnpm release:check v0.68.2` 与 Android arm64 Release APK/AAB 构建通过，产物版本为 `0.68.2`（versionCode `68002`）。
- Android Release DEX 反汇编确认 `VoiceInput.probe` / `start` / `stop` / `poll` 四个 JNI 方法均保留。

## v0.68.1 — 2026-11-28（修复：Android 语音服务误判不可用）

### 修复

- **Android 语音入口正确显示**：补齐 Android 11+ 包可见性所需的 `android.speech.RecognitionService` 查询声明。此前 `targetSdk=37` 的安装包可能看不到系统中已有的语音识别服务，`SpeechRecognizer.isRecognitionAvailable()` 返回 `false`，错误提示“当前设备或系统语音服务不可用”。修复后系统识别服务可被正常发现，麦克风入口会按能力探测结果出现。

### 跨端影响

- **Desktop Impact**：无变化。
- **Mobile Impact**：仅 Android Manifest 增加系统语音识别服务查询；iOS 行为不变。

### 验证

- 在 OPPO PGJM10 / Android 14 真机确认系统存在 `android.speech.RecognitionService` 提供方。
- `pnpm release:check v0.68.1`、前端构建与测试、Rust 测试、Android Release 构建通过。
- GitHub Actions 全平台 Release 矩阵重新构建并发布。

## v0.68.0 — 2026-11-28（新特性：移动端系统语音输入）

### 新特性

- **移动端语音输入**：Android / iOS 编辑器工具栏新增麦克风入口，支持在 Markdown 与富文本笔记的当前光标位置输入系统语音识别结果；识别中展示实时部分转写，结束后插入最终定稿并进入原有自动保存流程。
- **本机优先与显式联网授权**：优先使用系统 on-device ASR；当前语言无法完全本机识别时，必须由用户明确选择联网识别。请求本机识别失败不会静默降级为可能联网的识别器。
- **会话与笔记强隔离**：每次识别携带独立 `sessionId`。正常结束会等待最后一段定稿；切换笔记、页面隐藏或离开前台会立即取消并丢弃迟到 final，避免把旧笔记内容写进新笔记。
- **双端原生生命周期收口**：Android `SpeechRecognizer` 固定在主线程创建与调用，权限被拒、服务不可用、后台切换和系统中断都有明确处理；iOS 停止时等待 final/Stopped 后释放音频队列并停用 `AVAudioSession`。
- **富文本安全插入**：语音内容始终按纯文本与换行插入，不会被 TipTap 当作 HTML 标签解析。

### 跨端影响

- **Desktop Impact**：桌面端不显示语音入口、不探测能力、不发起语音 IPC；共享编辑器仅增加可选的移动工具栏插槽。
- **Mobile Impact**：Android / iOS 单栏编辑器新增 44px 麦克风入口、权限请求与联网识别同意框；隐私、会话取消、前后台生命周期按移动端系统能力处理。

### 验证

- `pnpm build && pnpm test && pnpm lint` 通过（264 个测试文件，1673 passed，1 skipped）。
- `pnpm test:e2e` 通过（桌面与移动视口，196 passed）。
- `cargo test` 通过（572 + 4 passed，7 ignored）。
- `pnpm test:drills` 通过（7 passed）。
- `cargo check --target aarch64-apple-ios` 通过。
- `pnpm android:build` 通过并生成 Release APK/AAB。
- `pnpm release:check v0.68.0` 通过。
- Android / iOS 真机权限、识别、切换笔记与前后台中断矩阵仍需在发布后补验。

## v0.67.1 — 2026-11-27（修复：浮层提示卡统一为实底样式）

### 修复

- **提示不再透出笔记文字**：底部操作反馈 Toast 原用 10% 透明度的整卡染色底（`bg-danger/10` 等），叠在笔记正文上时后面的文字直接透出来，提示内容难读。现在改为实底卡片（`bg-bg-primary` + 边框 + 阴影），任何阅读主题下都清晰可读。
- **提示 UI 全系统统一**：顶部待办提醒浮层（启动摘要卡 + 到点提醒卡）原是另一套样式（95% 底色 + `backdrop-blur`）。新建共享 `AlertCard` 提示卡壳，Toast 与待办提醒两处浮层复用同一张卡；语义色（错误 / 成功 / 信息）只落在图标章上，不再整卡染色。
- **移动端 Toast 不压手势区**：Toast 底部定位补 `safe-area-inset-bottom`，底部系统手势区 / 小屏视口内不再重叠。

### 跨端影响

- **Desktop Impact**：Toast 与待办提醒卡改为统一的实底卡片样式，位置与交互不变。
- **Mobile Impact**：同一共享组件，移动壳同样生效；Toast 新增 safe-area 底距。纯前端展示层改动，无 Rust / 原生代码。

### 验证

- `pnpm build && pnpm test && pnpm lint` 通过（262 个测试文件，1660 passed，1 skipped）。
- `pnpm test:e2e` 全量通过（桌面与移动视口）。
- `pnpm release:check v0.67.1` 通过。

## v0.67.0 — 2026-11-25（新特性：提交面板预览本地改动）

### 新特性

- **提交面板改动预览**：「提交版本」面板在文件列表旁展示选中文件相对上次提交（`HEAD`）的逐行 diff，新增 / 删除行分色显示，并给出 `+N −N` 统计；打开面板即可看到改动，不再只有文件名列表。
- **默认预览当前笔记**：若正在编辑的笔记出现在变更列表里，打开面板时自动选中它；否则自动预览第一个文件。点击其他文件即时切换，右上角可手动刷新（编辑器刚刚保存时用）。
- **覆盖完整变更集**：diff 口径为 `HEAD` 树 → 工作区，包含已暂存、未暂存与未跟踪的新增文件；`.ainote/todos.json`、`.trash/` 等隐藏路径同样可查看。
- **不可预览状态明确**：二进制文件（图片 / 附件）、加密笔记与超大改动分别给出说明；超大改动最多展示前 4000 行并标记截断。符号链接只显示链接目标，不跟随到仓库外读取。
- **只读**：预览不写工作区、不产生草稿或提交，关闭面板即可继续编辑。

### 跨端影响

- **Desktop Impact**：提交面板加宽为「文件列表 + 改动预览」双栏，保留原有自动生成可编辑提交说明的流程。
- **Mobile Impact**：同一面板在 Bottom Sheet 内改为上下排列，文件列表与 diff 各自滚动，提交按钮与安全区行为不变。

### 验证

- `pnpm build && pnpm test && pnpm lint` 通过（262 个测试文件，1660 passed，1 skipped）。
- `pnpm test:e2e` 全量通过（桌面与移动视口，含提交面板改动预览用例）。
- `cargo test` 通过（562 + 4 passed）。
- `pnpm release:check v0.67.0` 通过。

## v0.66.2 — 2026-11-22（修复：窗口边界守卫、脚注上下文与软渲染版式边角）

### 修复

- **多屏死角不再搁浅窗口**（Windows / macOS / Linux 桌面）：异尺寸或错位排列的显示器会在「所有工作区包围盒」内留下不属于任何屏幕的死角，窗口落在死角时此前的找回逻辑永远空转、窗口找不回来。现在找回时直接把窗口夹进「与它重叠面积最大（无重叠则距离最近）」的真实显示器工作区。
- **窗口校正不再与拖拽互搏**：拖动窗口边缘越界时不再每个事件都被程序拉回；尺寸校正只发生在启动、托盘唤回与 DPI 变化三个程序化时机，平时仅在窗口几乎不可见时兜底找回。
- **小屏高 DPI 不再空转**：工作区装不下 `minWidth × 缩放` 时目标尺寸抬到最小约束（宁可略微超出屏幕），不再反复请求一个会被系统钳回、永不收敛的值；尺寸校正未生效时如实记录告警。
- **脚注引用的上下文语义对齐 GitHub**：图片 alt、链接 URL 里的 `[^x]` 不再误计为幽灵引用污染全文档编号；`\[^1]` 保持字面文本、`\\[^1]` 里的引用仍生效；引用块 / 列表项首行内的脚注定义同样识别；链接文本内的引用保持源码但仍计入编号，不再出现半渲染混合态。
- **表格里的脚注**：单元格内 `[^label]` 渲染为编号；光标所在表格保持源码所见即所得，编号不随光标移动漂移。
- **软渲染有序列表宽序号**：二级罗马数字 `viii.`、第 100 项 `100.` 等宽序号不再把首行文字推出内容列，序号定宽右对齐、超宽向左溢出，与 GitHub 一致。
- **列表项跨行续行对齐**：`- a` 后接缩进或懒续行时，续行文字落在内容列而不是退回最左列。
- **Callout 两态统一**：预览与软渲染的垂直内边距、标题字号一致；修复多行 Callout 的标题图标逐行重复渲染。
- **短代码块聚焦高度跳动**：编辑态代码行的行盒字体与内容字体不一致导致行高虚高 ~1px，聚焦短代码块时编辑态比渲染态卡片高 3px；修复后两态高度差 0px。
- **Mermaid 主题判定健壮化**：主题色值不可解析时回退默认页色，不再把非法字符串注入图内标签底色。

### 跨端影响

- **Desktop Impact**：多屏 / 小屏 / 高 DPI 下窗口找回与校正真正生效；写作软渲染的脚注、列表、Callout、代码块版式边角修复；打包壳 Mermaid 样式与 CSP 配置动机已记录进文档。
- **Mobile Impact**：窗口改动全部在 `#[cfg(desktop)]` 守卫内不影响移动端；软渲染与样式为共享层，移动端同步获得脚注与版式修复。

### 验证

- `pnpm build && pnpm test && pnpm lint` 通过（261 个测试文件，1656 passed，1 skipped）。
- `cargo test --locked` 通过（536 + 4 passed，6 ignored；含窗口几何 18 例）。
- `pnpm test:e2e` 全量 196 项通过（桌面与移动视口）；v0.64.2 起长期失败的「短代码块编辑态高度」断言本版转绿。
- 全量改动经三路独立对抗性审计（Rust / 软渲染 / CSS 与发版就绪），无阻塞发现。
- `pnpm release:check v0.66.2` 通过。

## v0.66.1 — 2026-11-19（修复：列表版式与分隔线对齐 GitHub）

### 修复

- **分隔线**：`---` / `***` 渲染的 hr 由 0.25em 实心灰条改为 1px 边框色细线，预览、软渲染、富文本与 PDF 导出一致。
- **软渲染列表缩进**：嵌套层级统一按每级 2em 缩进（不再依赖源码空格），源码缩进空格隐藏；长列表项的换行续行对齐内容列，不再退回最左侧。
- **软渲染标记与间距**：列表标记改为 CSS 绘制的 disc / circle / square，尺寸与位置对齐浏览器 `list-style`；相邻列表项补 0.25em 间距（`li + li`），首个嵌套项不加。
- **预览与富文本嵌套标记**：二级空心圈、三级方块同样改为 CSS 绘制，修复 macOS WebKit 原生 `circle` 比 Chrome（GitHub）更大更粗的问题；任务列表不受影响。

### 跨端影响

- **Desktop Impact**：桌面端预览、写作软渲染、富文本与 PDF 导出的列表与分隔线统一为 GitHub 观感。
- **Mobile Impact**：移动端共用同一套渲染组件与主题 token，同步获得上述修正。

### 验证

- `pnpm build && pnpm test && pnpm lint` 通过（261 个测试文件，1624 passed，1 skipped）。
- `soft-render-caret`、`task-checkbox` e2e 通过（含移动视口用例）。
- `pnpm release:check v0.66.1` 通过。

## v0.66.0 — 2026-11-19（新特性：Markdown 渲染全面对齐 GitHub）

### 新特性

- **默认 classic 主题对齐 GitHub**：亮色取 Primer Light、暗色取 Primer Dark；正文 16px / 行高 1.5，标题 2 / 1.5 / 1.25 / 1 / .875 / .85em、600 字重、24px / 16px 间距，H1/H2 带底部 hairline。原有 7 套阅读主题保留各自的配色。
- **字体与代码**：加粗统一 600；代码字体栈改为 GitHub 的 `ui-monospace → SFMono-Regular → SF Mono → Menlo`；行内代码 85% 字号、6px 圆角、neutral-muted 底色；代码块 85% / 1.45 行高、GitHub 语法色、去掉外框、操作按钮悬停显现；笔记正文恢复系统默认字体平滑。
- **表格与链接**：表格按内容宽度、`6px 13px` 单元格内边距、1px 边框、斑马纹、表头 600 无底色；链接使用 GitHub 蓝色并带下划线。
- **列表与引用**：列表缩进 2em，嵌套有序列表 `i.` / `a.`，嵌套无序列表 `◦` / `▪`；引用块 0.25em 灰边；任务勾选框外移到列表符号位。
- **Alerts / Callout**：改为 GitHub Alerts 结构（左侧色条、无底色圆角、彩色标题），标题跟随中英文界面。
- **脚注**：写作软渲染新增脚注支持。引用按首次引用顺序编号为 `[n]`，定义显示 `n.` 小字，4 空格缩进的多行续行归入同一条定义；大小写不敏感；未定义引用与未引用定义保持源码。
- **公式**：软渲染继续使用 KaTeX 渲染行内 `$...$` 与块级 `$$...$$`，超宽公式横向滚动。
- **其他一致性修复**：多行引用续行的 `>` 前缀正确隐藏；嵌套引用块不再重复生成装饰；Callout 标题与正文之间的多余空行已移除；标题前的空行保持可点击高度。

### 修复

- **PDF 暗色导出**：应用暗色主题时，PDF 纸面固定使用浅色代码 token，避免深色代码块和斑马纹出现在白色页面上。
- **脚注边界**：2 空格缩进的新定义不会被上一条定义吞掉；缩进代码块中的 `[^]` 不再误判；`[^1](url)` 与 remark-gfm 一致按脚注处理。
- **链接样式**：预览、软渲染与富文本统一恢复 GitHub 的下划线样式。

### 跨端影响

- **Desktop Impact**：桌面端预览、写作软渲染、富文本与 PDF 导出的 Markdown 排版统一为 GitHub 风格；脚注在写作模式可用。
- **Mobile Impact**：移动端共用同一套渲染组件与 token，同步获得新排版；移动端可编辑控件 16px 下限保持不变。

### 验证

- `pnpm build && pnpm test && pnpm lint` 通过（261 个测试文件，1622 passed，1 skipped）。
- `pnpm test:e2e` 全量 196 项通过（桌面与移动视口）。
- `cargo test --locked` 通过（540 + 4 passed）。
- `pnpm release:check v0.66.0` 通过。

## v0.65.5 — 2026-11-19（改进：Mermaid 流程图改用 GitHub 风格）

### 改进

- **去掉容器背景**：预览模式与软渲染写作模式中的 Mermaid 流程图不再套一层浅灰底、边框和圆角，直接贴在正文纸张上，画布保持透明。
- **对齐 GitHub 配色**：改用 Mermaid 官方 `default` / `dark` 主题，节点为淡紫填充 `#ECECFF`、紫色边框 `#9370DB`、深灰文字 `#333`，方角并带轻微投影，观感与 GitHub Markdown 中的流程图一致。
- **亮暗主题自适应**：根据笔记阅读主题的 `--note-bg` 自动切换官方亮色/暗色主题；连线标签底色跟随纸张底色，避免透明画布下连线穿过文字。
- **错误态保留提示框**：解析失败时仍显示带边框的淡红错误块，不影响正常图表的透明外观。

### 跨端影响

- **Desktop Impact**：桌面端预览与写作模式的 Mermaid 外观改为 GitHub 风格，图表宽度与滚动行为不变。
- **Mobile Impact**：移动端共用同一份主题工具与容器样式，同步获得透明画布与官方配色。

### 验证

- `pnpm build && pnpm test` 通过（260 个测试文件，1605 passed，1 skipped）。
- `pnpm lint` 通过。
- `pnpm release:check v0.65.5` 通过。

## v0.65.4 — 2026-11-18（修复：行内代码底色过淡）

### 修复

- **行内代码底色加深一档**：预览、软渲染写作模式与富文本编辑器此前共用代码块的浅灰底 `#f6f8fa`，行内片段与正文的区分度偏低。现新增 `--note-inline-code-bg`，由阅读主题的墨色混入代码底色生成（classic 下约为 `#e9ecee`），观感更接近 Codex 的行内高亮；代码块底色保持不变。
- **随阅读主题自适应**：token 基于 `--note-ink` 与 `--note-code-bg` 计算，暗色主题下自动变为比代码块更亮一档，无需为八个阅读主题分别维护颜色。

### 跨端影响

- **Desktop Impact**：桌面端预览、写作模式与富文本编辑器的行内代码底色统一加深，字体、内边距与圆角不变。
- **Mobile Impact**：移动端共用同一份样式 token 与渲染组件，行内代码同步获得新的底色。

### 验证

- `pnpm build && pnpm test` 通过（259 个测试文件，1601 passed，1 skipped）。
- `pnpm lint` 通过。
- `pnpm release:check v0.65.4` 通过。

## v0.65.3 — 2026-11-18（修复：写作模式表格单元格暴露 Markdown 标记）

### 修复

- **表格单元格按行内 Markdown 渲染**：软渲染写作模式此前直接把单元格源码作为纯文本显示，导致 `**粗体**`、行内代码的反引号、删除线和链接标记在静态阅读时也暴露。现在复用 `@lezer/markdown` 与 `GFM` 解析行内语法，并用 DOM API 生成加粗、斜体、删除线、行内代码、链接与 Autolink 节点，不拼接 HTML；转义字符按渲染后的文本显示。
- **编辑时切回源码，失焦恢复渲染**：单元格获焦或开始编辑时显示原始 Markdown，便于直接修改；提交或失焦后重新渲染。
- **点击位置映射回源码光标**：为渲染文本与源码偏移建立索引，点击单元格进入编辑态时保持落点，不再跳到单元格开头。
- **源码与 Git 保真不变**：改动只作用于软渲染显示层，模型、序列化和落盘仍保留原始 Markdown；表格对齐、单元格转义与原有编辑操作不受影响。

### 跨端影响

- **Desktop Impact**：写作模式中的表格不再显示加粗、代码、删除线与链接的 Markdown 标记；点击编辑时仍可看到并修改源码。
- **Mobile Impact**：移动端共用同一份软渲染表格 widget，表格单元格同步获得行内 Markdown 渲染与光标映射行为。

### 验证

- `pnpm build && pnpm test` 通过（259 个测试文件，1601 passed，1 skipped）。
- `pnpm lint` 通过。
- `cargo test --locked` 通过（540 passed、7 ignored；4 项认证集成测试通过）。
- `pnpm test:e2e e2e/table-inline.spec.ts` 通过（桌面 `1280x900` 与移动 `390x844` 视口共 2 项）。
- `pnpm release:check v0.65.3` 通过。

## v0.65.2 — 2026-11-18（修复：安装包内 Mermaid 流程图渲染成黑块）

### 修复

- **Mermaid 流程图恢复主题配色与排版**：Tauri 构建期会给 `index.html` 的内联 `<style>` 打上随机 nonce，并把 `'nonce-…'` 追加进 `style-src`；按 CSP 规则，指令里一旦出现 nonce，`'unsafe-inline'` 即被忽略，于是 Mermaid 渲染时插入的图表主题样式（节点底色、连线、字体、标签字宽）被整片拒绝，节点与连线回落到 SVG 默认的纯黑填充，标签只剩继承自正文的暗色文字。现关闭 Tauri 对 `style-src` 的资源 CSP 改写（`dangerousDisableAssetCspModification: ["style-src"]`），让配置里既有的 `'unsafe-inline'` 重新生效；`script-src` 仍保留构建期 hash/nonce 保护。
- 该问题只出现在安装包：`pnpm desktop:run` 直连 Vite dev server，不经过 Tauri 的资源 CSP 改写，开发环境无法复现。

### 跨端影响

- **Desktop Impact**：预览与软渲染中的 Mermaid 图表恢复主题色与正确布局；CodeMirror 等运行时注入样式的库同样回到预期行为。
- **Mobile Impact**：移动端共用同一份 `tauri.conf.json`，Android / iOS 安装包一并修复；开发流程与界面无变化。

### 验证

- 用带 nonce 的 CSP 复现：节点填充 `rgb(0, 0, 0)`、连线同为黑色填充、标签继承 `#1f2937`，与问题截图一致；去掉 nonce 后恢复 `rgb(255, 244, 221)` 填充与 `#333` 文字。
- `pnpm desktop:build` 通过；`pnpm build && pnpm test && pnpm lint` 通过（1592 passed，1 skipped）；`cargo test --locked`：544 passed、7 ignored。

## v0.65.1 — 2026-11-13（修复：跨屏与 DPI 变化后窗口尺寸越界）

### 修复

- **窗口不再因旧的物理像素尺寸而超出当前屏幕**：启动恢复、系统缩放、跨显示器移动与从托盘唤回时，都会以当前显示器工作区重新校正窗口外框；旧设备或旧缩放比例留下的超大宽度、越界位置会被收回可见区域。
- **保留正常窗口行为**：已适配当前屏幕的尺寸和位置不会被反复改写；窗口跨屏、用户主动部分移出屏幕、最大化与全屏状态均保持原行为。

### 跨端影响

- **Desktop Impact**：修复多显示器、DPI/缩放变化和外接屏移除后主窗口过宽或跑出屏幕的问题；启动、缩放、移动、聚焦和托盘恢复路径均覆盖。
- **Mobile Impact**：无变化，移动端不加载桌面窗口状态与边界校正逻辑。

### 验证

- `pnpm build && pnpm test && pnpm lint` 通过（258 passed，1 skipped；1592 tests passed，1 skipped）。
- `cargo test --manifest-path src-tauri/Cargo.toml --locked`：540 passed、7 ignored；4 项认证集成测试通过。
- 新增窗口几何纯函数回归测试，覆盖超宽窗口收缩、外框与内容区差异、负坐标多屏、越界回移和显示器移除后的最低可见区域。
- `pnpm release:check v0.65.1` 通过。

## v0.65.0 — 2026-11-10（新增：更宽的阅读区域档位）

### 新增

- **阅读宽度增加两档**：设置 → 外观 → 排版 → 阅读宽度新增 `96ch` 与 `112ch`，在原有 `60/68/72/80ch` 基础上为宽屏用户提供更开阔的正文阅读区域；Markdown 编辑器、软渲染正文与富文本预览同步生效。

### 跨端影响

- **Desktop Impact**：桌面端宽屏或分屏场景可选择更宽的阅读列，设置即时生效并持久化。
- **Mobile Impact**：移动端共用同一排版偏好与设置组件；窄屏下仍可选择新档位，正文超出屏幕时保持现有横向布局约束。

### 验证

- `pnpm build && pnpm test && pnpm lint` 通过（1592 passed，1 skipped）。
- `cargo test --manifest-path src-tauri/Cargo.toml`：532 passed、7 ignored；4 项认证集成测试通过。
- `pnpm release:check v0.65.0` 通过。

## v0.64.2 — 2026-11-09（修复：文档导入内容保真与仓库路径一致性）

### 修复

- **Word 导入不再破坏代码块**：此前会把整篇 Markdown 送去安全清洗，围栏代码块里的 `<script>` 会被整段抹掉、连续空行被压平、行尾空格被删除。现在按围栏切分，只清洗代码块之外的片段；源码中出现三反引号时自动加长围栏，避免代码块在自己的内容处提前闭合。
- **PDF 导入保留段落结构**：清理跨页重复页眉页脚时不再按行重组页面，页内 `\n\n` 段落分隔会保留，带页眉页脚的多页文档不会再塌成「每页一个大段落」；去重仍只作用于首尾行，候选行全部命中时回退原文。
- **仓库相对路径统一用 `/`**：Windows 上从文件树打开的笔记路径是 `docs\a.md`，导致标题输入框显示完整路径、移动 / 重命名默认目录退回仓库根。现在 Rust 侧所有对外路径（笔记、文件树、搜索、双链、附件、回收站、收藏）统一归一，前端路径工具同样兜底反斜杠；`.ainote/favorites.json` 里的历史 `\` 路径在读取时迁移。
- **一次性文档导入的错误码与文案对齐**：错误码统一为 `oneAtATime`，不再报「格式不支持」。
- **编辑态代码块高度变化会重新测量**：底部横向滚动条在「无溢出 / 有溢出」之间切换会改变卡片高度，现在会通知 CodeMirror 重新测量，避免高度表失真造成的落点偏移。

### 测试

- 冲突解决测试不再依赖开发者全局 `core.autocrlf`，不同机器结果一致（14 项既有 Windows 失败用例转为通过）。
- 新增 12 条回归用例：Word 代码块内容保护（脚本、空行、行尾空格、加长围栏）、PDF 段落保留、路径分隔符归一。

### 跨端影响

- **Desktop Impact**：桌面对 PDF / Word 导入的保真度提升；Windows 上笔记路径、移动 / 重命名默认目录与收藏索引恢复正常；软渲染代码块编辑态滚动不再造成落点偏移。
- **Mobile Impact**：文档导入仍只支持 Markdown（移动端入口与 Hook 二次拒绝不变）；路径归一与代码块改动在共享层，Unix 下分隔符无差异，移动端行为不变。

### 验证

- `pnpm build && pnpm test && pnpm lint` 通过（259 文件，1591 passed，1 skipped）。
- `cargo test --manifest-path src-tauri/Cargo.toml --locked`：522 passed、6 ignored；4 项认证集成测试通过。
- `pnpm test:e2e code-block-*`：13/14 通过；余下 1 项 3px 高度断言在修复前基线同样失败（Windows 字体度量敏感），非本版回归。
- `pnpm release:check v0.64.2` 通过。

## v0.64.1 — 2026-11-09（修复：软渲染长笔记与转义文本选区）

### 修复

- **长笔记滚动后选区保持可见**：选区层此前按正文内容盒上下裁切，而选区坐标覆盖整篇文档，滚动超过首屏后正文的选中背景会被截断。现在只裁左右，保留阅读列的横向收束，同时让纵向选区完整显示。
- **范围选择不再暴露转义反斜杠**：选中包含 `\_`、`\*`、`\[` 等转义字符的正文时，反斜杠继续隐藏，复制与显示的文本保持整洁；只有折叠光标进入转义节点内部时才淡显源码，便于直接编辑。

### 跨端影响

- **Desktop Impact**：桌面端长笔记滚动后选区高亮完整可见；文本范围选择不会临时显示转义反斜杠，源码保持不变。
- **Mobile Impact**：移动端沿用同一软渲染选区规则，窄屏长笔记滚动选区与转义文本选择行为一致。

### 验证

- `pnpm build && pnpm test && pnpm lint` 通过（1579 passed，1 skipped）。
- `cargo test --manifest-path src-tauri/Cargo.toml --locked`：529 passed、7 ignored；4 项认证集成测试通过。
- `pnpm test:drills`：7 passed。
- `pnpm test:e2e`：194 passed，含桌面端与移动端的长笔记滚动选区、转义文本选区回归。
- `pnpm release:check v0.64.1` 通过。

## v0.64.0 — 2026-11-09（桌面端 PDF / Word 导入）

### 新增

- **把 PDF / Word 转成可编辑 Markdown 笔记**：桌面端创建菜单的「导入笔记」现在支持 `.md`、`.markdown`、`.docx` 和文本型 `.pdf`。选择文件后先在本机解析并预览，确认后再原子写入工作区并打开笔记；移动端仍只支持 Markdown。
- **Word 保留常用结构**：通过 Mammoth + Turndown 保留标题、段落、列表、表格、链接、强调、删除线与内嵌图片；含列表或代码单元格的表格也会输出标准 Markdown 表格。
- **PDF 文本重建**：按文本坐标重建行与段落，中文相邻字符不强行加空格，自动清理跨页重复页眉页码并在页间插入分隔线；扫描件只提示未识别到可编辑文字，不做 OCR。
- **图片与安全检查**：内嵌图片写入仓库 `assets/`，单图上限 20 MB、最多 100 张、总量上限 80 MB；源文档上限 30 MB，拒绝 `.doc` / `.docm`、加密文档和危险链接。导入不自动提交 Git，版本化仍由用户手动提交或同步前兜底。

### 修复

- **避免 PDF 正文被误删**：页眉页脚清理只识别明确页码格式，短页面不清理，且任何页面过滤后为空都会回退原文。
- **避免并发导入误删笔记**：失败回滚只删除本次成功创建的笔记，并清理写入失败留下的半成品文件。
- **修正 Word 表格与链接**：复杂单元格不再退化为 HTML；含空格或括号的网址会生成可正确解析的 Markdown 链接。

### 跨端影响

- **Desktop Impact**：新增 PDF / Word 导入、解析预览、进度与取消、失败重试和图片落盘；导入完成后直接打开笔记，不自动提交。
- **Mobile Impact**：无功能变化，移动端仍只接受 Markdown 导入，不显示文档格式入口，也不加载转换 Worker。

### 验证

- `pnpm build && pnpm test && pnpm lint` 通过（257 个测试文件、1560 passed、1 skipped）。
- `cargo test`：529 passed、7 ignored；4 项认证集成测试通过。
- 新增 PDF 正文保留、短页保护、Word 表格、特殊 URL、并发回滚隔离与图片原子写入回归测试。
- `pnpm release:check v0.64.0` 通过。

## v0.63.2 — 2026-11-08（修复：启动同步与标题间距）

### 修复

- **启动时不再自动提交本地改动**：打开应用或联网恢复时只拉取远端最新内容，不再执行「提交 → 拉取 → 推送」。本地有未提交修改时会优先安全快进并保留这些修改；若远端已分叉、必须合并，则提示先保存版本或撤销。手动「一键同步」仍保留同步前兜底提交与推送。
- **软渲染相邻标题间距对齐预览**：修复相邻标题规则中的无效嵌套 `:has()`，前一标题不再保留多余的 `padding-bottom`；紧接的 H1/H2 或中间隔一个空行时，由后一标题按自身字号承担折叠后的上间距，写作态不再明显大于预览。

### 跨端影响

- **Desktop Impact**：启动与联网恢复只执行拉取；本地有未提交改动时不再触发自动提交，退出确认文案同步改为「下次一键同步时提交」；写作态相邻标题间距与预览一致。
- **Mobile Impact**：桌面与移动端共用 `useStartupSync`，启动行为一致；手动同步流程不变；标题间距沿用同一软渲染规则，窄屏字号放大后仍通过预览差值断言。

### 验证

- `pnpm build && pnpm test && pnpm lint` 通过（1519 passed，1 skipped）。
- `cargo test --manifest-path src-tauri/Cargo.toml --locked`：522 passed、7 ignored。
- `pnpm exec playwright test`：188 passed（新增「H1 紧接 / 隔空行 H2」与预览间距一致断言）。
- 新增启动只拉取测试、本地脏工作区安全快进 / 分叉拒绝测试与软渲染标题间距回归。
- `pnpm release:check v0.63.2` 通过。

## v0.63.1 — 2026-11-08（修复：点击代码块留白误显围栏）

### 修复

- **点击代码块上方留白不再露出围栏**：软渲染编辑态的围栏行没有可见字符，点击顶部留白时 CodeMirror 会把光标映射到开围栏行的结束边界，旧逻辑因此在卡片顶部淡显出 ` ``` `。现在折叠光标只有真正进入围栏行内部才显示源码；点击隐藏围栏行会把光标放到相邻代码正文，并阻止随后的点击校正再次写回围栏边界。编辑代码正文时围栏继续保持隐藏，键盘把光标移入围栏内部时仍可正常编辑。

### 跨端影响

- **Desktop Impact**：写作模式代码块卡片内点击顶部 / 底部留白不再出现反引号或整块替换 widget 的光标。
- **Mobile Impact**：沿用同一软渲染点击与围栏显隐逻辑；移动窄屏代码块回归通过。

### 验证

- `pnpm build`、`pnpm lint` 通过；`pnpm test` 249 个文件通过（1517 passed，1 skipped）。
- `cargo test --manifest-path src-tauri/Cargo.toml --locked`：524 passed、7 ignored。
- `pnpm exec playwright test`：186 passed（新增「隐藏围栏行点击后仍保持隐藏」回归）。
- `pnpm test:drills`：7 passed。
- `pnpm release:check v0.63.1` 通过。

## v0.63.0 — 2026-11-08（软渲染代码块编辑卡片 · 标题与代码间距对齐）

### 新增

- **写作模式代码块统一为编辑卡片**：软渲染代码块在渲染态与编辑态共用浅灰圆角卡片——顶部折叠 / 语言 / 复制工具条、正文左侧行号、按需显示的横向滚动条；两态高度 token 一致，聚焦不再改变卡片外高。只有横向溢出的代码块才渲染滚动条：渲染态默认隐藏，鼠标悬停、键盘聚焦或拖动时显示，进入编辑态后常显，滑块改为低对比混色，不再用深色条抢镜。语言下拉在悬停/聚焦时只变色，不出现蓝色边框或灰色药丸；只改围栏语言，不引入「默认主题」选项。
- **编辑态代码块卡内横向滚动**：长代码保持单行，在代码块内部横向滚动而不是自动换行；覆盖 CodeMirror 按最长行写入的 `flex-basis`，避免 390px 移动端长代码撑宽编辑器、把顶栏复制按钮裁到屏外。编辑态提供底部横向滚动条，支持拖动、点击轨道与键盘方向键 / Home / End。

### 修复

- **代码块双击选区溢出**：编辑代码块时双击不再选中整条超宽源码行，而是按 CodeMirror 原生单词选择；选区层裁到阅读列内，并在代码文本上补同色高亮。长代码或超长单词被选中时，不再从卡片右侧画出一块蓝色选区；整行选择带上的行尾换行也不会再误淡显底部闭合围栏。
- **代码块边缘的长光标**：在 CodeMirror 处理鼠标按下前接管代码块空白区域。渲染态点击顶栏 / 底栏 / 卡片两侧会直接进入正文，编辑态点击顶栏外侧或阅读列右侧 gutter 会钳制到最近的代码行；不再把光标落在替换 widget 或块边界上，并对异常块光标做高度兜底，避免出现一条与整张卡片等高的光标。
- **代码块上下间距对齐预览**：12px 间距放到代码块相邻源码行的 padding 上，不再依赖源码空行；标题/正文紧贴围栏（没有空行）时同样生效，有源码空行时只占位、不重复叠加。间距仍参与 CodeMirror 的行高测量，双击/点击不会因为卡片 margin 而错行；渲染态与编辑态使用同一节奏。
- **标题与正文间距对齐预览**：软渲染标题补上按 H1–H6 字号换算的下边距（预览的 `0.6em` 按标题自身字号计算），H1 紧贴正文时不再只剩行高；相邻标题仍保留预览式的间距。标题后有空行时由标题间距统一承担、不重复叠加；代码块前已有自己的 12px 间距，不与标题下间距叠加。桌面端实测 H1 到正文 `19.89px`，预览 `19.58px`。
- **聚焦代码块不再变大或自动换行**：软渲染编辑态不再继承编辑器的全局软换行，长代码保持单行并在代码块内横向滚动，避免光标进入代码块后单行被拆成多行、把块高从渲染态的约 144px 撑到约 206px；编辑态字号、行高与上下隐藏围栏占位同步对齐渲染态，短代码块聚焦后高度不再从 62px 增至 78px。
- **选区同名匹配降噪**：只在选区长度不少于 4 个字符且命中完整词时高亮同名内容，最多提示 12 处；短选与零散子串不再铺满蓝色高亮，批量选择仍通过查找面板 / `Mod-Shift-L` 完成。

### 跨端影响

- **Desktop Impact**：写作模式代码块统一为顶栏 / 行号 / 底部滚动条卡片，渲染态与编辑态高度一致；编辑态隐藏围栏、长行卡内横滚，代码块与标题间距对齐预览。Markdown 预览与富文本共用同一容器 CSS。
- **Mobile Impact**：触屏代码块沿用同一卡片（更高的顶栏 / 底栏与 36px 操作按钮），长代码只撑开卡片内滚动区、不撑宽编辑器，390px 下顶栏语言与复制操作保持可见；标题间距沿用同一规则，移动编辑区 16px 字号下限带来约 3px 的同比放大。

### 验证

- `pnpm build` 通过；`pnpm test` 249 个文件通过（1516 passed，1 skipped）；`pnpm lint` 通过。
- `cargo test --manifest-path src-tauri/Cargo.toml --locked`：524 passed、7 ignored。
- `pnpm test:drills`：7 passed（保存失败保留原内容、回收站恢复、仓库备份恢复、加密笔记）。
- `pnpm exec playwright test`：185 passed（含「按钮横排 + 编辑态围栏隐藏」「滚动条未聚焦隐藏 / 聚焦显示」「聚焦代码块不自动换行」「短代码块聚焦前后高度一致」「阅读列 gutter 点击不产生块高光标」「代码块上下间距 12px」「标题紧贴 / 隔空行正文的间距与预览一致」「移动端长代码不撑宽编辑器」断言）。
- `pnpm release:check v0.63.0` 通过；三平台安装包与 Android 签名包由 GitHub Release 工作流构建。
- 未在干净环境完成三平台安装包的手工安装验收，发布后需按 `docs/RELEASE.md` 复核更新检查与安装流程。

## v0.62.0 — 2026-11-07（MCP 客户端配置一键写入 · 代码块编辑体验）

### 新增

- **一键写入客户端配置**：设置 → MCP 集成新增客户端列表，可直接把当前服务地址与 Token 写入 Claude Code、Codex、Cursor、VS Code、Windsurf、Cline 的本机 MCP 配置，无需手动复制 JSON。Claude Desktop 的远程连接器仍需在其 Connectors UI 添加。
- **安全合并**：只替换 `ainote` 条目，保留同一文件里的其他服务器与顶层字段；文件不是合法 JSON 时不覆盖并显示原因；临时文件 + rename 原子写，Unix 下保留原权限。
- **自动同步**：轮换 Token 或修改端口后，自动更新所有已写入的客户端；失败项在设置页提示，不阻断轮换本身。
- **风险提示**：客户端配置包含 Token 明文，界面明确提示「仅本人可读」；移动端不提供该能力。

### 修复

- **软渲染编辑代码块时不再显示 ``` 围栏**：光标进入代码块后就地编辑正文，围栏默认隐藏，围栏行只保留行高充当代码块的上下内边距——看不到反引号，也不会多出一条空行；只有光标落到围栏行本身（改语言 / 改围栏）或选区跨过围栏时才淡显。点击已渲染的代码块直接进入正文首行，不再先落到围栏上把 ``` 顶出来。
- **代码块底部空白**：复制 / 自动换行两个按钮由竖排改为右上角横排，块高只随正文与滚动条轨道变化——单行代码块的渲染高度由 94px 收到 74px，不再被两个 28px 图标撑出半块空白；滚动条与正文的间距从 10px 收到 6px。
- **编辑态代码块左右贴边**：CodeMirror 运行时注入的 `.cm-line { padding: 0 2px 0 6px }` 与行级装饰同为单类选择器且注入在后，一直把代码块的 16px 内边距压成 0。现在装饰选择器带上 `.cm-line` 提高优先级，编辑态与渲染态内边距一致。

### 跨端影响

- **Desktop Impact**：设置页 MCP 集成新增客户端写入列表（含 Token 明文，明确提示仅本人可读）；软渲染编辑态隐藏代码围栏、代码块操作区横排，Markdown 预览与富文本共用同一容器 CSS。
- **Mobile Impact**：MCP 客户端写入是桌面专属能力，移动端不出现入口；触屏代码块沿用同一容器（44px 命中区横排、12px 内边距），窄屏代码宽度相应让给操作区，预览 / 软渲染 / 富文本渲染一致。

### 验证

- `pnpm build` 通过；`pnpm test` 249 个文件通过（1512 passed，1 skipped）；`pnpm lint` 通过。
- `cargo test mcp --lib`：51 passed（含配置路径、JSON/TOML 合并与原子写、六种客户端条目格式、Token/HTTP/工具/加密笔记）。
- `cargo test`：493 passed、6 ignored；14 项 Windows 专有路径分隔符断言失败（与既有记录相同，CI 在 ubuntu-22.04 运行）。
- `pnpm exec playwright test`：172 passed（含新增「按钮横排 + 编辑态围栏隐藏」断言）；`richtext-flow` 清除格式一例首轮偶发失败，单独复跑通过（与本改动无关）。
- 截图复核：桌面预览 / 软渲染渲染态 / 软渲染编辑态 / 移动 390px / 富文本五处布局。
- 未在真实 Claude Code / Codex / Cursor / VS Code / Windsurf / Cline 上执行手工连接验收；发布前需按 `docs/MCP_INTEGRATION_PLAN.md` §7 验证写入后客户端能发现工具。

## v0.61.0 — 2026-11-06（MCP 集成：外部 AI Agent 操作笔记）

### 新增

- **桌面端 MCP 服务端**：设置 → MCP 集成可启用本机 `POST /mcp` Streamable HTTP 端点；默认关闭，仅监听 `127.0.0.1`，所有请求要求 Bearer Token，Token 存 SecureStore 且只在首次生成/轮换时一次性展示。
- **协议兼容**：同时支持 MCP `2026-07-28`（无 initialize、每请求 `_meta`、`server/discover`、`resultType`）与 `2025-11-25` / `2025-06-18` / `2025-03-26`（initialize、无会话）。
- **7 个笔记工具**：`list_notes`、`read_note`、`search_notes`、`create_note`、`update_note`、`append_note`、`patch_note`；写工具仅接受 `.md`，使用 `expectedRevision` 乐观并发，路径复用现有穿越/符号链接防御。
- **数据安全协同**：写前检查未落盘草稿并获取 `RepoWriteLock`；加密笔记锁定态拒绝、解锁后仍以密文落盘；写入后广播 `mcp:notes-changed`，前端失效查询并在无脏草稿时重载编辑器；不自动提交 Git。
- **安全边界**：校验 `Origin` / `Host` 为回环地址，body ≤ 2 MB，串行处理请求，单请求 panic 兜底；日志脱敏新增 `ainote_mcp_` 前缀。

### 跨端影响

- **Desktop Impact**：设置页新增「MCP 集成」；新增本地 HTTP 监听、Token 管理、写锁/草稿守卫复用与 UI 变更事件。
- **Mobile Impact**：无入站服务、设置入口不出现；共享类型/i18n/API 可编译，Rust 侧为 stub。

### 验证

- `pnpm build` 通过；`pnpm test` 249 个文件通过（1506 passed，1 skipped）；`pnpm lint` 通过。
- `cargo test mcp --lib`：30 passed（协议/工具/HTTP/Token/加密笔记/路径安全）。
- `cargo test`：472 passed、6 ignored；14 项 Windows 专有路径分隔符断言失败（与 v0.60.1 已记录的既有问题相同，CI 在 ubuntu-22.04 运行），本次 MCP 相关测试全部通过。
- 未在真实 Claude Desktop / Cursor 上执行手工连接验收；发布前需按 `docs/MCP_INTEGRATION_PLAN.md` §7 完成一次真实客户端闭环。

## v0.60.2 — 2026-11-06（代码块滚动条按需显现；更新说明随清单下发）

### 改进

- **代码块滚动条按需显现**：Markdown 预览、软渲染与富文本代码块的自定义横向滚动条默认隐藏，鼠标悬停代码块时淡入，键盘聚焦轨道或拖动时同样可见；触屏设备没有 hover，保持常驻可拖。轨道空间保留，代码块高度不随悬停跳动，长代码块不再常驻一条灰条干扰阅读。

### 修复

- **Windows 更新弹窗没有发布说明**：`latest.json` 的 `notes` 改为 Release 正文的「更新内容」段落（新增 `scripts/updater-notes.mjs` 及单测），说明随清单一次下发，不再依赖 WebView 对 `api.github.com` 的二次请求；发布前校验 `notes` 非空且不含安装说明，缺失即拦截公开 Release。取不到说明时弹窗展示「此版本没有填写发布说明」，回退请求失败写入前端告警日志，不再静默吞掉。

### 跨端影响

- **Desktop Impact**：桌面端代码块滚动条只在悬停/键盘聚焦时显现；Windows 更新提示恢复显示更新内容。
- **Mobile Impact**：触屏无 hover，滚动条保持常驻可拖动；移动端更新链路（App Store / APK）未改动。

### 验证

- `pnpm build`、`pnpm test`、`pnpm lint` 通过；`pnpm test:e2e e2e/code-block-ui.spec.ts` 4 passed（新增悬停断言：初始 `opacity: 0` → 悬停 `1` → 移开 `0`）。
- `pnpm release:check v0.60.2` 校验三处版本一致。

## v0.60.1 — 2026-11-06（修复：Android 一打开就闪退）

### 修复

- **Android 启动即 SIGABRT**：`MainActivity` 在 `super.onCreate` 之前调用 `Keyring.initializeNdkContext(applicationContext)`，而 Tauri 2.12（tao 0.37.1）起 tao 又会在 `Rust::onCreate` 里用 `applicationContext` 初始化一次 ndk-context；`ndk-context 0.1.1` 的 `initialize_android_context` 内部是 `assert!(previous.is_none())`，第二次初始化 panic 后穿出 `extern "C"` 边界 `abort`，表现就是点图标立刻闪退。现在移除应用侧初始化，统一交给 tao；`android-native-keyring-store`、`android_jni` / `android_bridge` 的 JNI 桥接继续使用同一份 Application Context，凭证与 APK 安装链路不受影响。删除不再需要的 `io/crates/keyring/Keyring.kt`。
  - 影响范围：v0.59.0 起（`tauri 2.12.4` / `tao 0.37.1`）的 Android 包全部无法启动；最后可用的 Android 版本是 v0.58.5（`tao 0.35.3` 不初始化 ndk-context）。真机复现与修复验证见下方「验证」。
- **登录页「如何获取 Token」**：改由系统浏览器打开（Android 壳内的 `window.open` / `target=_blank` 不会创建新窗口，点击后没有任何反应）。

### 新增

- **启动期 panic 可观测性**：tao 把 Rust 的 stdout / stderr 重定向到 logcat（tag `RustStdoutStderr`）的动作发生在 `onFirstActivityCreate`，启动阶段 `Rust::onCreate` 里的 panic 早于它，此前只能从 tombstone 看到 `Java_..._Rust_onCreate` + `panic_cannot_unwind`，看不到 panic 文案。现在 `platform/android_panic.rs` 在 `.so` 加载时（`.init_array` 构造器，早于任何 JNI 调用；`run()` 入口再幂等兜底一次）安装 panic hook：panic 文案按行切块写入 logcat（tag `ainote::panic`），并调用 bionic `android_set_abort_message` 把首行摘要写进 tombstone 的 `Abort message`；原 hook 保留，`stderr` 与 `RUST_BACKTRACE` 行为不变。切块逻辑是纯函数并带单测。

### 跨端影响

- **Desktop Impact**：无行为变化——改动仅在 Android 原生壳、Android-only 的 panic hook（桌面端只参与编译与单测）与文档。
- **Mobile Impact**：Android 恢复可启动；启动期崩溃从此在 `adb logcat` 与 tombstone 里都能直接读到原因。

### 验证

- 真机（OPPO PGJM10 / Android 14 / arm64）复现 v0.60.0 崩溃：`adb logcat -b crash` 为 `Java_dev_ainote_app_Rust_onCreate` → `panic_cannot_unwind` → `SIGABRT`，进程存活 < 1s，且无 `JNI DETECTED ERROR`；反查 APK 内 `.so` 确认包含 `assertion failed: previous.is_none()` 与 `Java_io_crates_keyring_Keyring_00024Companion_initializeNdkContext`，与「重复初始化 ndk-context」的链路一致。
- `pnpm build`、`pnpm test`（243 个文件，1474 passed，1 skipped）、`pnpm lint` 通过。
- `cargo test`：441 passed、6 ignored；14 项 Windows 专有的路径分隔符断言失败（`sub\body.md` vs `sub/body.md`，与本次改动无关，CI 在 ubuntu-22.04 上运行）。
- Android 包需在 macOS / CI 上重建后在真机复验启动（Windows 本地不支持 Android 构建）；复验方式：`adb logcat -c && adb shell am start -n dev.ainote.app/dev.ainote.app.MainActivity`，`adb logcat -b crash` 应无 `Fatal signal`。

## v0.60.0 — 2026-11-06（代码块 UI 统一、Tauri 与 Android 工具链升级）

- 统一 Markdown 预览、软渲染与富文本代码块的语言标签、复制按钮、折行切换和横向滚动条；共享展示状态，并适配阅读主题、触屏及打印导出。
- 升级 Tauri 2.12.5、CLI 2.12.4、Wry 0.57.1 及相关官方插件；Android 使用 Gradle 9.8.2、AGP 9.5.1、Kotlin 2.2.10、SDK / targetSdk 37、Build Tools 37.0.0、NDK 30.0.16248370。本机以 Android Studio JBR 25.0.4 构建，发布 CI 同步改用 JDK 25。
- Android 最低版本提高到 **Android 12（API 31）**，Tauri 配置、Gradle、需求和本地化提示保持一致；快速解锁使用平台强生物识别或设备凭证，移除旧指纹接口及权限。新增 API 31 能力探测回归测试，前端 ESLint 排除 Android 构建报告。
- 沿用 Tauri 2 官方 AGP 9 兼容模式（外置 Kotlin、旧 DSL），等待上游插件支持后再全面迁移；Kotlin 与官方模板对齐，避免 Kotlin 2.4 和 lint 分析 API 的已有兼容问题。
- **Desktop Impact**：共享原生运行时与通知、更新、进程等插件升级；桌面壳布局不变。
- **Mobile Impact**：Android 11 及以下不再支持；iOS 最低版本按升级后的原生依赖要求统一为 15.0，Xcode 工程与 Tauri 配置同步。
- 验证：`pnpm build`、`pnpm test`（1471 passed，1 skipped）、`pnpm lint`；Rust 单测 464 passed、7 ignored，另 4 项集成测试通过；桌面 Release 构建与新进程启动检查、Android arm64 Release APK、iOS arm64 模拟器无签名 Release Archive 通过。APK 元数据确认 minSdk 31 / targetSdk 37；API 31 快速解锁 3 项测试通过。JDK 25 下 `gradlew help` 与 `build --dry-run` 通过。
- E2E 全量 167 passed、2 项工作区打开超时，失败两项单独重跑均通过。完整 Android `lintUniversalRelease` 已能完成分析，不再出现 Kotlin 分析 API 崩溃，但仍因原有 TV 声明缺少横幅与触屏可选声明而失败（2 errors）；未修改 TV 支持范围。未验证真机系统认证弹窗或 iOS 真机签名 Archive。

## v0.59.1 — 2026-11-06（修复：预览代码块滚动条、无语言代码块空白与未命名笔记重命名竞态）

### 修复

- **预览长代码块滚动条**：WebKit / macOS Tauri 会忽略自定义滚动条样式并自动隐藏浮层轨道，导致长代码块只能靠触控板横移、看不到可操作入口。现在隐藏原生横向条，由预览组件绘制始终可见的轨道，支持拖动滑块、点击轨道以及 `Home` / `End` / 方向键操作；打印与导出时自动隐藏。
- **无语言围栏代码块空白**：`highlightAuto` 对无法识别语言的纯文本会返回空结果树，软渲染随后把代码正文清空。现在高亮无结果时保留已写入的源码，无语言代码块不再显示空白。
- **未命名笔记重命名竞态**：修复重命名后旧路径被保存队列重新创建的问题；同时阻止改名提交期间 Enter 与失焦并发触发、旧草稿晚到保存覆盖新路径的竞态。

### 跨端影响

- **Desktop Impact**：共享 Markdown 预览恢复稳定可见、可拖动的横向滚动条；桌面端软渲染与重命名保存链路同步修复。
- **Mobile Impact**：复用同一套预览、软渲染与保存 Hook，移动端单栏预览同样生效；滚动条适配触屏拖动。

### 验证

- `pnpm build`、`pnpm test`（239 个文件，1465 passed，1 skipped）、`pnpm lint` 通过。
- `cargo test --manifest-path src-tauri/Cargo.toml --locked`：464 passed，7 ignored；`pnpm test:drills`：7 passed。
- `pnpm test:e2e`：165 passed；另以 Playwright WebKit 桌面 900×420 与移动 390×320 视口确认长代码块滚动轨道可见、可拖动。

## v0.59.0 — 2026-10-17（功能：快速捕捉、双链 2.0、AI 引用与编辑手感）

### 新增

- **快速捕捉**：桌面端新增全局快捷键与托盘「快速捕捉」入口，默认 `Cmd/Ctrl+Shift+Space`，可在「设置 → 通用」录制、修改或恢复默认；捕获框首行生成标题，路径写入 `inbox/YYYY-MM-DD-HHmmss-<首行slug>.md`，支持标签、剪贴板 URL 与 `Cmd/Ctrl+Enter` 保存。Android 接入 `ACTION_SEND` 文本、链接与单张图片，先写入 app cache，用户确认后才落盘；取消、无仓库或保存失败时保留待处理分享，下次启动可恢复。
- **双链 2.0**：索引增加 `aliases` 与 `headings`，支持 `[[笔记#标题]]`、`[[笔记#标题|显示文本]]`、标题自动补全与标题级跳转；Markdown 面板可增删别名。双链面板按需扫描未链接提及，排除 frontmatter、代码、URL、Markdown 链接与已有双链，支持逐条或二次确认批量转换；索引过期时整批拒绝写入并返回 `WIKI_10001`。
- **AI 可验证引用**：全库问答改为结构化 `ContextSnippet` 检索，回答通过 `[n]` 标注依据；流式响应先发送 `citations`，再发送正文 `delta`。前端区分实际引用芯片与本次全部来源，模型漏标时仍展示来源并提示；点击芯片会先保存当前草稿，再按行号、引用文本或标题跨笔记定位。加密笔记始终排除。
- **编辑手感**：新增专注模式、字数 / 行 / 列状态栏、打字机滚动与笔记后退 / 前进历史；目录搜索与命令面板共用类型 / 目录筛选和结果计数，命中词以安全片段高亮渲染。

### 修复

- 修复 Markdown 别名面板在损坏 YAML 下可能崩溃的问题；解析失败时仅停止别名写入，不覆盖原 frontmatter。CRLF 文档写入别名后保持换行风格，不再重复生成 frontmatter 分隔线。

### 跨端影响

- **Desktop Impact**：新增全局快捷键插件、托盘捕获项、设置页「通用」分区、统一捕获弹窗、双链别名 / 提及区、AI 引用芯片与编辑状态栏；默认三栏布局不变。
- **Mobile Impact**：Android 新增文本 / 链接 / 单图分享入口与 cache intake 恢复流程；单栏壳支持专注模式、编辑统计、打字机滚动、导航历史与搜索筛选。iOS 分享扩展与 `ACTION_SEND_MULTIPLE` 不在本版本范围。

### 验证

- `pnpm build`、`pnpm test`（236 个文件，1452 passed，1 skipped）、`pnpm lint` 通过。
- `cargo test --offline --manifest-path src-tauri/Cargo.toml`：466 passed，7 ignored。
- `pnpm test:e2e`：163 passed；覆盖桌面与 390px 移动端的快速捕捉、双链逐条 / 批量转换、AI 引用芯片与跳转、专注模式、统计、打字机滚动、导航历史与搜索筛选高亮。

## v0.58.5 — 2026-10-13（修复：移动端长按复制菜单重叠）

- Markdown 写作 / 源码 / 预览及富文本正文移除长按自动打开应用菜单的计时器；触摸 / 触笔的上下文事件交给系统选择与剪贴板菜单，避免遮挡选区手柄。旧版移动 WebView 无输入来源时同样优先保留系统菜单。
- **Desktop Impact**：鼠标右键继续打开应用菜单，包括触屏设备外接鼠标；本次为既有交互缺陷修复，因此修改共享菜单接线并移除失效长按 Hook，未新增业务功能。
- **Mobile Impact**：触屏长按保留系统选区和复制菜单，格式、AI 与加密操作保留工具栏入口；平台输入来源策略集中在 `src/platform/text-context-menu.ts`。
- 验证：`pnpm build`、`pnpm test`（1420 passed，1 skipped）、`pnpm lint` 与 `cargo test --locked` 发布门禁通过；全量 Playwright 151 passed，包含四种移动视图及三种桌面视图菜单回归。新增平台策略单测覆盖旧 WebView 与外接鼠标。
- 原生构建：Android arm64 Release APK 与 iOS arm64 模拟器无签名 Release Archive 通过；未修改 Rust。Playwright 使用触屏模拟及合成上下文事件，不覆盖系统浮动菜单本身；尚需 Android / iOS 真机验证长按选词、拖动手柄扩选与实际复制，iOS 真机签名 Archive 尚未验证。

## v0.58.4 — 2026-10-06（优化：链接浮层地址字段化，动作行重心摆正）

### 优化

- **地址字段化**：链接浮层的地址此前是一条悬在卡片上的裸文本，和下方动作行一头轻一头重。现在改为次级底色圆角字段，和动作行同宽、同为 32px 高，上下两块视觉重量对齐。
- **邮箱动作行等分**：「编辑 / 复制邮箱」等分撑满一行，去掉中间那段让重心偏右的空白；http 外链维持原有动作集（复制、编辑图标 + 访问主按钮），只共用新的地址字段样式。

### 测试

- 复用双视口 e2e `e2e/link-overlay.spec.ts`（桌面 1280×900 / 移动 402×874）覆盖浮层动作与关闭行为；样式调整通过 e2e 渲染截图逐版比对确认。
- 验证：`pnpm build` / `pnpm lint` 通过；`pnpm test` 228 文件 1412 用例通过（1 skipped）；`pnpm test:e2e` 144 passed。

## v0.58.3 — 2026-10-06（修复：邮箱浮层复制后不关闭 · 编辑按钮不同款 · 编辑回显 mailto: 前缀）

### 修复

- **复制后浮层不关闭**：v0.58.2 把邮箱链接的复制升为主按钮后，点它只写入剪贴板、浮层赖着不走。现在复制与「访问」同口径——复制即关闭浮层。
- **编辑与复制按钮不同款**：邮箱场景下「编辑」是图标小按钮、「复制邮箱」是带文字的主按钮，并排像两个来源。现在编辑改为同款带文字按钮（次级描边、主色实心），等高、等圆角、等内距。
- **编辑回显 `mailto:` 前缀**：链接编辑框此前直接回显 `mailto:jonvanve50@gmail.com`。现在回显去掉前缀、只显示地址，提交时由 `normalizeLinkInput` 自动补回；同时裸邮箱输入（Markdown 软渲染与富文本链接）都规范化为 `mailto:`，不会再被判定为非法链接。

### 测试

- e2e `e2e/link-overlay.spec.ts` 扩展：点「复制邮箱」后浮层消失、点「编辑」后输入框回显 `someone@example.com`，桌面 1280×900 与移动 402×874 各跑一遍。
- 新增单测：复制后关闭浮层、`mailto:` 回显去前缀、裸邮箱规范化为 `mailto:`（`src/platform/links` 与富文本 `linkUrl` 两条入口）。
- 验证：`pnpm build` / `pnpm lint` 通过；`pnpm test` 228 文件 1412 用例通过（1 skipped）；`pnpm test:e2e` 144 passed。

## v0.58.2 — 2026-10-06（修复：邮箱链接不再给出点了没反应的「访问」）

### 修复

- **邮箱链接的失效动作**：软渲染把裸邮箱识别成 `mailto:` 链接，点击后弹出的动作浮层里却带着一个「访问」按钮；而外链白名单只放行 http/https（`open_external` 的安全基线，同样拒绝 mailto），点下去必然没有任何反应。现在邮箱链接的浮层改为「编辑 + 复制邮箱」：复制升为主按钮，不再出现访问。
- **地址展示**：动作浮层与预览里的邮箱不再带 `mailto:` 前缀，直接显示 `someone@example.com`。
- **预览与右键菜单统一口径**：预览模式的邮箱链接接入同一动作浮层（此前是 `target="_blank"` 的原生链接，壳内点不动）；预览右键菜单对不可打开的链接（邮箱、站内相对路径）不再给出「打开链接」，只保留「复制链接」。
- **打开失败不再静默**：编辑区外链打开失败改走统一错误提示，不再无声吞掉。

### 测试

- 新增 e2e `e2e/link-overlay.spec.ts`：桌面 1280×900 与移动 402×874 各验证「邮箱链接只有复制、没有访问」与「http 外链仍保留访问」。
- 新增 / 更新单测：`isMailtoUrl` 判定、邮箱地址展示、`LinkOverlay` 邮箱动作集、预览邮箱链接拦截原生导航、预览右键菜单对不可打开链接的处理。
- 验证：`pnpm build` / `pnpm lint` 通过；`pnpm test` 228 文件 1410 用例通过（1 skipped）；`cargo test --locked` 通过；`pnpm test:e2e` 144 passed。

## v0.58.1 — 2026-09-30（移动端：编辑器工具栏收成一行 · 顶栏不再重复笔记名 · 保存失败整行可读）

### 优化

- **编辑器工具栏收成一行**：手机上标题、视图切换与「⋯」原本各占一行（工具栏 76px），其中切换行右侧空置 188px（52% 行宽）。现在三者共用一行，工具栏降到 45px：375×667 上正文可视高度 487px → 518px（+6.4%），320px 极窄屏同样成立。`flex-basis: 0` 保证标题再长也只截断、不会把切换挤到第二行。
- **格式工具栏不再有幽灵纵向滚动与滑轨**：内联 tooltip（`absolute` 挂在按钮下方）曾把工具栏撑出 27px 纵向滚动区，而 `overflow-x: auto` 让它连带变成可纵向滑动，手机上竖划就会误滚工具栏；现在只保留横向滑动并隐藏滑轨（与列表标签页、冲突分页签一致），标题输入框抬到 36px 便于触控。
- **顶栏不再重复笔记名**：编辑器页顶栏原本和下方工具栏显示同一个笔记名。现在顶栏改显仓库名（`text-sm` 次级色）做定位，笔记名只留在下方可编辑的工具栏里；列表页顶栏同时改为跟随当前分组名（此前恒显示「笔记」，切到待办 / 标签 / 回收站时标题是错的）。
- **保存失败整行显示**：错误信息此前要和视图切换、⋯ 抢宽度，只能分到约 190px 并被省略号截断；现在错误独占一行（`flex-basis: 100%`），消息、重试与下一步提示完整可读。

### 测试

- 新增移动端 e2e：编辑器工具栏单行布局（两组同一水平线、工具栏高度 < 56px、标题不压切换、格式工具栏无滑轨与纵向滚动、正文起点 < 160px）。
- 新增单测：编辑器页顶栏显示仓库名且不含笔记名、列表页标题跟随当前分组。
- 验证：`pnpm build` / `pnpm lint` 通过；`pnpm test` 228 文件 1407 用例通过（1 skipped）；`cargo test --locked` 453 passed（7 ignored）加集成 4 passed；`pnpm test:e2e` 140 passed。

## v0.58.0 — 2026-09-30（优化：编辑器工具栏收敛 · 版本入口三合一 · 菜单键盘漫游；修复：软渲染列表标记撑高行内光标）

### 优化

- **编辑器工具栏收敛**：笔记顶部工具栏常驻项只保留视图切换（仅 Markdown）与「⋯」溢出菜单，主题 / 笔记历史 / 双链 / AI 与文件操作全部收进菜单，内容优先；AI 入口在未配置模型时显示引导文案并直接跳转「设置 → AI」，加密笔记仍按决策③④禁用并说明原因。保存状态同时收敛为「静默即已保存」：干净态不再常驻「已保存」，只在「保存中 / 有未保存修改」时显示。
- **版本入口三合一**：导航轨原本并排的「提交 / 丢弃 / 图谱」三个图标合并成单个「版本」菜单，未提交变更徽标上移到该入口，「丢弃」按危险项呈现；三个对话框仍保持按需懒加载，图标噪音与误点率随之下降。
- **富文本工具栏**：低频的插入类命令（代码块 / 表格 / 分割线 / 图片）收进「插入」下拉菜单，常用行内与块级命令仍一键可达；工具栏 chrome 与软渲染工具栏统一为 `bg-bg-secondary/60 px-6`。
- **设计令牌**：锁定态入口（导航轨 Vault 按钮、Vault 状态头）由硬编码 `amber-500` 改用 `text-warning` 令牌，同步按钮圆角与轨道其余按钮对齐。

### 无障碍

- 新增共享下拉原语 `ToolbarMenu`（顶栏溢出 / 格式栏选择器 / 导航轨分组入口共用，声明 `role="menu"`），并补齐对应键盘行为：打开即入焦首项，`↑`/`↓`/`Home`/`End` 循环漫游，`Escape` 关闭并把焦点归还触发按钮，子视图内 `Escape` 先退回主列表，`Tab` 交回触发按钮。标题级别菜单改用 `menuitemradio` + `aria-checked` 表达「多选一」，图片项键盘可达。

### 修复

- **软渲染无序列表光标过长**：圆点的 `scale(1.7)` 原本挂在 widget 根节点上，而 CodeMirror 正是用该根节点的矩形计算「光标停在列表标记处」的几何，光标因此被撑到行高的 1.7 倍（25.5px → 43.35px），上下探出并压到相邻行。现在放大只作用在内层圆点元素上，圆点大小与位置保持像素级不变，光标恢复为行高。

### 工程

- 「版本历史」统一为「笔记历史」（界面文案、注释、单测断言与 e2e 同步）。
- 忽略设计工具本地产物 `.impeccable/`，并将已误提交的本地配置移出版本控制。

### 测试

- 新增单测：`ToolbarMenu`（键盘漫游 / 焦点归还 / 子视图返回 / 单选语义）、`VersionNavMenu`、软渲染圆点根节点几何；`EditorToolbar` / `FormatToolbar` / `ToolbarOverflowMenu` / `NoteThemePicker` / `RichTextToolbar` 的断言同步收敛后的结构。
- 新增 e2e：`menu-keyboard.spec.ts`（桌面 / 移动 / 小屏 4 例）、软渲染无序列表标记处光标高度。
- 验证：`pnpm build` / `pnpm lint` 通过；`pnpm test` 228 文件 1406 用例通过（1 skipped）；`cargo test --locked` 453 passed（7 ignored）加集成 4 passed；`pnpm test:e2e` 139 passed。

## v0.57.2 — 2026-09-27（安全：回收站路径穿越修复；工程：CI 质量门禁 · 活文档校正 · 清理死代码）

### 安全

- **回收站路径穿越（S1）**：`.trash/manifest.json` 会随 Git 提交、从远端同步，属于**不可信内容**，而回收站正文路径 `.trash/<id>.md` 是按清单里的 `id` 拼出来的。此前 `restore` / `permanent_delete` / `empty` 直接使用该 id：恶意仓库只要在清单里写入 `../../` 形态的 id，就能在恢复时把仓库外文件读进仓库并推送出去，或在彻底删除 / 一键清空时删掉仓库外任意文件。现在三条路径入口都先过 `validate_id` 白名单（非空、≤128、仅 `[A-Za-z0-9_-]`）。
- **恢复目标同样不可信**：`restore` 的 `path` 也来自清单，现经 `validate_rel_path` 词法校验（拒绝绝对路径与 `..`）加 `resolve_within_root` 符号链接防御；`create_dir_all` 移到两道校验之后，堵住「`../../x` 先在仓库外建出目录」的侧信道（此前会先建目录再校验）。`empty` 遇到非法 id 记警告并跳过，其余条目与清单照常清理，避免「一键清空」变成任意删除入口。

### 工程

- **CI 质量门禁**：新增 `.github/workflows/ci.yml`，`push` 到 `main` 与所有 PR 并行跑三个 job——`frontend`（`pnpm build && pnpm test && pnpm lint`）、`e2e`（Playwright Chromium 全量 `pnpm test:e2e`）、`rust`（Linux WebKit 依赖 + `cargo test --locked`），带并发取消与超时；`docs/ARCHITECTURE.md` / `docs/CODING_STANDARDS.md` 同步说明门禁位置。
- **清理死代码**：移除已无引用的 `NoteList.tsx` / `NewNoteDialog.tsx` 及其测试，并清理 `src/i18n/messages.ts` 中随之失去引用的 10 个文案键。
- **活文档校正**：`docs/ARCHITECTURE.md` 目录树按真实文件系统重写（features 全景、`api/` 补 `error.ts` / `index.ts`、`commands/` 全量按真实文件名重写含 `vault` / `metrics` / 顶层单文件、`services` / `repositories` / `domain` / `platform/quick_unlock` 清单更新），`lib/` 统一改为前端 `src/utils/`（`AGENTS.md`、`docs/CODING_STANDARDS.md` 同步）。

### 测试

- 新增 5 条回收站安全回归测试：穿越 id 的恢复 / 彻底删除必须拒绝且不读不删仓库外文件、清空跳过非法 id 但清理正常条目、穿越恢复目标必须在建目录之前被拒。
- 验证：`pnpm build` / `pnpm test`（225 文件 1381 用例，1 skipped）/ `pnpm lint` 通过；`cargo test --locked` 453 passed（7 ignored）加集成 4 passed；`pnpm test:e2e` 134 passed。

## v0.57.1 — 2026-09-27（优化：编辑器主题与 AI 入口统一到顶部工具栏）

### 优化

- **阅读主题与 AI 入口统一到编辑器顶部工具栏**：这两个入口此前分处两地——Markdown 笔记在顶部工具栏，富文本（`.ainote`）笔记却在格式工具栏最右端、紧挨撤销 / 重做。现在两种笔记类型共用同一位置：顶部工具栏右侧固定按「阅读主题 → 版本历史 → 双链与标签 → AI → 更多」排列（富文本仍隐藏视图切换），富文本格式工具栏右段只保留撤销 / 重做，回到「格式工具栏只承载作用于选区 / 光标的内容操作」的定位。
- 富文本的 AI 菜单状态仍留在编辑器内部（生成需要 TipTap 选区），通过 ref 把菜单触发器注册给顶部工具栏，AI 生成、预览确认与落笔行为完全不变；加密笔记禁用 AI 与版本历史的说明文案不变。

### 测试

- 更新 `EditorToolbar` / `NoteEditorContent` / `RichTextToolbar` 单测：富文本下阅读主题入口保留、AI 入口在两种笔记类型下同位置、顶部 AI 入口对富文本走编辑器注册的菜单触发器（Markdown 仍走写作菜单）、格式工具栏不再出现主题与 AI。
- 新增 Playwright 用例（桌面 1280×900 与移动 402×874 各一条）：富文本笔记里阅读主题与 AI 出现在顶部工具栏，格式工具栏只留撤销 / 重做。

## v0.57.0 — 2026-09-27（新增：待办启动摘要卡与待办入口数量角标）

### 新增

- **待办启动摘要**：每天首次进入工作区时，若存在「未完成且（已逾期 或 今天到期）」的任务，就在顶部提醒浮层里给一张**非模态摘要卡**——计数 + 最多 3 条最紧要任务（逾期优先，超出只给「还有 N 项」）+「查看待办」，右上 × 关闭。逾期任务通常已经没有未来的 `remindAt`，原有的到点提醒通道覆盖不到它们，这一条补的正是这个缺口；形态刻意不用模态弹窗、不打断操作，卡片排在到点提醒卡片之前。**展示即在本机记下「今天已提示」**（`localStorage`，按仓库 + 本地日期，写入时裁掉 7 天前的条目），同一天再次启动、重启、切换仓库再回来都不重复；跨过本地午夜或应用从后台回到前台时按新日期重新判断，窗口不可见时不提示（否则后台跨天会把当天的提示用掉）；卡片内容每次渲染从任务板现算，勾完 / 删完自动收起。「查看待办」会打开待办并定位到最紧要的那条任务。
- **待办入口数量角标**：桌面导航轨与移动底部导航的「待办」入口常驻显示未完成的「逾期 + 今天到期」数量，超过 99 收敛成 `99+`，有逾期用危险色、仅今天到期用警示色；数量并入入口的无障碍名字。口径与待办分组完全一致（逾期含「今天但已过具体时刻」，只到天的截止按当天 23:59 视作今天到期），无日期任务不进摘要卡也不进角标。

### 测试

- 新增前端用例：`buildStartupDigest` 的计数 / 排序 / 3 条上限 / 只到天与带时刻的逾期口径 / 已完成排除，`startupDigestLog` 的读写、仓库与日期隔离、过期条目裁剪、损坏内容降级、`localStorage` 不可用时内存兜底，`useTaskStartupDigest` 的每天一次、同仓库同日重挂不提示、切仓库各自计时、跨天回到前台重新提示、窗口不可见不提示不写记录、动作收起、任务清空自动收起，`ReminderAlertStack` 的摘要卡与到点提醒卡片共存且次序正确，`NavCountBadge` 的 0 不渲染 / `99+` / 无障碍属性。
- 新增 Playwright 用例（桌面与移动各一条）：启动摘要卡文案与角标数字、点「查看待办」定位到最紧要的一条、同一天重新打开应用不再提示、关掉卡片后不再打扰且任务处理完角标消失。
- 修正 E2E mock 的 IPC 返回值语义：结果跨边界时与真实 `invoke` 一样返回副本，避免种子数据原地改动导致「内容变了但引用没变」——此前总览面板在 E2E 里因此长期不刷新，掩盖了两处定位器歧义。

## v0.56.0 — 2026-09-26（新增：富文本格式刷 / 清除格式 · 按文件丢弃本地改动；修复：任务列表观感与列表文档加载白屏；统一四处勾选框绘制）

### 新增

- **按文件丢弃本地改动（P1-19）**：桌面导航轨与移动端头部新增「丢弃本地改动」入口（有待提交变更时才出现徽标），面板列出工作区待提交变更并支持单选 / 多选 / 全选，二次确认后按文件回滚到上次提交：`modified` / `deleted` 恢复到 `HEAD` 版本（并同步 index），`added`（没有历史版本）彻底删除、不进回收站，因此确认框必须勾选「我了解这些改动丢弃后无法恢复」才能执行。后端 `git_discard_changes` 与同步 / 提交共用仓库写锁（并发时 `SYNC_4005`），合并冲突未解决时直接拒绝（新增 `SYNC_4006`），执行前重新读取 `changed_files` 复核，只处理确实仍是待提交变更的路径（已提交的路径计入 `skipped` 如实反馈）。丢弃前先把未落盘草稿写入磁盘，保证「丢弃」覆盖用户刚敲的内容；成功后整个工作区读取面失效并经强制重载通道让编辑器以磁盘内容为准（当前笔记本身被删除时回到列表）。加密笔记与普通文件同规则：不读历史 blob，只读写工作区与 `HEAD`。
- **富文本格式刷**：工具栏行内格式组右侧新增「格式刷」。单击复制当前光标 / 选区的格式并进入待刷态（按钮高亮 + 工具栏提示「已复制格式，选中目标文本即可应用」），随后选中目标文本即自动套用，用后退出；待刷态再次单击可取消。
- **复制范围可预期**：行内格式（加粗 / 斜体 / 删除线 / 行内代码 / 字体 / 字号 / 颜色 / 高亮）加「正文 / H1–H6」的段落类型。链接、`[[双链]]`、`#标签` 是内容语义，复制过去会改变含义，因此不参与复制，刷到目标时也不会清掉目标上已有的链接与双链；列表、引用、代码块属于结构而非格式，同样不动。从正文（无格式）复制再刷到带样式文本即「只清样式」。
- **富文本清除格式**：工具栏新增「清除格式」，与编辑器右键菜单共用同一条命令——清除行内格式，并把标题 / 引用 / 列表等块级类型还原为正文。

### 修复

- **任务项里「复选框后面」点不进去、输不了字**：任务项的内容区默认只有文字宽度（`fit-content`），复选框右侧与文字右侧都是点不进去的死区；空任务项更是只剩 0 宽的可点区，触摸端点了不出光标，自然也没法输入。现在内容区占满整行剩余宽度，行内间距改由内容区的 `padding-left` 承担（不再用 `gap` 留出死区），点行内任意位置都能落光标。
- **勾选框在四处渲染面统一**：富文本编辑器自绘的勾选框此前只作用于编辑器——Markdown 软渲染与只读预览还是系统原生勾选框 + `accent-color`（观感随平台而变），预览里的任务项还会同时显示列表圆点。现在绘制抽到 `src/styles/note-task-check.css` 一处，四处（含 PDF 打印）共用，尺寸取 `--note-check-size` 按字号等比缩放；预览的任务项去掉圆点。打印页把 `--note-*` 钉到浅色纸面，深色应用主题不会再影响纸上配色。
- **任务列表观感不像成品**：勾选框原来是系统原生控件（灰粗边、随平台而变），行距比同文档的普通列表更松，空任务项只剩一个孤零零的框、既看不出可输入也没有提示。现在勾选框改为自绘（1.05em 见方、0.3em 圆角、1.5px 描边，未勾选描边取 `--note-secondary` 的 55% 混色，悬停转强调色，勾选后填强调色并用 `--note-bg` 画对勾——8 套阅读主题下自动保持对比）；任务项行距与普通列表对齐，嵌套任务列表缩进也对齐嵌套无序列表；空任务项显示占位文案「待办事项」（只在编辑器里出现，不写入文档、导出与预览不受影响）。
- **打开含列表的旧 `.ainote` 会白屏**（既有缺陷，2026-09-26 复核发现）：文档里的列表若缺 `tight` 属性（旧版本写入、手改或外部转换而来），加载时会被规范化成与文件内容不同的 JSON，`useRichTextEditor` 的同步 effect 便会调用 `setContent`；而 TipTap 的实例销毁走 `setTimeout`（`scheduleDestroy`），被销毁的实例仍可能出现在这一轮 effect 的闭包里，其 `commandManager` 已置空，于是抛 `Cannot read properties of null (reading 'commands')`，整页只剩余错误边界。现在 effect 先判 `editor.isDestroyed`，正常保存过的笔记（含 `tight` 属性）行为不变。
- **富文本任务列表的勾选框另起一行、勾选后没有删除线**：编辑器里的任务项由 `TaskItem` 的 NodeView 渲染，`li` 上只有 `data-checked` 而没有 `data-type`，而样式选择器写的是 `li[data-type="taskItem"]`，导致整套任务列表样式（勾选框与文字同排、勾选态删除线）都没命中；勾选态用的 `.is-checked` 更是从未渲染过的 class。现统一按「`taskList` 的直系子项 + `data-checked`」选择，并补上嵌套任务列表缩进。

### 测试

- 新增 Rust 用例：真实仓库下的丢弃语义（修改恢复 HEAD 内容、工作区删除的文件找回、新增文件删除、只丢弃选中路径、二进制与隐藏路径按字节还原、仅 stage 未提交的新增文件同时从 index 移除、unborn HEAD 视为新增、缺失文件幂等），Service 层（合并中拒绝 `SYNC_4006`、非 dirty 路径进 `skipped` 且不触达仓储层、去重排序、空输入无副作用）与前端用例（勾选 / 全选 / 二次确认门禁、只提交选中路径、丢弃前先落盘草稿、失败也失效读取面、当前笔记被删除时回到列表、`useNoteReload` 强制重载通道在有脏草稿时仍应用）。端到端新增 `e2e/discard-flow.spec.ts`（桌面与 390px 窄屏各一条，断言 IPC 参数与丢弃后列表清空），并同步更新导航轨间距用例以覆盖新入口。
- 新增格式刷用例：格式采集（行内 mark、字符样式档位、光标处格式、链接与双链不入白名单、段落类型）、格式套用（替换而非叠加、保留目标链接、标题与正文互刷）与待刷态 Hook 用例（选区变化自动套用、拖拽去抖只刷一次、空选区保持待刷、再次单击取消、退出后不再监听选区）。
- 新增清除格式用例：真实编辑器里把 H2 + 高亮 + 加粗的选区刷回「正文 + 无样式」（工具栏与右键菜单共用同一条命令）。
- 新增跨渲染面 e2e（桌面 + 移动视口）：软渲染 / 只读预览 / 富文本编辑器的勾选框 computed style 按字号归一化后逐项相等、预览任务项不再有列表圆点；软渲染 widget 与预览 input 的单测各自断言挂上了共用 class。
- 新增任务列表用例：`- [ ]` / `- [x]` 与嵌套列表的 Markdown 往返、勾选写回 JSON 且 DOM 同步 `data-checked`、静态 HTML 保留 `data-type`。
- 新增 Playwright 用例（桌面与移动视口各跑一遍）：空任务项整行可点（点复选框右侧即可落光标输入）、切换为任务列表后勾选框与文字同排、勾选落盘 `checked`；格式刷把高亮刷到另一段；清除格式去掉高亮与加粗；缺 `tight` 属性的列表文档打开不白屏（去掉守卫即失败，已验证）。
- 通过前端构建、全量前端测试（221 文件 1350 用例 / 1 skipped）、Lint、Rust 单元测试（449 passed / 7 ignored）与 Playwright 端到端（129 条）。

## v0.55.5 — 2026-09-26（修复：软渲染双击选行）

### 修复

- 修复 Markdown 软渲染模式下双击某一行时选区一直延伸到下一行行首的问题：整行选区不再包含行尾换行，高亮不会被换行的 DOM 节点带到下一行行首。
- 软渲染下双击（含更快的连击）现在明确为「选中当前行」，按住并拖拽可按整行跨行扩展；单击定位、拖拽选区与源码模式行为不变。

### 测试

- 新增软渲染整行选区单测，以及桌面 / 390px 移动窄屏双击选行的 E2E 回归（补丁前失败）。
- 通过前端构建、全量前端测试与 Lint。

## v0.55.4 — 2026-09-25（修复：检查更新跟随系统代理）

### 修复

- 桌面端更新检查（tauri-plugin-updater / reqwest）现在遵循系统代理设置（Windows 读取注册表 Internet Settings，macOS 读取系统网络配置），不再强制直连 GitHub。修复国内等网络环境下直连被干扰导致「检查更新失败」的问题；未设置系统代理时行为不变。

## v0.55.3 — 2026-09-25（修复：Windows 启动命令行窗口）

### 修复

- 修复 Windows 安装包启动时自动弹出命令行窗口的问题：Release 构建以 GUI 子系统运行，不再附带控制台；debug 开发模式保留控制台便于查看日志。

## v0.55.2 — 2026-09-25（修复：输入框双边框）

### 修复

- 移除文本输入框、文本域与下拉框聚焦时叠加的全局外描边，避免输入框出现双边框。
- 统一容器型搜索框与普通输入框的聚焦边框表现。
- 修复 Markdown 软渲染链接菜单读取剪贴板触发 `Paste` 的问题，改为与富文本一致的链接编辑浮层。
- 将输入控件单层边框约束写入项目编码规范。

## v0.55.1 — 2026-09-24（优化：链接添加与阅读交互）

### 优化

- **统一链接编辑浮层**：富文本与 Markdown 工具栏 / 快捷键使用更完整的链接输入体验，支持自动聚焦、裸域名自动补全、地址校验、Enter 确认、取消、Esc 与点击外部关闭，以及移除链接。
- **预览与 Markdown 软渲染链接操作**：普通点击链接显示轻量操作浮层，可复制、编辑或访问；软渲染保留 Cmd/Ctrl 点击直接访问，双链仍按原有方式打开笔记。
- **链接平台能力收敛**：HTTP/HTTPS 外链继续统一交给系统浏览器，增加链接 URL 规范化与展示处理的单元测试，覆盖桌面与移动端共享编辑链路。

### 测试

- 新增链接浮层、URL 规范化与软渲染链接点击回归测试。
- 通过前端构建、全量前端测试与 Lint。

## v0.55.0 — 2026-09-24（新增：富文本字符级样式 · 字体 / 字号 / 颜色 / 高亮；优化：查找替换面板与多行粘贴缩进）

### 新增

- **富文本笔记支持字体、字号、颜色与高亮**：工具栏新增「Aa」按钮，一个面板同屏四组样式，选区气泡菜单另提供高亮与颜色两个高频动作。字体 3 档（无衬线 / 衬线 / 等宽）、字号 4 档（小 / 正文 / 大 / 特大）、文字色 5 档（强调 / 成功 / 警告 / 危险 / 次要）、高亮 5 档（黄 / 绿 / 蓝 / 粉 / 灰）。字号是相对倍率，因此「设置 → 排版偏好」里调正文字号时这些文字会一起跟随；重复点击同一档位即取消，与加粗等行内格式的语义一致。
- **样式随笔记走、按主题渲染**：样式以枚举 mark 存进 `.ainote`（随 Git 版本化），渲染只输出 class，色值由当前阅读主题的语义 token 按固定比例派生，因此 8 套主题（含 4 套暗色）下文字与高亮都满足 WCAG AA 对比度，打印 / PDF 也有独立的浅色基线。

### 优化

- **查找替换面板中文化与排版收口**：`Cmd/Ctrl+F` 面板此前沿用 CodeMirror 内建英文与紧凑排版，按钮在分栏与窄屏下被压扁。现在面板改为可换行工具条（输入框自适应宽度、关闭按钮独立定位、复选框与标签对齐），并按界面语言显示——中文界面覆盖面板按钮、跳转行对话框与屏幕阅读器播报共 27 条文案，英文界面保持原文案。
- **多行粘贴保持缩进**：在列表项内粘贴多行文本时，第二行起会掉出列表容器（`- alpha` / `beta`），引用内同样脱离引用块。现在按光标前容器计算前缀：列表补与内容起点等宽的空格（`- `→2 空格、`1. `→3 空格、`- [ ] `→6 空格，嵌套列表保留原缩进），引用补 `>`，引用内嵌列表同时保留两层；空行不补前缀，普通段落与缩进代码块不受影响。

### 测试

- 新增纯函数用例（容器前缀推导、空行、CRLF 归一化、替换选区起点、非容器行不补前缀）。
- 新增集成用例：挂真实 `EditorView` 跑 Hook 产出的扩展，断言列表 / 嵌套列表 / 任务列表 / 引用 / 普通段落 / 单行的粘贴结果，以及中英文界面下的短语解析与 `$` 占位符替换。
- 新增 Playwright 用例：桌面与移动视口各跑一次「面板中文标签 + Escape 关闭」「查找并全部替换写回编辑器」「列表 / 引用 / 普通段落三类粘贴落盘内容」。

### 说明与取舍

- **刻意不提供任意颜色 / 任意字号 / 任意字体名**：生产壳的 `style-src` 带 nonce，行内 `style` 属性会被 CSP 拦截（Playwright 双引擎实测确认），自由取值还会同时击穿 8 套主题的对比度、Markdown 导出与打印四条约束。方案与实测记录见 `docs/RICHTEXT_FORMATTING_EVAL.md`，实施细节见 `docs/RICHTEXT_FORMATTING_PLAN.md`。
- **四项字符样式均为富文本专属**：`.ainote → .md` 转换与导出会丢失这些样式，转换对话框已新增「内联样式」损失项显式提示。高亮原计划在 M2 通过 `==高亮==` 与 Markdown 双向互通，经复核**暂缓**（`==` 与程序员笔记的 `a == b` 日常写法歧义面大、预览侧需新建与软渲染对齐的排除机制、路线图 M2 交付范围不含此项）；重启条件与缩范围方案见 `docs/RICHTEXT_FORMATTING_PLAN.md` §4.1。
- **外部粘贴不会污染格式**：样式只按自有 class 解析，从 Word / 网页粘贴带 `style` 的内容不会自动变成 AINote 的字符样式。

### 修复

- **加字符样式后 `[[双链]]` 与 `#标签` 会被转义**：Markdown 序列化只按 mark 集合中 rank 最大的 mark 决定是否转义文本，新样式 mark 若排在双链 / 标签之后，会把 `[[项目计划]]` 写成 `\[\[项目计划\]\]`，导致 Markdown 往返与标签 / 双链索引失配。现在字符样式 mark 的 priority 固定高于双链与标签，并新增回归护栏用例。
- **Android 应用内更新点「取消下载」会卡在下载中**：取消此前只把取消标志发给 Rust，界面要等 `download_update` 返回才回到「有新版本」，而后端只在分片读循环里检查该标志——请求正卡在不可中断的连接 / 读取里时（弱网、CDN 不通），弹窗会一直停在「正在下载」，再点也没有反应；即便刚好读完最后一片，取消后仍会继续校验并落地。现在前端点取消即回「有新版本」并通知后端（按下载代际丢弃迟到结果，不再调起安装器），后端在发请求前、响应后、取校验和 / 算摘要 / 重命名前逐点确认取消；同时 `UpdateDownloadState::acquire` 放行已被取消的旧任务、临时文件名带任务序号，取消后可以立刻重下，旧任务卡在阻塞调用里也不会占着槽位或删掉新任务正在写的临时文件。

### 测试

- 新增纯函数用例（档位白名单、class 映射、非法值与默认档兜底）、命令与渲染用例（四组样式设置 / 取消 / 覆盖、撤销重做、只出 class 不出 style 的 CSP 护栏、外部 `span[style]` 与非法 class 不进入文档、与双链 / 标签 / 表格共存、旧笔记序列化零变化）、导出用例（颜色 / 字号 / 字体在 Markdown 中被剥离且不残留 HTML）、转换损失用例。
- 新增调色板对比度护栏：解析 `markdown-themes.css` 与 `tokens.css` 的真实取值，按 CSS 中声明的同一套 token 与比例复算，断言 8 套主题 × 5 档共 80 组均 ≥4.5:1，并校验样式表声明与推导一致。
- 新增 Playwright 用例：桌面与移动视口各跑一遍「设高亮 + 颜色 → 落盘 JSON 带枚举 mark 且不含行内 style」与「再次点击取消」，另覆盖气泡菜单高亮入口。
- 新增纯函数与集成用例（多行粘贴容器前缀推导、空行、CRLF 归一化、替换选区起点；挂真实 `EditorView` 断言列表 / 嵌套列表 / 任务列表 / 引用 / 普通段落 / 单行的粘贴结果，以及中英文界面下的短语解析与 `$` 占位符替换）。
- 新增 Playwright 用例：桌面与移动视口各跑一次「面板中文标签 + Escape 关闭」「查找并全部替换写回编辑器」「列表 / 引用 / 普通段落三类粘贴落盘内容」。
- 通过前端构建、全量前端测试（212 文件 1296 用例）、Lint 与 Playwright 端到端（108 条）。

## v0.54.0 — 2026-09-24（新增：标题级别开放到 H1–H6；修复：富文本编辑菜单悬停提示）

### 优化

- **标题级别从 H1–H3 开放到 H1–H6**：Markdown 工具栏的标题下拉、富文本工具栏的段落类型选择器与斜杠命令现在都提供 H1–H6，与一直是 H1–H6 的预览渲染、软渲染和左侧大纲对齐。此前从外部导入或粘贴进来的 `####` 到 `######` 只在预览与大纲里可见，编辑器里既无法主动设置，也无法把光标所在的 H4–H6 改成别的级别——富文本笔记同样如此，段落选择器只有一/二/三级标题三项。现在 Markdown 与富文本两条链路一起开放，`.md ⇄ .ainote` 互转的层级语义保持一致；富文本气泡菜单仍保留 H1–H3，避免选区浮层在移动端过宽。PDF 导出的标题分页保护同步覆盖 H4–H6。
- **大纲缩进在 H4 封顶**：左侧大纲此前按 `(级别-1) × 12px` 逐级缩进，H6 要缩 60px，窄侧栏下标题只剩零星几个字。现在 H1–H4 照旧递增，H5/H6 与 H4 同缩进。

### 修复

- **光标位于 H4–H6 时工具栏误显示「正文」**：Markdown 编辑器的激活格式判定只映射了 `ATXHeading1`–`ATXHeading3`，光标停在 `####` 及更深的标题上时工具栏会退回「正文」；此时点「正文」会把标题静默降级成普通段落。现在 H4–H6 同样参与判定，工具栏回显与光标实际级别一致。
- **块边界（行首 / 行尾）的格式高亮全部丢失**：语法节点按位置解析时，行首与行尾落在块节点的开闭边界上，会一路回落到文档根节点，于是工具栏在光标最常见的这两个位置丢掉全部格式——标题显示「正文」，列表、引用、任务列表同样不高亮；点「正文」还会把标题静默降级。现在边界按「行尾向前归属上一块、行首向后归属下一块」解析，空行与纯正文段落仍保持无格式，不会误继承相邻块。
- **改标题级别后光标掉到行首、格式回显要再点一下才刷新**：光标停在 `#` 标记内（软渲染下标记淡显但仍可点）时，替换标记范围会把光标映射到变更起点即行首，而行首不在标题节点里，工具于是仍显示旧级别。现在改完级别光标落在新标记之后的标题文字起点，回显立即正确，`H1 → H6` 与「降级回正文」都不再需要补点一次。
- **行内格式在标记边界会插入空标记对**：加粗等行内格式的「高亮即取消」判定同样受上述边界解析影响——光标贴在 `**` 标记上时按钮不高亮，按下却在旁边插入一对 `****` 残渣。现在高亮与按钮语义在边界处一致（高亮时按下即取消），并修掉了取消格式时游标可能越过文本末尾而报错的问题。
- **富文本编辑菜单悬停补全文字提示**：富文本笔记格式工具栏的容器带横向滚动 `overflow-x-auto`，按 CSS 规范纵向溢出会随之计算为 `auto`，把绝对定位的悬停气泡裁掉，于是加粗、标题、撤销/重做、链接、图片、主题等按钮都没有悬停提示；Markdown 工具栏没有该滚动容器所以正常。现在富文本工具栏的提示统一改为 portal 到 body 的 fixed 定位，逃出滚动容器的裁剪，与既有下拉、链接浮层同一套处理。

### 测试

- 新增 `HeadingDropdown` 组件用例（正文回显、H4–H6 回显、七个级别选项与选中回调）、`setHeading` 的 H4–H6 设置与降级用例、`getActiveFormats` 的 H4–H6 判定用例、`HEADING_COMMANDS` 的六级激活与选中回显用例、`outlineIndent` 的封顶用例；斜杠命令用例同步到六个标题级别。
- 新增边界回归用例：标题/列表/引用的行首与行尾仍判定为对应格式，空行与纯正文段落不误继承相邻块；改级别后光标落在标题文字起点；遍历加粗行内各光标位置断言「高亮即取消」不产生空标记对。
- 新增 `e2e/heading-levels.spec.ts`：桌面与移动视口各跑一遍 Markdown 与富文本，覆盖 H4 回显、下拉七项、改为 H6 后落盘内容（`###### 四级标题` / `"level":6`）。
- 通过前端构建、全量前端测试（205 文件 1236 用例）、Lint 与 Playwright 端到端（93 条）。

## v0.53.1 — 2026-09-24（优化：加密笔记空闲自动锁定默认改为「从不」并移除短档位）

### 优化

- **加密笔记空闲自动锁定默认「从不」**：此前默认 5 分钟，离开电脑一会儿回来就要重新输入一次仓库口令，日常使用被反复解锁切碎。现在解锁一次即保持到应用退出，不再自动锁定。需要「离开即保护」的用户可在设置 → 加密笔记 → 自动锁定中显式选择 1 / 5 / 15 / 30 分钟；已显式选过时长的偏好保持不变，从未设置过的用户直接受益于新默认值。应用重启后仍需解锁，此时可用「设备级快速解锁」以 Touch ID / Face ID / 指纹或设备密码免输入口令。
- **自动锁定档位从 30 分钟起**：移除 1 / 5 / 15 分钟三个短档位（低于「离开电脑」的实际尺度，选它们等于把解锁界面挂在手边），改为 30 分钟 / 1 小时 / 2 小时三档。之前显式选过 1 / 5 / 15 分钟的偏好就近落到 30 分钟，不会静默变成「从不」而失去保护。

### 测试

- 新增默认值与档位用例：默认常量、未设置过的 localStorage 与非法值一律解析为「从不」；已移除的 1 / 5 / 15 分钟解析为 30 分钟；设置项在默认态高亮「从不」且不再渲染短档位按钮。

## v0.53.0 — 2026-09-20（新增：截止日期跨年显示年份、详情与全屏编辑面显示创建时间）

### 新增

- **截止日期跨年自动补年份**：任务行徽标、日期 chip 与提醒通知统一为「今天 / 明天 / MM-DD」的同年展示；跨年日期自动落到 `YYYY-MM-DD`，元旦后不再出现 `01-15` 这种看不出是哪年的歧义，跨年逾期一眼可见是「去年欠的」。展示规则收敛到单一纯函数，桌面与移动端、通知与面板口径一致。
- **详情与全屏编辑面显示创建时间**：桌面主区详情与移动全屏编辑面的元数据行左侧新增弱化小字「创建于 09-20」，同一份规则跨年补年份。任务列表行仍只显示截止时间，创建时间不抢「现在该做什么」的决策信号；新建弹窗与行内编辑器不受影响。

### 测试

- 新增 `dateLabel` 单元测试（同年 / 跨年 / 跨年边界 / 带时刻输入 / 非法时间），并为 `dueDateLabel`、提醒文案、任务行徽标补跨年用例。
- 通过前端构建、全量前端测试（203 文件 1215 用例）、Lint、Rust 单元测试（430 passed / 7 ignored）、发布前故障恢复演练（7 条 drill 全部通过）与 Playwright 端到端（89 条）。

## v0.52.1 — 2026-09-20（修复：.ainote/todos.json 冲突无法保存合并）

### 修复

- **三栏合并对仓库内部文件报 `invalid path`**：单文件冲突解决（「保存合并」/ 保留本地 / 保留远端）复用了笔记路径规则 `validate_rel_path`，而那条规则按设计拒绝一切以 `.` 开头的路径段（笔记不许落在 `.trash/`、`.ainote/`、`.git/` 里）。待办看板自己就是 `.ainote/todos.json` —— 随仓库同步、也会冲突，于是用户点「保存合并」只会拿到 `invalid path: .ainote/todos.json`，同一份冲突反复点反复报错，没有任何办法把它解决掉。现在改为「目标必须正是当前处于冲突中的文件」：冲突清单来自 git index，天然不含绝对路径与 `..`，既放行了仓库内部受管文件，又比原来的词法规则更严——直接 invoke 命令往 `.git/` 或未冲突的文件里写内容一律被拒。批量「保留本地 / 保留远端」本来就不做路径校验，不受影响。

### 测试

- Rust 新增两条：`.ainote/todos.json` 冲突可正常解决并落盘；`.git/config`、未冲突文件、`../escape.md`、空串一律 `InvalidPath`。
- Playwright 把「冲突态自带解决入口」延伸到完整的「保存合并 → 面板收尾关闭」流程。
- 通过前端构建、全量前端测试（202 文件 1205 用例）、Lint、Rust 单元测试（430 passed / 7 ignored）、Playwright 端到端（89 条）。

## v0.52.0 — 2026-09-20（新增：待办编辑重做；修复：无改动写盘与冲突死胡同）

### 新增

- **移动端待办编辑改用独立工作面**：点任务行进入全屏编辑面，与「新建任务」同构——顶部返回、内容区可滚动、底部固定操作条（保存状态 / 删除 / 完成）。键盘避让吃移动壳的 `--kb-inset`，系统返回键收起编辑面而不是退出应用，打开时也不再抢先把键盘弹出来；列表始终保持列表形态，不再被就地展开的编辑器顶走。
- **保存结果看得见**：标题与详情 1.5s 防抖自动落盘，元数据 chips 仍即改即存；收起、失焦与卸载前补交最后一份草稿，保存失败留在编辑器内不丢改动并给出重试。卡片底部状态区常驻「未保存 / 保存中 / 已保存 / 保存失败（可重试）」，口径与笔记工具栏一致，因此不引入「保存」按钮。服务端版本推进时（同步拉到远端改动、提醒卡片改了这条任务）本地无改动则整份采纳，正在编辑则只推进基准、保留草稿。
- **删除任务需二次确认**：沿用统一确认框，确认按钮改用危险色，与文件树删除口径一致。

### 优化

- **列表只显示截止时间**：任务行不再显示创建时间——它对「现在该做什么」没有决策价值，摆在列表里只会把截止时间挤掉。截止徽标成为行内唯一的时间信号（今天 / 明天 / MM-DD，有时刻则追加 HH:mm，逾期标红），没有截止时间就整行不出现时间，第二行留给详情说明。
- **日期 chip 改称「截止日期」**：此前未设置时日期 chip 叫「截止时间」、时刻 chip 叫「时间」，读起来像同一件事说了两遍。两个控件仍然分开设置（只选日期 = 当天结束前，加了时刻才按具体时刻判逾期），只是标签改准；移动端原生日期 chip 走同一份文案。

### 修复

- **打开详情看一眼就会写盘**：详情面板「失焦即保存」会原样回传整份草稿，后端又无条件刷新 `updated_at`，于是 `todos.json` 凭空产生一次真实的工作区变更，状态显示「有待保存变更」，多端同步时表现成与手机端毫无意义的合并冲突。现在前端提交前先比对内容，后端 `update_task` 也改为内容一致时不落盘、不刷新时间戳。
- **冲突失败后没有任何解决入口**：拉取冲突把仓库留在「合并进行中」，但 `resolveConflicts` 被映射成「无动作」，同步失败横幅只给「重试同步」（对冲突重试只会原样再失败），失败后又不重取同步状态，导航轨胶囊停在旧状态——用户被告知「请先解决冲突」却找不到入口。现在冲突失败不再给重试，失败横幅与状态胶囊都能直接打开「解决同步冲突」面板（开关收敛到全局 UI store）。

### 文档

- 同步 PRD（P1-16）与 ARCHITECTURE 的待办编辑形态、保存口径、无改动不写盘与冲突入口说明。

### 测试

- 通过前端构建、全量前端测试（202 文件 1205 用例）、Lint、Rust 单元测试（428 passed / 7 ignored）、Playwright 端到端（89 条，含新增的「打开详情看完就返回不写盘」「冲突态自带解决入口」与移动端全屏编辑面用例）。

## v0.51.2 — 2026-09-20（修复：Android 设备解锁真正可用；iOS 补 Face ID 用途声明）

### 修复

- **Android 端设备级快速解锁完全没有入口（0.51.1 仍未修好）**：JNI 在 attach 上来的原生线程里用**系统 ClassLoader** 查找类，看不到应用自己的类，按类名调用一律抛 `ClassNotFoundException: Didn't find class "dev.ainote.app.QuickUnlock"`，能力探测被吞成「本机不支持」，前端据此隐藏入口且没有任何提示。现统一改为经 Application Context 的 `ClassLoader.loadClass()` 解析应用类；同一处隐患也波及 `ApkInstaller`（应用内更新安装 / 打开外部链接），一并修掉。
- **入口不再「凭空消失」**：只要有密钥库，设置页就恒定显示「设备级快速解锁」区块 —— 已解锁可开关、已锁定提示「先用仓库口令解锁，随后即可在此开启」并禁用按钮、平台真不支持时写明原因（未设锁屏 / 无可用生物识别 / 系统版本过低 / 探测失败）；桌面 Windows・Linux 不产生噪音。Android 10 起允许设备密码兜底，探测不再强制要求录入指纹（原先会误判为不支持）。
- **iOS Face ID 机型会闪退**：构建产物的 Info.plist 缺少 `NSFaceIDUsageDescription`，而 LAContext 的生物识别策略属于隐私敏感能力，缺失该说明会被系统直接终止进程。已补上用途说明（`project.yml` 与生成的 Info.plist 同步）。
- **探测失败不再静默**：能力探测协议化为 `ok:<kind>` / `unsupported:<原因码>`，失败写 `ainote::vault` 的 warn 日志；移动端启动时打一条 `设备级快速解锁能力探测: supported=… kind=… reason=…`，线上定位不必靠猜。

### 测试

- **Android 真机运行时验证**（OPPO PGJM10 / Android 14）：入口出现、指纹解锁可用；已设锁屏 → `supported=true kind=Biometric`，清除锁屏 → `supported=false reason=NoDeviceLock`。
- **iOS 模拟器运行时验证**（iPhone 17 / iOS 26.2）：应用正常启动，探测 `supported=true kind=DeviceCredential`；构建产物 Info.plist 已含 Face ID 用途声明。
- 通过前端构建、全量前端测试（1176 用例）、Lint、Rust 单元测试（426 passed / 7 ignored）、Playwright 端到端（84 条）、Android release 构建（APK / AAB，反汇编 dex 确认 JNI 方法保留为 static）与桌面 release 编译。

## v0.51.1 — 2026-09-20（修复：Android 设备级快速解锁入口不可见）

### 修复

- **Android 完全没有设备解锁入口**：release 混淆（R8）看不到 Rust 侧按字符串名发起的 JNI 调用，把 Kotlin `QuickUnlock` 的方法表整体裁掉；同时这些方法未加 `@JvmStatic`（Kotlin `object` 默认生成实例方法），导致设备认证能力探测每次抛 `NoSuchMethodError`、被静默降级为「本机不支持」，前端据此按设计隐藏入口 —— 所以既没有入口也没有报错。现已补上 JNI 契约的 keep 规则与 `@JvmStatic`，并用反汇编 `classes.dex` 固化验证（`isSupported` / `kind` / `store` / `read` / `remove` 均保留为 `PUBLIC STATIC FINAL`）。
- **能力探测失败不再静默**：探测异常写 warn 日志，可在 logcat 与诊断包中看到原因，不再只表现为「入口消失」。
- **Android 9 权限补齐**：`FingerprintManager.hasEnrolledFingerprints()` 仍要求 `USE_FINGERPRINT`，已在清单中补上。

### 测试

- 通过前端构建、全量前端测试（1171 用例）、Lint、Rust 单元测试（425 passed / 7 ignored）、Android release 构建（APK / AAB，含 dex 反汇编核对）与桌面 release 编译。

## v0.51.0 — 2026-09-20（优化：设备级快速解锁免点即弹，失败后直入口令）

### 优化

- **解锁界面出现即自动触发设备认证**：开启快速解锁后，打开加密笔记、点解锁入口或空闲自动锁定后，锁定界面一出现就弹 Touch ID / Face ID / 指纹 / 设备密码，不必先点按钮。闸门规则：用户主动「立即锁定」时抑制自动触发（避免刚锁上就被弹窗解开）、用户取消认证后本次锁定周期内不再重复弹窗、多个解锁界面同时挂载只弹一次。
- **设备认证失败后的口令兜底更明确**：认证失败（指纹被锁定、未录入、条目失效）时焦点自动移进仓库口令输入框，错误文案改为「……请在下方输入仓库口令解锁」，设备按钮下常驻「设备认证不通过时，可直接在下方输入仓库口令解锁」；用户取消设备认证保持静默。
- **系统弹窗自身的兜底**：macOS 用登录密码、iOS 用设备密码、Android 10+ 允许设备凭证，弹窗内即可切换；Android 9 的平台 BiometricPrompt 只支持生物识别，此时唯一兜底是应用内的仓库口令（界面与文档均已写明）。

### 文档

- `docs/QUICK_UNLOCK_PLAN.md` §5 补齐自动触发闸门规则、系统弹窗兜底矩阵与失败自动聚焦口令入口的行为说明。

### 测试

- 通过前端构建、全量前端测试（199 文件 1171 用例）、Lint、Rust 单元测试（425 passed / 7 ignored）、Playwright 端到端（84 条，含新增「点开加密笔记时自动弹设备认证，无需先点按钮」与「设备认证失败后口令入口仍在且自动聚焦」）。

## v0.50.0 — 2026-09-20（新增：设备级快速解锁 macOS / iOS / Android）

### 新增

- **设备级快速解锁（P0，默认关闭）**：加密笔记解锁后可在「设置 → 加密笔记」开启，之后用 Touch ID / Face ID / 指纹 / 设备密码免口令解锁。锁定态的解锁卡片、设置页与全局解锁弹层都把设备解锁放在口令之前，口令输入始终保留为兜底，关闭开关立即回到「每次输入口令」。
- **三端平台实现**：macOS 用登录钥匙串条目 + `LAContext` 设备认证（未签名构建无法使用带访问控制的条目，代码已按签名落地后自动升级预留）；iOS 用 Keychain 访问控制（`userPresence` + 设备密码保护、条目不可导出）；Android 用 Keystore 用户认证密钥 + 系统 `BiometricPrompt`（Android 9 起，Android 11 起同时允许设备密码）。Windows / Linux 不出现入口。
- **只在本机**：密钥条目与设备标记都不进仓库、不随 Git 同步、不进诊断包；条目绑定仓库密钥指纹，改口令或重建密钥库后自动失效并清理；用户在系统弹窗点「取消」不报错，指纹变更等失效场景降级为口令并提示重新开启。

### 文档

- 新增《设备级快速解锁方案》（平台强度差异、macOS 未签名构建的实测证据、降级与边界行为、验证记录），并同步 PRD（P0-7）、ROADMAP、ARCHITECTURE §5、PRIVACY、加密笔记方案决策 ⑤ 与 AGENTS 安全红线。

### 测试

- 通过前端构建、全量前端测试（198 文件 1164 用例）、Lint、Rust 单元测试（432 用例，7 个需人工执行的用例默认 ignore）、Playwright 端到端（83 条）、Android release 构建（APK / AAB）与桌面 release 编译。

## v0.49.0 — 2026-09-19（修复：全仓审查十大严重问题与 27 项中等问题）

### 修复（安全与数据安全）

- **符号链接穿越**：笔记读写/移动/回收站恢复校验真实路径不越出仓库，遍历不再跟随符号链接，杜绝克隆恶意仓库读取本地任意文件（含经 AI 问答外泄）与无限递归崩溃。
- **加密笔记防明文降级**：批量冲突解决（保留本地/远端）任一侧为加密信封而选中侧为明文时整批拒绝，防止加密内容以明文进入远端历史。
- **删除文件夹不再丢附件**：目录内含图片等非笔记文件时拒绝删除并列出文件名，不再物理删除；回收站条目 id 加随机分量，同秒同路径二次删除不再互相覆盖。
- **凭证文件权限**：Token/Key 落盘创建即 0600，消除短暂 0644 可读窗口。

### 修复（编辑器与同步可靠性）

- **自动保存停摆**：连续输入期间保存完成后会重新调度下一轮防抖，修复长时间编辑无自动保存的丢稿窗口。
- **移动/重命名分叉**：移动或重命名当前笔记前先落盘草稿，不再把草稿写回旧路径复活已移走的文件。
- **同步/恢复覆盖草稿**：同步、冲突解决、历史与 Git 图谱恢复统一先落盘草稿、刷新全部工作区缓存；当前笔记无未保存内容时编辑器自动重载，有未保存内容时保留草稿。
- **Git 写操作互斥**：同步进行中手动提交/推送/解决冲突收到明确「进行中」提示，不再偶发假错误；更新下载与备份任务防止并发互相破坏。
- **关闭确认可重试**：关窗确认失败后不再卡死只能强杀进程。

### 修复（体验与一致性）

- **中文输入法**：全仓 14 处回车提交补上组合期守卫，拼音选词不再误提交任务/标签/表单。
- **iOS 更新入口**：不再误入桌面更新通道，展示 App Store 引导；APK 缺校验文件时降级跳转下载页。
- **标签边界**：`#worklog` 不再遮蔽 `#work`，`##tag` 与代码块内 `#tag` 不再被误删。
- 任务失败不再弹两次提示；切仓库后仓库大小立即刷新；冲突页签高亮、合并残留、同步文案等十余处一致性修复。

### 测试

- 通过前端构建、全量前端测试（194 文件 1150 用例）、Lint、Rust 单元测试（399 用例）与 Playwright 端到端（82 条）发布门禁。

## v0.48.0 — 2026-09-17（新增：加密笔记右键菜单操作）

### 新增

- **列表与详情右键菜单支持加密笔记**：文件树、Markdown 编辑区、Markdown 预览区与富文本编辑区均可直接加密或解密当前笔记。
- **锁定时就地解锁**：仓库处于锁定状态时，点击加密或解密会直接弹出口令输入框；解锁成功后自动继续执行原操作。

### 测试

- 通过前端构建、全量前端测试、Lint 与 Rust 单元测试发布门禁。

## v0.47.0 — 2026-09-17（新增：加密笔记就地解锁与可配置空闲自动锁定）

### 新增

- **加密笔记就地解锁**：打开锁定笔记时直接在编辑区输入仓库口令解锁，解锁成功后自动加载正文，不再跳转「设置 → 加密笔记」；保留「在设置中管理」次级入口。
- **全局解锁入口**：新增全局解锁弹层（解锁成功自动关闭）；桌面导航轨与移动端头部常驻加密状态入口——已解锁可一键锁定、已锁定点开解锁；`Cmd+K` 命令面板按状态提供「解锁加密笔记 / 锁定加密笔记」命令。
- **可配置空闲自动锁定**：设置 → 加密笔记新增「自动锁定」（从不 / 1 / 5 / 15 / 30 分钟，默认 5 分钟）；空闲超时自动锁定，窗口隐藏 / 锁屏 / 睡眠期间按「离开时长」补算，回到前台超过阈值立即锁定；锁定前先保存全部未落盘草稿，失败不锁定并提示。

### 测试

- 新增就地解锁表单、全局解锁弹层、自动锁定计时（超时 / 活动重置 / 可见性补算 / 落盘失败重试）、命令面板 vault 命令与偏好持久化用例。

## v0.46.0 — 2026-09-17（新增：加密笔记在 UI 各处带锁图标）

### 新增

- **加密笔记统一带锁图标**：目录树（含目录内搜索）、最近笔记、收藏、标签索引与命令面板搜索结果中，加密笔记在标题旁展示小锁图标，鼠标悬浮提示「已加密」，与普通笔记一眼区分；选中态下锁图标随主题高亮。锁定仓库时同样按信封首行识别（不解密正文），解锁后图标不变。
- **目录树加密态即时刷新**：单篇「加密 / 解密」开关成功后主动重取目录树，锁图标不再依赖手动刷新。

### 测试

- 新增目录树、目录搜索、最近、标签索引、命令面板的锁徽标渲染断言。
- 新增 Rust 侧「解锁态加密笔记搜索结果带加密标记」与「目录树信封文件标记为加密」用例。

## v0.45.0 — 2026-09-17（修复：待办详情切换串号与同步后待办刷新）

### 新增

- **待办任务行显示创建时间**：任务行标题下方按系统语言展示本地创建时刻（`M/D HH:mm`），鼠标悬停可查看完整时间戳；与描述同行展示，移动端同样生效。

### 修复

- **切换任务详情不再串号**：桌面工作区连续点开两条不同任务时，右侧详情此前残留上一条任务的编辑草稿，保存会把旧数据写进新任务、导致两条任务变成一样；现按「任务 + 更新时间」强制重置详情面板，点击任意任务即显示该任务最新数据。
- **同步后待办看板主动刷新**：一键同步、冲突解决、推送与启动同步之前只刷新笔记与文件树，未重取待办看板，拉取到远端 `todos.json` 改动后界面仍显示旧任务；现同步成功即重取待办，桌面与移动端同步生效。

### 测试

- 新增工作区详情切换组件回归测试（点开任务 A 再点任务 B，详情立即切换为 B 的数据）。
- 新增同步后待办重取查询测试（一键同步成功后 `task_board` 重新拉取）。
- 新增创建时间格式化与任务行展示断言。

## v0.44.0 — 2026-09-17（修复：移动端冲突解决与设置页头部）

### 修复

- **移动端冲突面板不再「点了没反应」**：单文件「保留本地 / 保留远端」改为一步写回该侧原文并解决该文件，不再要求额外点「保存合并」才生效；解决失败或收尾推送失败会在面板内直接回显阶段、原因、建议与重试入口，不再静默。收尾推送改为只触发一次，修掉推送失败后反复自动重发的问题。
- **冲突面板补齐异常状态出口**：冲突文件已清空但仓库仍处于合并态时给出「完成合并并推送」，不再是点不动的空白面板；读取冲突文件失败时给出原因与重试。
- **批量解决后刷新冲突列表**：点「全部保留本地 / 全部使用远端」后不再残留已解决的文件条目。
- **合并结果编辑器与两侧原文统一等宽字体**：修掉 `textarea` 被全局 `font: inherit` 覆盖字体、逐行比对时对不齐的问题。
- **设置页只保留一个退出入口**：头部移除重复的关闭按钮，Esc、系统返回键与「返回工作区」继续覆盖退出。

### 优化

- **移动端冲突面板改为单栏分页签**：手机宽度下不再并排挤三栏，改为「本地 / 合并结果 / 远端」分页签一次一栏 + 底部固定操作条，按钮 44px 触控高度并让出系统导航栏安全区；头部拆成「文件名 / 文件切换 / 批量操作」三行，导出收成图标按钮，长路径不再把其它操作挤出屏幕。桌面保持原有三栏并排布局。

### 注意事项

- **「保留一侧」在桌面端同样变成一步操作**：以前先填充「合并结果」再点保存，现在点「保留本地 / 保留远端」即写回该文件；需要手工合并时仍可点行追加、点「整段追加」把某一侧整体并入「合并结果」后再点「保存合并」。

## v0.43.0 — 2026-09-17（新增：仓库历史重置）

### 新增

- **设置 → 仓库 → 重置为单次提交**：把当前仓库折叠成「当前内容 = 唯一一次提交」——删除本地 `.git` 与全部旧提交后重新初始化，以工作区现状建立唯一一次提交，并强制推送覆盖远端历史。笔记、附件、`.ainote/` 与 `.trash/` 等仓库内数据逐字节保留，尚未提交的本地修改会一并进入这次提交，`.gitignore` 命中的文件依旧不进入提交。
- **更严的确认与前置校验**：必须逐字输入仓库名称才能提交，提交说明可编辑；执行前要求仓库没有未完成的合并、远端没有本地尚未同步的提交，并先探测远端可达性与凭证，避免强推丢掉其它设备刚提交的内容；同步进行中直接拒绝执行。
- **失败即整体回滚**：旧 `.git` 先移出为同级备份，重建与强制推送都成功后才物理删除；任一步失败自动还原，仓库回到操作前状态，中断残留会在下次执行时自愈。

### 修复

- **待办提醒的截止文案改用同一个时刻**：「今天 / 明天」与「后天 / MM-DD」不再各自读取系统时间，跨过午夜或注入固定时刻时文案与分组保持一致。
- **端到端用例与 6 位口令门槛对齐**：加密笔记口令门槛在 v0.42.0 放宽到 6 位后，e2e 仍断言旧文案，已同步。

### 注意事项

- **重置历史不可撤销**：旧版本历史、Diff 与「恢复此版本」只剩唯一一次提交；强制推送只让远端旧提交不可达，托管平台完成服务端 gc 前已知 hash 仍可能被访问；其它设备需删除本地副本重新克隆，否则同步会把旧历史合并回来（详见 `docs/TROUBLESHOOTING.md` §10）。
- **加密笔记的旁路保护随历史失效**：加密笔记依赖「历史里出现过信封」的兜底探测，在历史被清空后不再生效，属预期。

## v0.42.0 — 2026-09-16（优化：加密笔记口令门槛放宽）

### 优化

- **加密笔记口令最小长度放宽为 6 位**：建库与修改口令时，口令最短长度从 12 个字符降到 6 个字符，输入更便捷；纯数字口令、与账号名或仓库名相同的口令仍然会被拒绝。已建库的长口令仓库不受影响，解锁无需任何改动。

## v0.41.0 — 2026-09-16（新增：桌面端主动升级提示）

## v0.41.0 — 2026-09-16（新增：桌面端主动升级提示）

### 新增

- **桌面端主动升级提示**：应用启动后自动检查 GitHub Releases，发现新版本时主动弹出升级提示，不再需要用户手动进入「设置 → 软件更新」。弹窗给出当前版本 → 新版本的对比与发布说明，支持「立即更新 / 稍后再说 / 忽略此版本」——「忽略此版本」按版本持久化不再打扰，「稍后再说」仅本次会话生效；下载过程显示实时进度，安装完成后自动重启。
- **设置页与弹窗共享更新状态**：设置页「软件更新」与升级弹窗共用同一份状态，手动检查、下载进度与安装失败入口保持一致，避免重复请求与状态分叉。

### 测试

- 新增桌面更新 store 单测与升级弹窗组件测试（自动检查触发、稍后再说、忽略持久化、已忽略版本不再弹、下载进度、安装失败重试）。

## v0.40.0 — 2026-09-16（新增：加密笔记 E1-E5）

### 新增

- **加密笔记全链路落地（E1-E5）**：仓库可整体启用加密笔记，正文在 Git 远端不可读——GitHub 网页、第三方 Git 客户端、拿到仓库的协作者都只能看到信封文本，文件名、目录结构与提交元数据保持明文。加密采用「信封加密」：Argon2id 口令派生 + AES-256-SIV 确定性加密正文 + GCM 封装主密钥；相同明文产出相同密文，Git 的增量压缩与行级 diff 依然有效。
- **逐篇开关**：每篇笔记可单独启用/停用加密，明文与加密笔记可在同一仓库共存；加密设置页集中管理口令、逐篇状态与强度校验。
- **会话解锁**：VaultKey 只存活在进程内存，应用退出/重启后必须重新输入口令，桌面端不提供「记住口令」；锁定态下任何命令都读不到明文，锁定后编辑器与阅读视图显示遮罩。
- **加密笔记冲突走「二选一」**：同步冲突时不再进入三栏合并，改为明确选择保留本地或远端版本，杜绝明文静默覆盖密文。

### 取舍与降级（产品决策）

- **加密笔记不提供 AI 能力**：AI 写作、问答与全库检索均不含加密笔记，右键菜单不渲染 AI 项，切换到加密笔记时自动关闭问答面板，Rust 侧二次拦截。
- **加密笔记不提供版本历史**：Diff 与「恢复此版本」对加密笔记整体不可用（`VAULT_9003`），包含删除/重命名后经 Git 历史恢复的旁路。

### 优化

- **vault.json 四步持久化**：写入改为 write → sync → rename → 目录 fsync，并在不支持覆盖的平台退化为 .bak 备份替换，修复 Windows 上修改口令必失败的问题。
- **解锁后编辑器正确重装载**：修复解锁后编辑器空白、输入覆盖原正文的数据丢失路径；加密笔记相关写入路径统一收口到 note_content，读取点（搜索、双链、AI 上下文、标题回退）全部排除信封。

### 测试

- 新增 37 个 Rust 单元测试（含跨模块 drill 演练）与 vault-flow 端到端用例，覆盖逐篇加密、锁定遮罩、解锁重装载、解密恢复明文、加密笔记冲突二选一。

## v0.39.0 — 2026-09-16（新增：待办提醒桌面端提示 + 移动端富通知）

### 新增

- **桌面端待办提醒有提示了**：桌面壳不再依赖系统预约调度（通知插件的 `schedule` 只在移动端生效，之前的桌面「未来提醒」因此形同虚设），改为应用内定时器在提醒时刻发出即时系统通知，并在窗口顶部弹出应用内提醒卡片——卡片给出任务名、截止时间、优先级与说明摘要，可直接「查看任务」（回到待办并定位到该任务）、「标记完成」或「稍后 10 分钟」；窗口没有聚焦时同时弹跳 Dock 图标，避免错过。
- **手机端通知不再是干巴巴一行**：通知标题带任务名（已过截止时刻时改为「已逾期」），正文带截止时间与优先级，任务说明摘要在 Android 展开通知时单独显示（iOS 没有 big text 样式，并入正文第二行），多条同时到期合并成一条摘要并逐条列出，通知同时带上任务 id 便于回到具体任务。应用内提醒卡片在移动壳同样可用：应用在前台时不再只能指望系统横幅。

### 优化

- **启动补发不再打扰**：只补发 24 小时内到期的提醒，更早的逾期任务仍留在待办「已逾期」分组里；同一次提醒在一个会话内只提醒一次。
- **系统通知权限请求时机后移**：只在通知真要发出的那一刻才请求权限；被拒绝时只是不发系统通知，应用内提醒卡片照常显示，待办功能不受影响。

## v0.38.0 — 2026-09-16（新增：关闭按钮最小化到系统托盘）

### 新增

- **关闭窗口改为最小化到系统托盘**：点关闭按钮不再退出应用，而是把主窗口收进系统托盘——进程、编辑状态与自动保存计时都保留，左键托盘图标或菜单「显示主窗口」即可回到原来的工作现场；macOS 点击 Dock 图标同样能把窗口叫回来。
- **托盘菜单「退出 AINote」**：真正退出改由托盘菜单显式触发，退出前依旧会确认未提交的版本与未落盘的草稿，确认后先保存草稿再退出。

### 优化

- **托盘不可用时自动降级**：个别 Linux 桌面环境没有托盘宿主，此时关闭按钮退回原来的行为——有未提交变更先确认，再关闭窗口退出，不会出现「窗口藏起来却找不回来」。

## v0.37.0 — 2026-09-16（新增：移动端系统日期与时间选择器）

### 新增

- **移动端改用系统日期 / 时间选择器**：手机上的「截止时间」「时间」chip 不再打开自研浮层，改为直接弹出系统自带控件（Android 系统日期对话框与时钟表盘、iOS 原生日期时间选择器），一次点击就能开始选择。取值口径与桌面完全一致（`YYYY-MM-DD` / `HH:mm`），改日期时保留已选时刻，系统或 chip 上的 × 都能清空回「未设置 / 当天结束前」。桌面端不受影响，仍是自研月历与时间滚轮。

### 优化

- **移动端 chip 不再弹出悬浮提示**：触屏点按会被焦点状态误触发，移动端改由 chip 自身的激活色与禁用透明度表达状态，桌面提示不变。

## v0.36.1 — 2026-09-16（优化：任务卡片版式统一）

### 优化

- **待办卡片版式统一**：新建弹窗、行内编辑器与桌面主区详情改用同一张任务卡片，标题与详情连续成一块，截止时间 / 时间 / 优先级 / 提醒四个 chip 收在卡片底部的分隔线之下、紧邻底部操作栏，属性在提交前一眼可查；删除入口固定在这一行右端。桌面仍保持「左任务流 + 右详情」并置布局，点击任务不会弹出遮罩挡住列表。

### 修复

- **待办变更不出现待提交提示**：新建、修改、勾选或删除待办会写入仓库内的 `.ainote/todos.json`，本身就是待提交变更，但同步状态缓存没有随之失效，导致「立即同步」的待提交徽标、移动端头部提交入口与「有待保存变更」文案都不出现，而且因为没有待提交态就不再轮询，不切窗口焦点基本不会自行恢复。现在待办写入成功后即时刷新同步状态，与笔记等其它写入路径一致。

## v0.36.0 — 2026-09-15（重构：待办输入体系）

### 新增

- **截止时间可精确到分钟**：截止时间支持「只到天」与「到分钟」两种精度，前者表示当天结束前，后者按具体时刻判定逾期（今天 18:00 的任务在 18:00 之后落入「已逾期」）。标题里也能直接写「明天 18:00」「9月20日 9点30分」，只写时刻时按今天算、已过点顺延到明天。
- **提醒支持相对提前量**：提醒不再只有一个时间输入框，改为「准时 / 5 分钟前 / 15 分钟前 / 30 分钟前 / 1 小时前 / 1 天前」的提前量选项，另可精调到截止日当天的任意钟点。修改截止时间时，相对型提醒会按同一提前量自动迁移，自定义钟点保持不变。

### 优化

- **去掉清单分层**：所有任务汇入同一条任务流，按逾期 / 今天 / 未来 / 无日期 / 已完成自动分组，记待办不再需要先建容器。旧数据中的清单字段在读取时自动忽略，任务本身完整保留。
- **新建任务改为弹窗**：标题框打开即聚焦、Enter 直接创建，日期 / 时间 / 优先级 / 提醒在同一张卡片里一次设完，列表顶部不再常驻输入框。
- **日期与时间分两次设置**：日期用「快捷日期 + 月历网格」选择（周一起始、可翻月、今日描边、选中填充），时间用两列滚动选择器（顶部显示当前值，底部「现在 / 确定」）。
- **移动端触控适配**：日历格子提升到 40px、时间列表项 36px、chips 与圆形按钮不小于 36px；桌面端保持原有紧凑尺寸。

### 修复

- **未完成任务误显示完成勾**：对勾只在完成态渲染，未完成时是空心圆。
- **Escape 连带关闭弹窗**：弹窗内浮层打开时，Esc 与遮罩点击先收起浮层，不再顺手关掉整个弹窗导致草稿丢失。
- **矮视口下面板越界**：面板限高后内部滚动容器会让高度判断失真，导致浮层溢出屏幕顶部；现在按未限高时的实测高度缓存定位，顶部值与确定按钮吸顶/吸底始终可达。
- **图标提示不再被面板边缘裁切**：沿用 Tooltip 的边缘对齐模式。

## v0.35.1 — 2026-09-15（优化：待办输入与移动端适配）

### 优化

- **待办输入更清爽**：补全说明改为无边框输入，聚焦时只保留外层卡片高亮；底部日期、优先级、详情和提交按钮收纳到统一操作栏。
- **移动端触控适配**：快速添加、清单操作、任务行和空态改用更大的触控目标；输入字号避免移动端自动缩放，清单为空时增加引导说明。

### 修复

- **详情输入双框**：移除详情 textarea 自身的边框和聚焦描边，避免和外层卡片叠加成双层框。

## v0.35.0 — 2026-09-15（新增：待办详情与统计总览）

### 新增

- **任务详情持久化**：待办新增独立的「详情」字段，可记录补充说明、链接和下一步；移动端行内编辑与桌面详情编辑器均可写入并保存。
- **桌面待办统计总览**：未选中任务时，右侧展示清单进度、待完成、已完成、今天到期与逾期数量，并聚合逾期、今天或高优先级任务；点击任务可进入详情，详情页提供「返回总览」。

### 优化

- **桌面导航层级**：待办入口紧跟笔记之后，回收站与设置移动到导航栏底部；移动端底部导航也新增「待办」入口。

## v0.34.0 — 2026-09-15（优化：待办面板交互重构）

### 新增

- **自然语言快速添加**：添加任务时可直接在标题中写「明天 周五 p1」「9月20日 还书 !高」，自动识别截止日期与优先级并从标题移除；支持中英文日期关键词与 p1-p3 优先级标记。输入框下方提供日期（今天/明天/后天/下周/自选）与优先级快捷 chip，可手动覆盖识别结果。
- **任务行内编辑**：点击任务原地展开编辑卡片，标题即点即改，日期、优先级、提醒以紧凑 chip 呈现并即时保存；Esc 或点击外部收起。

### 优化

- **清单切换改为下拉选择器**：替代原有字母圆片，菜单内显示每个清单的未完成任务数；重命名与删除收进「更多」菜单。
- **日期徽标更友好**：任务行显示「今天 / 明天 / MM-DD」，逾期红色、今天强调色。
- **待办空态重排**：图标 + 居中单列表单，Enter 直接创建第一个清单。

### 修复

- **图标提示不再被面板边缘裁切**：Tooltip 新增边缘对齐模式，贴近容器右缘的按钮（如待办「清单操作」）提示向左展开。
- **快速添加输入框双层边框**：裸输入框豁免全局聚焦描边，聚焦态统一由外层卡片高亮。

## v0.33.1 — 2026-09-15（修复：顶部工具栏提示越界）

### 修复

- **顶部提示不再超出窗口**：顶部工具栏与格式工具栏的图标提示改为向下展示，避免默认向上展开时被窗口上边界裁切；导航栏等纵向入口仍保持原方向。

## v0.33.0 — 2026-09-15（新增：图标即时提示）

### 优化

- **统一图标提示**：工作区、编辑器、富文本、设置、同步与移动端壳层中的图标控件改用即时 hover/focus tooltip，替代浏览器原生 `title` 的延迟提示；导航栏保持右侧提示样式，其他图标默认上方展示。

## v0.32.0 — 2026-09-15（新增：预览右键菜单）

### 新增

- **预览右键菜单**：预览模式改用与阅读场景一致的上下文菜单，提供复制选区、全选、打开/复制链接；右键双链时可直接跳转目标笔记。分栏模式下预览区域同样生效，不再误用编辑器菜单。

## v0.31.1 — 2026-09-15（修复：软渲染选区背景与右键丢选区）

### 修复

- **选区背景不再出现深色条块**：CodeMirror 相邻两行的选区矩形在行交界处短暂重叠，半透明背景会叠加出一块更深的颜色。现把选区底色改为不透明的主题混合色，既保持半透明底色相同的视觉效果，又避免重叠区域二次合成。
- **右键菜单保留已选内容**：软渲染的自定义鼠标选区样式此前没有排除右键，右键按下会先把选区折叠成光标，导致菜单打开后看不到选中状态。现在只有鼠标左键会触发自定义选区，右键不再破坏现有选区。

## v0.31.0 — 2026-09-14（新增：编辑器右键菜单）

### 新增

- **统一编辑菜单**：Markdown 与富文本编辑器的右键菜单补齐剪切、复制、粘贴、全选，以及高频行内格式和链接操作；选区为空时禁用格式动作，避免无效点击。富文本额外提供「清除格式」。
- **AI 快捷入口**：右键菜单可直接进入既有 AI 写作面板，不用先移动鼠标到顶部工具栏。
- **移动端长按**：移动端没有稳定的右键事件，触屏长按会打开同一菜单；移动中超过阈值自动取消，不影响滚动与原生文本选择。

## v0.30.0 — 2026-09-14（新增：桌面窗口尺寸记忆）

### 新增

- **记住窗口大小**：桌面端会保存窗口尺寸与最大化状态；下次启动时，如果没有恢复保存的窗口状态，才会回退到默认的 `1200 × 800` 尺寸。窗口位置、可见性和装饰栏等状态不参与保存。

## v0.29.3 — 2026-09-14（修复：软渲染行尾光标偏小点、行尾输入丢样式）

### 修复

- **行尾光标不再被截成小点**：行内标记（`**`、`*`、`~~`、反引号、转义反斜杠）此前用「1px 字号的透明字符」隐藏，CodeMirror 画光标时取的正是这 1px 盒子，于是光标停在标记上时只剩一个小点。现改为装饰替换（DOM 里零占位），光标几何取自相邻可见正文；实测 45–49 全部位置的光标高度恢复为 18px，顺带消除了那段 1px 不可点的隐形带。
- **行尾继续输入保持加粗等行内样式**：WebKit（macOS 桌面壳内核）的 `caretRangeFromPoint` 会把「可见文字右侧」的点击映射到源码行尾（隐藏标记之后），使光标跳出加粗、输入变普通文本；Chromium 则停在标记之前。现统一改用 CodeMirror 自身的坐标映射，两个内核行为一致：点在可见文字右侧（含行尾空白）都停在最后一个可见字之后，输入继续沿用该处样式；`End`/`Home` 同样停在样式内。
- **工具栏加粗不再产生空标记残渣**：光标已在加粗内（按钮为高亮态）时点击「加粗」，此前会插入一对空标记，输入后留下 `新****` 残渣；现按高亮态语义取消该格式。`斜体/删除线/行内代码` 一并生效，快捷键 `⌘B/⌘I/⌘E/⌘⇧X` 行为一致。
- 源码保真不变：渲染层只做装饰替换，笔记文件内容与 Git 提交仍是 100% 原始 Markdown（`***粗斜体***`、`**粗 *斜* 体**`、链接、双链等嵌套写法实测渲染与源码均正确）。

## v0.29.2 — 2026-09-13（修复：单仓库不再占用侧栏顶部的仓库标识行）

### 修复

- **仓库标识行只在多仓库时出现**：侧栏内容区顶部的当前仓库标识与切换下拉，改为仅在已绑定 2 个及以上仓库时渲染。单仓库用户没有可切换的目标，这行只白占目录树的顶部高度（实测约 68px，等于仓库标识行 + 目录工具栏两层横条），把使用频率最高的目录区整体往下压。此后单仓库首次进入侧栏顶部即目录工具栏；「管理仓库」仍可从导航轨进入「设置 → 仓库」，多仓库的标识、平台标签与切换菜单行为不变。

## v0.29.1 — 2026-09-13（修复：绑定仓库缺少平台凭证时可就地登录）

### 修复

- 修复「绑定仓库」时缺少目标平台凭证会走进死路的问题：此前只看到一句「auth error: 未登录或本地凭证已失效」（或"尚未配置 X 的访问令牌"），而首次引导页因为已有一个平台账号就不再提供登录入口，用户无从继续。后端在目标平台没有可用令牌时返回带平台 id 的可操作错误（`AppErrorDto.provider`），前端据此在绑定/建仓表单里就地给出「登录 {平台} 后继续」，登录完成后回到表单并保留已填仓库地址；「新建仓库」缺少 GitHub 账号时同样给出登录入口。设置页「添加仓库」对话框（登录入口在「账户」区）则改为提示去对应位置登录。

## v0.29.0 — 2026-09-13（新增：多托管平台，可绑定 Gitee 仓库）

### 新增

- **多托管平台**：笔记仓库的远端平台从 GitHub 硬编码提升为可扩展维度，本次支持 **GitHub + Gitee**。登录页可选择平台分别授权（只有一个平台可用时不展示选择器），设置 → 账户按平台展示连接状态与账号名，支持补登录与「断开」单个平台；「退出登录」仍为完整登出（清除全部凭证与本地配置，含仓库绑定），而断开单个平台只清除该平台凭证、保留仓库绑定。
- **按地址自动识别平台**：绑定已有仓库时由后端从仓库地址解析平台（支持 `https://`、`ssh://git@host:port/`、`git@host:path` 三种写法）并取对应平台凭证；自建 GitLab 等未知 host 沿用默认平台行为，不回归。设置 → 仓库列表新增平台标签。
- **按平台分离凭证存储**：桌面端 `auth.<平台>.token`（AES-256-GCM，共享密钥 `auth.key`，0600），移动端钥匙串条目 `<平台>_token`。升级前的单一 `auth.token` 按 GitHub 凭证兼容读取并在下次保存时迁移，老用户不掉登录。
- **工作区仓库标识与切换**：目录树顶部新增常驻的当前仓库标识（仓库名 + 平台标签）与下拉切换菜单，展开后列出全部已绑定仓库、可直接切换，并提供「管理仓库…」直达设置页仓库分区。此前多仓库只在设置页可见，切换后工作区没有任何提示，用户无法判断自己正在写哪个库。切换沿用同一套流程（先落盘编辑器草稿 → 切换活动仓库 → 工作区重挂载）。

### 变更

- 远端操作凭证由 `token: &str` 升级为 `RemoteCredential { username, token }`，用户名按平台决定（GitHub 固定 `x-access-token`；Gitee 用账号名，未知时回退 `oauth2`），Repository 层不再写死用户名。
- 新增 `domain/hosting.rs`（平台元数据 + 地址识别）与 `services/hosting/*`（平台 REST 适配，取代原 `services/github_api.rs`）；`services/auth_store` 按桌面/移动端拆分为子模块。
- `auth_status` 增加 `providers[]`；`save_token` / `validate_token` / `create_repo` 增加平台参数；`logout` 支持可选平台参数。
- 同步凭证失效的提示不再写死 GitHub：改为「登录凭证已失效，请在「设置 → 账户」重新登录」，与「设置 → 账户」按平台展示的连接状态配合定位到具体平台。

### 范围外

- Gitee 应用内建仓（仅支持绑定已有仓库，应用内建仓仍限 GitHub）、仓库迁移与双远端镜像、应用内网络代理。

## v0.28.4 — 2026-09-13（修复：Android 键盘遮挡正文与系统导航栏遮挡内容）

### 修复

- 修复 Android 端在文章底部编辑时键盘弹起后看不到光标处文字的问题：壳在 edge-to-edge 下不会因键盘缩小窗口（`MainActivity` 调用了 `enableEdgeToEdge()`，Tauri / wry 既不设置 `windowSoftInputMode` 也不处理 IME insets），WebView 只把 IME 高度作为 visual viewport 的底部 inset 下发，于是布局视口、`100dvh` 和编辑器滚动容器高度都保持整屏，CodeMirror 认为光标仍在可视区内，光标便停在键盘后面。现新增 `src/platform/keyboard-inset.ts`，按「布局视口高度 − (visualViewport.offsetTop + height)」算出遮挡高度并写入 `--kb-inset`；移动壳高度改为 `calc(100dvh - var(--kb-inset, 0px))` 随键盘收缩到键盘上方，`useKeyboardCaretIntoView` 在键盘弹起后重新测量并把光标滚回可视区。
- 修复 Android 端编辑器正文压进系统导航栏（手势条 / 三键导航栏）的问题：编辑器页没有底部导航，此前只有列表页的底部导航带 `env(safe-area-inset-bottom)`。现移动壳统一提供 `--safe-bottom`，CodeMirror 正文、预览与富文本滚动容器各自留出安全区加呼吸位，背景仍铺满以避免笔记主题出现色带。
- Android manifest 补 `android:windowSoftInputMode="adjustResize"`：Android 11 以下以及未强制 edge-to-edge 的机型由系统直接缩小 WebView，新版 Android 由 `--kb-inset` 接管，两条路径不会叠加。

## v0.28.3 — 2026-09-11（文档：README 界面预览，移动端聚焦缩放修复）

### 文档

- README（中英文）在标语之后新增「界面预览 / Screenshots」章节，补上 7 张真实界面截图：桌面端写作模式、分栏预览、命令面板（⌘K）、Git 版本历史，以及 iOS 笔记列表、编辑器与预览模式。桌面截图裁到窗口并保留 2x 清晰度，iOS 截图为模拟器设备截图直出，统一存放于 `docs/screenshots/`。

### 工程

- 新增 `pnpm ios:dev`（`scripts/tauri-ios.mjs`）：自动检查 Xcode 命令行工具与 Rust iOS target、缺少 target 时补装、未指定设备时自动挑选已启动或最新的 iPhone 模拟器，对齐 `pnpm android:dev` 的使用体验。

### 修复

- 修复 iOS 移动端聚焦输入框后整个界面被放大、左右两侧同时被裁切的问题：iOS/WebKit 在聚焦字号小于 16px 的可编辑控件时会自动放大整个 WebView（缩放比例为 16px 与该控件字号之比，14px 字号即 1.1418 倍），且失焦后不还原；移动壳仍按 402 CSS px 布局、可视区域却只剩约 352 px，于是标题「笔记」、目录标签条、搜索框右侧「+」与放大镜等两端内容一起被切。触发源是小于 16px 的可编辑控件：笔记标题 15px、源码编辑器 14px（继承 body）、排版字号默认 15px（可选 13–17px）；目录搜索框此前已单独设为 16px，所以只有进入编辑器再返回列表时才会出现。现于移动壳样式（`@media (max-width: 767px)`）统一抬高可编辑控件的字号下限——`input`（排除勾选/单选/滑块/文件）、`textarea`、`select` 取 16px，正文编辑器取 `max(16px, var(--note-font-size))` 以保留更大的排版偏好，笔记标题取 16px——从源头避免聚焦缩放。桌面端不命中该媒体查询，字号与布局不变。

## v0.28.2 — 2026-09-11（修复：安装包编辑器排版塌陷）

### 修复

- 修复安装包（GitHub Release 产物）里编辑器排版塌陷的问题：Tauri 会在打包资源中把内联 `<style>` 打上随机 nonce，并把 `'nonce-…'` 追加进 CSP 的 `style-src`；按 CSP 规则，指令里出现 nonce 后 `'unsafe-inline'` 即被忽略，于是 CodeMirror 运行时注入的样式表（baseTheme / 编辑器主题 / 语法高亮）被整片拒绝。症状是「源码模式顶部大片空白（行号 gutter 与正文上下堆叠）」「软渲染每条列表项的圆点单独占一行、正文被挤到下一行」。现读取壳注入的 nonce 并传给 CodeMirror（`EditorView.cspNonce`）放行注入样式；本地 `pnpm desktop:run` 直连 Vite dev server、无 nonce 注入，行为不变。

## v0.28.1 — 2026-09-11（热修复：富文本笔记打不开 / 链接扩展冲突）

> v0.28.0 的富文本编辑器存在严重回归，请直接升级到本版本。

### 修复

- 修复打开富文本笔记整体崩溃（白屏报错页）的问题：图片粘贴/拖放与 Mod-k 链接的 DOM 监听器在编辑器 view 就绪前访问 `editor.view.dom` 抛错，组件树被路由错误边界整体替换。现改为 view 就绪后挂载（探活 `view.dom` + 订阅 mount/create 事件），并补充回归测试与 e2e 用例锁定。
- 修复链接扩展与 StarterKit 内置 Link 重名注册（`Duplicate extension names: link`）的问题：移除自研 `AinoteLink`，改为配置 StarterKit 内置链接扩展，渲染样式（`link-mark`）、`[text](href)` 序列化与 Markdown 互转行为不变。
- 修复富文本编辑器内 Mod-k 快捷键无响应的问题（与上一项同源：监听器从未挂载成功）。

## v0.28.0 — 2026-09-11（编辑体验加固：转换确认回滚、图片粘贴、富文本链接、源码模式）

### 编辑体验

- 富文本转换不再静默销毁内容：「转换为富文本」前弹出确认对话框，按内容静态检测逐项列出将丢失的元素（frontmatter、标注块、脚注、双链、标签）；原文件移入回收站可恢复，转换成功后自动生成一次 `note: convert` Git 提交，提交失败不阻塞转换。
- 溢出菜单新增「转换为 Markdown」逆入口，富文本笔记可无损转回 Markdown 笔记。
- 转换保真修复：存量 `[[双链]]` 与 `#标签` 转换后保留高亮与点击跳转；富文本导出 Markdown 时双链/标签输出原文本，不再被包裹为 `<span>` 标签噪音。
- 图片录入补齐：Markdown 与富文本编辑器均支持剪贴板粘贴图片（截图后直接 Ctrl/Cmd+V），拖放导入收窄到编辑器区域（此前拖到侧栏也会插入当前笔记）；导入失败显示真实错误原因，超过 20MB 的超大图给出明确提示。
- 富文本模式支持创建与解除链接：气泡菜单、工具栏、斜杠命令、Mod-k 快捷键四个入口；裸域名自动补全 `https://`，拒绝 `javascript:` 等危险协议；编辑器内 Mod-k 优先于全局命令面板，与 Markdown 模式行为对齐。
- 标题改名失败时渲染错误说明并保留已输入内容，不再静默失败。
- 标题层级修复：预览与富文本补齐 h4–h6 样式，与软渲染的层级阶梯对齐，深层级文档不再出现标题比正文小的塌陷。
- 桌面端新增「源码」单栏模式（写作 / 源码 / 分栏 / 预览四态齐备），默认仍为软渲染，移动端行为不变。

### 修复

- 修复 wiki 链接在富文本编辑器内点击跳转失效的问题：`renderHTML` 输出的属性名与点击委托读取的属性名不一致。
- 修复富文本图片导入失败提示缺少原因的问题：错误消息此前恒为空串。

### 已知遗留

- 双链/标签被加粗等格式嵌套包裹时，序列化会把方括号转义（打字输入不受影响）。
- 转换自动提交会把工作区其他未提交编辑一并提交（`commit_pending` 语义），只提交转换涉及文件需 GitBackend 新增按路径暂存能力。
- 本轮未处理的设计评审 P2 项（三级文字对比度、移动端触控目标、键盘/读屏焦点、预览态任务复选框误触落盘）已记录在案，留待后续版本。

## v0.27.0 — 2026-09-11（Android 应用内更新：下载、校验与系统安装器）

### 移动端更新

- 更新提示由移动壳顶部的提示条改为弹窗：「立即更新」直接开始应用内更新；「稍后再说」（或返回键、点击遮罩）只关闭本次弹窗，下次启动仍会提示；「忽略此版本」按版本号持久化到本机，出现更新的版本时重新提示。
- 新增应用内下载与校验链路：「立即更新」后由 Rust 分块下载 APK 到应用缓存目录 `updates/`，下载中经 Tauri Channel 回传进度、可随时取消；完成后与随 Release 一同发布的 `.sha256` 校验和比对，不匹配即删除下载文件并报错。下载地址白名单限定官方仓库 Release，临时文件 `*.part` 失败即清理，校验通过前不覆盖已有文件。
- 下载校验通过后经 JNI 桥调起系统安装器（FileProvider + 系统安装 Intent），安装确认由用户在系统弹窗中完成——Android 不允许普通应用静默安装。首次使用若缺少「安装未知来源应用」权限，会先跳转系统授权页，回来后可在「设置 → 软件更新」点「重新打开安装器」继续。
- Release 缺少 APK 资产时（例如旧版本）自动降级为「前往 Release 页面下载」，在浏览器手动下载安装，不阻断使用。
- 修复 `open_external` 在 Android 真机失效的问题：`opener` crate 没有 Android 实现，会回落到 `xdg-open`，现改为走同一 Kotlin 桥。
- 错误码新增 `UPDATE_7001`（下载失败，可重试）/ `UPDATE_7002`（校验和不匹配）/ `UPDATE_7003`（安装不可用）。

### 文档

- 同步 PRD / ARCHITECTURE / M1_TRUST_PLAN / TROUBLESHOOTING：M1 决策 D3 从「仅提示更新」更新为「应用内下载 + SHA-256 校验 + 系统安装器确认」，并补齐 Android 应用内更新的排障步骤。

## v0.26.2 — 2026-09-10（修复：应用内更新检查被 CSP 拦截）

### 修复

- 修复「设置 → 软件更新」检查不到新版本的问题：更新检查由前端直接请求 GitHub Releases API，而 v0.26.1 收紧后的生产环境 CSP 未放行 `https://api.github.com`，请求在发出前即被安全策略拦截。现已在 `connect-src` 白名单中放行该接口（开发环境同步放行），桌面端「更新说明回退读取 Release 正文」与 Android 端「检查新版本」两条链路同时恢复。
- 移动端更新检查失败时写入本地错误日志（来源 `mobile-update-check`），便于区分「确实无网络」与「请求被拦截」；面向用户仍保持静默降级，不弹错、不打断。

## v0.26.1 — 2026-09-10（审查整改：草稿安全、CSP 与性能优化）

### 数据安全

- 退出应用、切换仓库、恢复备份、绑定仓库前统一落盘未保存草稿，不再出现「刚敲的几秒被丢掉」；后端关闭拦截新增前端草稿状态上报，补上「Git 已干净但仍有 3 秒内的输入」时静默关窗的缺口。落盘经统一的草稿登记器收敛，切仓类命令保证在真正切库之前落盘，不会把草稿写进新仓库。
- 富文本 / PDF 导出统一走协议白名单净化，`href` / `src` 只允许安全协议，并覆盖实体编码与控制字符混淆，堵住 TipTap JSON 路径的 `javascript:` 注入。
- 配置 Tauri CSP：生产环境使用最小白名单，开发环境单独放行 Vite HMR 所需的本地连接。
- 绑定仓库时剥离远端 URL 中的 userinfo，避免账号密码被写进 `origin` 配置；Git 错误消息统一脱敏，凭证不会进入日志与诊断包。

### 同步

- 同步加互斥：并发触发不再叠加执行，重入直接返回结构化错误 `SYNC_4005`「同步进行中」。
- 独立「拉取」拒绝脏工作区，fast-forward 改为先检出再移动引用且不使用 force，避免覆盖未提交内容。
- 冲突导出的编排逻辑下沉到 service 层，命令只保留对话框交互。

### 修复

- AI 流式生成引入请求序号，取消后到达的增量与最终结果一律丢弃，不再出现「点了停止还继续写」。
- 预览与更新说明中的外链统一经 `open_external` 打开，`open_external` 返回结构化错误，浏览器环境回退为新标签页。
- 自动保存不再触发整个仓库重新拉取，减少保存后的无谓请求。
- 消除 Clippy 告警（0 warning），并把超限的 `commands/metrics` 拆分到规范行数内。

### 性能

- 路由与面板改为按需加载（`React.lazy` + Suspense，AskAiPanel 首次打开才加载），主 chunk 从 1376kB 降到 314kB（-77%）。
- 固定 katex 为单一共享 chunk，消除 259kB 重复打包。
- 预览渲染加 250ms 防抖，分栏模式下不再每次击键都全量重解析 Markdown。
- 双向链接面板改为线性索引计算（反链 O(n²) → O(n)）并缓存结果，输入时不再触发重算。
- Git 历史读取改为比较 tree entry 的 ObjectId，不再为判断变更全量读取 blob。

### 重构与测试

- 新增 `app/ShellSwitcher` 与移动端内容组件，桌面三栏 / 移动单栏的切换上移到组装层，桌面壳不再承担双端判断；双壳互不 import 由 ESLint 强制。
- 补齐前端失效矩阵与核心 store 测试，并修复删除 / 移动 / 转换 / 导入笔记时未失效 wiki 索引（反链与标签残留）的缺口。
- 新增单元测试覆盖草稿登记器、关闭确认、AI 取消、外链协议、wiki 索引、shell 切换与 query 失效矩阵等路径。

### 文档

- 新增两份代码审查报告（`docs/CODE_REVIEW_2026-09-10.md`、`docs/CODE_REVIEW_2026-09-10_R2.md`）。
- 对齐 ARCHITECTURE / PRD / CODING_STANDARDS：保存、提交与推送语义，退出前确认机制，行数口径与 CSP 约束，以及桌面端 AES-256-GCM 加密落盘 + 0600、移动端系统钥匙串的凭证存储说明。

## v0.26.0 — 2026-09-10（版本掌控：手动提交与 Repo Git Graph）

### 版本掌控

- 取消自动提交：不再有空闲 15 分钟自动 commit，新建 / 导入 / 转换笔记也不再即时提交；提交只在你手动触发时发生，同步前自动兜底一次，冲突解决的提交保留。恢复历史版本同样只写回工作区，不再顺带生成提交，避免「还没看完就多出一条记录」。
- 新增手动提交面板：列出待提交变更（增 / 改 / 删 + 路径），并按「时间 + 修改文件」自动生成可直接编辑的 commit message；桌面导航轨为常驻入口（有待提交变更时显示徽标），移动端从头部进入的 Bottom Sheet 打开，命令面板新增「保存版本」。
- 桌面端关闭窗口前若有未提交变更会弹出一次确认，出现「稍后继续编辑」误关时可以取消关闭。
- 新增 Repo Git Graph：查看整个仓库的提交历史（按时间倒序，逐条显示作者、时间、短 hash 与该次提交直接改动的文件），选中提交即可看文件列表与单文件 diff，并支持「恢复此版本」写回工作区。入口在桌面导航轨、命令面板「Git 历史」与移动端列表 Tab，移动窄屏为纵向三段全屏工作面。
- 本版本范围只做「查看历史 + 恢复文件」，不含分支创建 / 切换 / revert / 手动合并。

### 工作区

- 导航轨「笔记」入口提前到同步按钮之后，更贴近日常使用路径。
- 导航轨间距收口为两级节奏：同一分组内 6px、分组之间 12px，「设置」仍固定在底部。

### 修复

- 修复侧边栏「最近」面板「清空」按钮与面板标题不居中对齐的问题（按钮文字实际按 14px 渲染并溢出中心线约 5px）。
- 消除 `aes-gcm` 的 `GenericArray` 弃用编译警告。

### 文档

- PRD 新增 P1-15（Repo Git Graph），并更新 P0-2 / P0-4 的提交规则描述；ROADMAP 的 M2「版本掌控」标注阶段 A / B 已交付。

## v0.25.0 — 2026-09-10（M1 信任与数据安全）

### 诊断

- 新增本地结构化日志：默认写入系统日志目录（单文件 5MB、保留最近 4 个），覆盖启动、仓库绑定、同步阶段、保存失败与 AI 请求失败；日志中的 Token、API Key、授权头、URL 凭据与用户目录路径会自动脱敏。
- 新增渲染错误边界：页面崩溃不再白屏，可一键重试、复制诊断信息或返回工作区；未捕获异常与 Promise 拒绝也会写入本地日志。
- 新增「导出诊断包」：把版本、平台、配置摘要、同步状态、仓库大小、错误码统计与最近日志打包为 zip，保存到自选位置；包内不含笔记正文、Token、API Key、完整路径或远端凭据。
- 设置页新增「诊断与反馈」：可查看日志目录与占用、一键复制路径、开关本地日志、清理日志并导出诊断包；清理只删除 AINote 自己的日志文件，操作状态有读屏提示，移动端为单栏布局。

### 同步

- 同步失败不再统一报「未知错误」：按「网络异常 / 凭证失效 / 远端拒绝」分类，并给出可操作提示——网络问题建议检查网络后重试，凭证失效引导重新登录 GitHub，权限不足提示检查仓库权限或先拉取远端更新。新增错误码 `SYNC_4002` / `SYNC_4003` / `SYNC_4004`。
- 同步失败界面收口：桌面与移动都会出现失败横幅，写明「失败阶段（本地提交 / 拉取·推送 / 推送）+ 原始原因 + 下一步建议」，并带「重试同步」与「导出诊断包」按钮；凭证失效时主按钮换成「重新登录」并直达设置页账户分区。同步失败的导航按钮在桌面转为危险色并显示「同步失败」，不再只有悬停才看得到。
- 笔记保存失败时在工具条就地给出「原因 + 建议 + 重试保存」，磁盘 / 权限类错误会提示检查磁盘空间与目录权限，其余提示重试或到「设置 → 诊断与反馈」导出诊断包；未保存内容保持 dirty，编辑区内容不会被替换。
- 删除确认框新增恢复入口：明确「删除后可在回收站恢复」并提供「打开回收站」直达按钮。
- 三栏合并冲突头部新增「导出冲突文件」兜底：把每个冲突文件的本地侧与远端侧导出为 zip（`local/<路径>`、`remote/<路径>`），合并前可先留底；新增命令 `export_conflicts`，拒绝绝对路径与 `..` 条目。
- 拉取失败会自动重试：只对幂等的拉取阶段做指数退避（3 次、0.5s 起、8s 封顶、±25% 抖动），只重试网络类错误，凭证失效 / 远端拒绝仍立即提示；推送绝不自动重试，拉取没成功也不会推送。
- 重试期间顶部显示「重试中（n/m）」与预计等待秒数，可随时「取消重试」；取消后保留原始错误与「重试同步」按钮，由你决定何时再试。启动同步、手动同步、命令面板同步共用同一份重试态。
- 顺带修掉一个隐患：启动同步此前失败会整条重放「提交 → 拉取 → 推送」，可能重复推送，现已改为只重试幂等的拉取阶段。
- 同步失败现在能定位到具体阶段与文件：后端按「本地提交 / 拉取 / 推送」归因，并把相关文件（如拉取冲突的文件）随错误一起下发；失败横幅新增「失败文件」列表，超过 5 条折叠为计数，桌面与移动一致。建议文案优先采用后端给出的结论（重新登录 / 检查权限 / 解决冲突 / 重试），缺失时才按错误码推断。

### 性能

- 扩展大仓库性能基准并归档到 `docs/PERF_BASELINE.md`：新增 20MB 附件导入、1000 篇目录树构建、同步状态查询与 5000 行软渲染解析，`pnpm perf:baseline` 一键跑通 Rust 与前端两部分；基准只在手动运行时执行，不阻断 CI。

### 数据安全

- 设置页「仓库」新增「检查完整性」：只读校验 Git 对象、索引冲突、`origin` 与上游分支、仓库目录与 `.git` 可写性；发现问题时按 `error / warning / info` 展示原因与修复建议，检查过程不会修改仓库。
- 设置页「仓库」新增「导出整库备份」：把工作区与 `.git` 历史打包为 zip，包内 `manifest.json` 记录文件数、总大小与 `sha256` 摘要，可勾选排除 `assets/` 大文件；导出显示进度、可中途取消，取消或失败不会留下半成品文件。
- 设置页「仓库」新增「从备份恢复」：选择备份包后校验 `manifest.json` 与 `sha256`，拒绝路径穿越、符号链接与超限条目，先解压到临时目录做完整性检查，通过后再原子移入笔记目录并注册为新仓库；失败时清理临时文件，不覆盖已有同名仓库。
- 新增 `docs/INCIDENT_RECOVERY.md` 与 `pnpm test:drills`：断网、崩溃、误删、仓库损坏、凭证失效、磁盘不足六类场景都有明确恢复步骤，其中保存失败、误删恢复、损坏仓库从备份恢复三条已固化为可重复运行的自动化演练；发布前演练清单并入 `docs/RELEASE.md`。

### 分发与更新

- Android 端新增应用内更新提示：启动应用或打开「设置 → 软件更新」时会检查 GitHub Releases 的最新版本，发现新版本在顶部提示并可一键跳转 Release 页面下载 APK；同一版本可「忽略此版本」，等出现更新版本时会再次提醒。检查失败（无网络、接口不可用等）静默降级，不弹错、不打断使用。应用内不做静默下载与安装，版本比较带降级保护，不会把当前版本或更旧的版本误报为新版本。
- 顺带修掉 Android 上「设置 → 软件更新」必然检查失败的问题：此前移动端渲染的是桌面更新面板，而移动端没有 updater / process 插件权限，现在按平台分流到移动面板。

### 隐私与度量

- 新增本机使用计数（默认开启、只在本机、可一键清空）：只记录事件名与时间——启动、绑定仓库、创建笔记、同步成功 / 失败、AI 输出确认落笔、检查更新，以及平台与应用版本；**不记录**笔记内容、文件路径、远端地址、Token 或 API Key。聚合口径为近 7 天的活跃天数与同步成功率，明细最多保留最近 56 天。
- 埋点写入失败只会写入本地调试日志，不会弹错、更不会影响同步与保存；应用内目前没有任何远程上报。
- 「设置 → 诊断与反馈」新增「本机使用计数」卡片：首次打开设置会说明一次采集范围（点「知道了」后不再提示），可随时关闭开关（关闭后立即停止写入新记录）、查看已记录次数或一键清空计数。
- 新增 [`docs/PRIVACY.md`](PRIVACY.md)：逐条写明采集范围（7 类事件 + 平台与版本）、存储位置（各平台 `metrics.json` 路径）、关闭方式、删除方式，以及与日志、诊断包的关系；设置页与 README 的隐私入口都指向该文档。
- 「本机使用计数」卡片新增**本机漏斗**：按「安装（启动次数）→ 绑定仓库 → 创建笔记 → 周活跃天数 → 同步成功率」展示本机计数与相对上一环节的转化率，并与路线图 §3.2 的目标（绑定率 ≥ 85%、周活跃 ≥ 3 天、同步成功率 ≥ 99%）对照标注达标 / 未达标。没有样本的环节显示「—」而不是 0%；「创建笔记」环节的目标是首次创建耗时，本机尚未采集时长，因此只给数值、不给结论。
- 新增**指标导出**（只有你主动点击才会发生）：可把本机计数导出为 JSON（含累计次数、首次时间、每日明细与窗口指标）或 CSV（`events` + `summary` 两段），保存位置在系统对话框中自选，取消保存不报错、不留文件；导出内容与 `docs/PRIVACY.md` 描述的范围完全一致，不含笔记内容、路径、远端地址与凭证。

### 文档

- 新增 `docs/TROUBLESHOOTING.md`：覆盖安装被拦截、自动更新失败、同步失败、凭证失效、磁盘不足与安装包校验（SHA256 / GPG）；README 安装章节已指向该文档，并明确当前未做证书签名、正式签名见 M1.5。

## v0.24.12 — 2026-09-10

### 编辑器

- 移动端窄屏用「源码」替代「分栏」：手机竖屏无法并排放置源码与预览，现改为全宽单栏源码编辑（行号 + 语法高亮，关闭软渲染），桌面与平板继续使用分栏；窄屏与宽屏之间 `split ↔ source` 自动互映，跨断点保留视图偏好。
- 视图切换文案「编辑」改为「写作」，图标由铅笔改为文档书写图标，与「分栏 / 预览」区分更清晰。

## v0.24.11 — 2026-09-10

### 编辑器

- 修复分栏（源码）模式下拖选文本没有可见高亮、无法确认选中范围的问题：活动行的不透明背景会完全遮挡 CodeMirror 的选区层，现提升选区层层级并提高选区对比度，编辑 / 分栏两种模式下的选区均清晰可见。

## v0.24.10 — 2026-09-09

### 编辑器

- 修复分栏 / 编辑模式下拖选文本被反复打断的问题：光标移动不再触发编辑器重建与整篇语法解析，长笔记中选中与复制恢复流畅。

### 富文本

- 修复富文本笔记大纲不随内容更新。
- 工具栏改为单行横向滚动并移除「更多」菜单，导出 Markdown 并入顶栏溢出菜单。
- 修复主题 / 标题下拉菜单与顶栏溢出菜单被裁剪或超出屏幕；移动端目录浮层改为右对齐。

### 启动

- 消除冷启动白屏：新增与应用主题一致的启动占位，Android 同步设置启动窗口背景色。

### 设置

- 修复设置页标题与返回按钮垂直基线不对齐。

### Android

- debug 包名隔离为 `dev.ainote.app.debug`，应用名显示为「AINote Debug」，可与正式版同机并存。

## v0.24.9 — 2026-09-09

### 移动端

- 统一移动端应用图标与桌面端一致：Android / iOS 构建资源此前仍为 Tauri 默认图标，现按桌面端品牌蓝圆角方底 + 白色 `N` 重新生成，并补齐 Android 自适应图标（含安全区尺寸、`mipmap-anydpi-v26` 与品牌色背景）。

## v0.24.8 — 2026-09-09

### 移动端

- 修复 Android 顶部状态栏下方出现空白区域的问题：移除重复应用的 safe-area 顶部内边距，并让全屏覆盖层（命令面板、历史、双链、冲突处理等）正确避让状态栏。
- Android 系统返回键改为分层返回：依次关闭浮层 → 返回编辑器 → 返回列表 → 退出应用；覆盖设置、命令面板、对话框、历史/双链/冲突面板与工具栏菜单。

## v0.24.7 — 2026-09-09

### 移动端发布

- GitHub Release 新增 Android `arm64-v8a` Release APK 和 AAB，移动端可直接从 Release 页面获取安装包。
- Android 包使用 CI 签名产物构建，发布流程会阻止未签名包进入 Release。
- 新增 Android arm64 构建与签名配置，并同步更新发布说明与安装指引。
- 修复 Android 端 Git HTTPS 证书校验被整体放行的问题：改为合并系统 CA bundle 交给 libgit2，恢复完整信任链校验。
- 修复 Android 构建入口：自动选择 JDK 17–21，避免 Tauri CLI 默认使用 Android Studio JBR 25 导致 Gradle 8 / Kotlin 1.9 配置阶段失败。

## v0.24.6 — 2026-09-06

### AI 写作

- 修复审查修订时推理模型的思考过程被拼入正文的问题；只有 Provider 未返回正文时才回退使用推理字段。

## v0.24.5 — 2026-09-06

### AI 写作

- 「审查笔记」改为基于整篇笔记输出修订后的完整内容；确认后直接替换原文，Markdown 与富文本均不再把审查报告插入正文。
- 审查结果按钮更新为「替换原文」，继续保留预览确认与自动保存、Git 提交链路。

## v0.24.4 — 2026-09-06

### AI 写作

- 修复审查笔记时，部分推理模型只返回推理字段导致「AI 未返回有效内容」的问题。

## v0.24.3 — 2026-09-06

### AI 写作

- 修复「审查笔记」可能因模型尝试联网检索或工具调用而未返回有效内容的问题。

## v0.24.2 — 2026-09-06

### Markdown 预览

- 行内 `#标签` 改为胶囊样式展示，避免在笔记底部被误读成正文内容。
- 标题语法和代码块不参与标签胶囊转换，保持 Markdown 原有语义。

## v0.24.1 — 2026-09-06

### 软件更新

- 更新说明只展示 Release 中的「更新内容」分段，不再显示完整 Release 正文和安装说明。
- 根据界面语言优先显示中文或英文更新说明，缺失时回退到另一语言。
- 更新说明支持 Markdown 渲染，继续不解析原始 HTML。

## v0.24.0 — 2026-09-06

### AI 写作

- Markdown 与富文本 AI 菜单新增「创作文字」，可基于标题和当前上下文生成结构化笔记内容。
- 新增「审查笔记」：检查事实风险、逻辑、表述、结构与 Markdown 语法，输出审查报告；若所选模型支持联网检索，会优先核实关键事实。
- 新增「优化笔记」：优化结构、组织方式和语言表达；无选区时整篇替换，有选区时替换选中内容。
- 所有 AI 结果仍先预览再确认落笔，继续沿用自动保存与 Git 版本化链路。

## v0.23.3 — 2026-09-06

### 软件更新

- 修复未携带发布说明时，应用内更新不再显示 GitHub Release 正文的问题。
- 未获得下载总大小时，进度条改为持续扫动的等待动画，避免看起来固定在三分之一位置。

## v0.23.2 — 2026-09-05

### 笔记命名

- 新建笔记改为「未命名」即时创建：编辑器标题自动聚焦，输入标题后按 Enter 或失焦即同步重命名文件与首个一级标题。
- 去掉单独的新建标题输入框，顶部标题直接支持就地编辑；标题按内容自适应宽度、设置最大宽度，保存状态贴近标题。
- 新建命名与重名/非法名称失败改为内联提示，顶部标题聚焦不再显示输入框轮廓。

## v0.23.1 — 2026-09-05

### Markdown 编辑

- 修复点击代码块进入源码编辑后逐行断裂、底色不连续的问题。
- 活动代码块改为整块圆角背景展示，并保持围栏与源码淡显编辑。

## v0.23.0 — 2026-09-05

### 最近笔记

- 工作区新增「最近」入口：按本机打开顺序记录最近笔记并持久化，移动、重命名或删除后自动过滤失效记录。
- 新建笔记改为「未命名」即时创建：编辑器标题行自动聚焦，输入标题后按 Enter 或失焦即同步重命名文件与首个一级标题，不再默认使用日期文件名。
- 最近列表按今天 / 昨天 / 本周 / 更早分组，支持标题与路径过滤，并用最近修改笔记兜底补充未打开过的文件。

### 标签系统

- 编辑器工具栏新增「双链与标签」入口，面板中可直接添加、移除当前笔记标签，并给出全库标签建议。
- Markdown 与富文本均支持标签编辑，新增标签会写入笔记内容并走自动保存与 Git 提交流程。
- 侧边栏标签索引新增搜索，标签下的笔记按最近更新排序，支持一键定位笔记。

## v0.22.3 — 2026-09-04

### 主题适配

- 工作区导航栏、目录区、顶部菜单栏与阅读主题统一联动，避免切换主题后出现局部配色不一致。
- 优化暗色主题下文字、图标、边框和交互状态的对比度，提升可读性。
- AI 写作菜单、问答面板、预览与建议弹窗统一适配当前阅读主题，新增页面遵循主题适配约束。

## v0.22.2 — 2026-09-04

### 富文本工具栏

- 将「代码块」「插入表格」「分割线」从插入菜单移到工具栏，块级结构操作可直接使用，减少操作层级。

## v0.22.1 — 2026-09-04

### Markdown 软渲染列表

- 调整无序列表圆点大小与正文间距，使其更接近预览模式。
- 加强有序列表数字颜色，并优化数字与正文的间距。

## v0.22.0 — 2026-09-04

### 表格就地编辑（Markdown）

- 软渲染表格升级为可编辑表格：单击单元格直接编辑，Enter 向下、Tab 向右提交并继续编辑；失焦自动保存源码。
- 表格悬浮工具条支持新增行 / 新增列 / 删除行 / 删除列 / 删除表格 / 切回源码编辑。
- 所有结构性变更序列化回 Markdown 时保留分隔行对齐语法（`---` / `:---` / `---:` / `:---:`），单元格竖线自动转义，源码 100% 原样 Git 保真。

### Markdown 诊断

- 编辑器新增 Markdown 诊断入口：未闭合代码块、无效表格（缺分隔行 / 列数不一致）、frontmatter 校验（未闭合 / YAML 语法错误 / 非键值对）、图片缺地址与仓库内图片断链（新命令 `asset_exists` 批量校验）。
- 问题计数徽标 + 问题列表，点击条目跳到对应行。

### Wiki 双链增强

- 引用（出链）面板对未创建目标提供「创建笔记」一键创建，生成后即时解析为可跳转链接。
- 反向链接上下文增强：`wiki_index` 按行返回全部双链上下文（含行号，单目标上限 20 条），反链按笔记聚合展示多条带 `L{行号}` 的引用摘要。

### 启动性能

- KaTeX 改为按需懒加载（含样式与字体，仅出现数学公式时拉取），主 CSS 不再携带 KaTeX 样式；入口继续不静态依赖 Mermaid / lowlight / TipTap。

### 端到端测试

- 新增 Playwright E2E（`pnpm test:e2e`）：浏览器内以 dev-only IPC mock 驱动真实前端，覆盖切换笔记、自动保存、历史恢复、冲突恢复、图片加载与分栏滚动同步。

## v0.21.1 — 2026-09-04

### 启动性能与代码分包

- 设置、历史、冲突合并、Markdown 预览、富文本编辑器和 PDF 导出改为按需加载，降低首屏 JavaScript 体积。
- Mermaid、Cytoscape、Markdown 转换和代码高亮依赖移出首屏路径，首次使用时异步加载。
- 主 JS 包从约 2.88MB 降至约 1.60MB（gzip 从约 916KB 降至约 512KB），保持命令面板快捷键在启动时可用。

## v0.21.0 — 2026-09-04

### 主题体系升级

- 阅读主题从 4 套扩容到 8 套：亮色系新增「海盐」，暗色系新增「石墨」「墨蓝」「暖暗」，按亮/暗系分组展示，明暗标志驱动 CodeMirror 光标与选区。
- 语法高亮 token 化：每个阅读主题补齐 `--note-code-*` 代码层 token，Markdown 预览、软渲染、富文本代码块与 CodeMirror `HighlightStyle` 统一消费同一套 token，代码配色随主题即时切换。
- 修复「全局亮色 + 暗色阅读主题」时 CodeMirror 按亮色渲染光标、选区与默认高亮的错误。

### 富文本支持阅读主题

- TipTap 富文本编辑器接入 `.note-theme-surface`，工具栏、气泡菜单、正文与代码块随阅读主题切换；富文本工具栏新增与 Markdown 共用的主题选择器。

### 跟随系统

- 全局主题支持「亮色 / 暗色 / 跟随系统」三态，`prefers-color-scheme` 变化即时跟随，沿用首屏防闪烁逻辑。

### 排版偏好

- 字号、行高、阅读宽度、字体族（无衬线 / 衬线）与主题配色解耦，独立设置并持久化；富文本正文同步跟随字号、行高与阅读宽度。

### 设置页外观

- 设置页「外观」新增阅读主题画廊（真实主题 token 的卡片实时预览，按亮/暗系分组）与排版偏好控件。

## v0.20.0 — 2026-09-04

### 字体排版升级

- 编辑器与预览正文启用「西文优先 + 显式 CJK fallback」字体栈：中英混排时西文用 SF Pro/Segoe UI，中文统一为苹方/思源黑体/雅黑，跨平台观感可控，不再依赖 WebView 隐式兜底。
- 全局 UI、软渲染、富文本与代码块字体统一走同一组排版 Token；代码字体栈追加中文兜底，代码中的中文注释不再破坏等宽对齐。
- 表格数字启用等宽对齐，正文开启字体平滑与字形优化，提升 macOS / Linux 下渲染细腻度。

## v0.19.1 — 2026-09-03

### 预览换行保真

- 修复 Markdown 预览丢失单个换行的问题：启用 `remark-breaks`，源码中的单换行在预览中渲染为换行，不再被合并成空格。
- 补充单换行渲染为 `<br>` 的预览单元测试。

## v0.19.0 — 2026-09-03

### 所见即所得与预览对齐

- Markdown 软渲染（所见即所得）正文改用 UI 无衬线字体、字号统一为 15px，与 react-markdown 预览共用同一套排版 Token：正文/标题字体、行高、阅读列宽与居中、内联代码底框、块级与标题间距，避免「所见」与「所得」漂移。
- 修复转义符显示：`\[`、`\*` 等转义标点不再把反斜杠透出，软渲染与预览一致只显示字面字符；光标进入时淡显反斜杠，方便编辑源码。
- 块级间距与预览节奏对齐：源码空行收窄为块边距高度，标题前使用更大的 1.2em 间距。
- 软渲染不再继承 CodeMirror 的源码等宽字体，标题/正文排版随笔记主题即时切换。

## v0.18.0 — 2026-09-03

### 富文本工具栏重构

- 工具栏按「段落类型、行内格式、块级结构、插入操作、历史与更多」重新分组，H1/H2/H3 改为段落选择器，低频插入命令收敛到「插入」菜单。
- Markdown 互转、导出、粘贴导入和表格删除统一放入「更多」菜单，AI 写作入口固定在右侧，减少一级行视觉噪音。
- 修复富文本工具栏在纵向布局中错误拉伸、把正文内容挤到下方的问题。
- 新增通用工具栏浮层与命令表拆分，补充标题、插入和更多菜单交互测试。

### AI 选择与菜单

- 会话级模型选择器改为全宽表单样式，展示完整供应商 / 模型组合，并通过 title 提供完整名称。
- 模型选择初始化统一走可用模型解析，避免短暂空值或不匹配值；设置页 Provider 下拉增加一致的自定义箭头。
- 修复 AI 写作菜单中图标与文字的对齐，动作按钮改为整行左对齐布局。

## v0.17.0 — 2026-09-03

### 工作区体验

- 新增目录与内容区域的分割线拖拽，侧栏宽度支持在 200px 至 480px 之间调整并持久化；分割线获得焦点后也可用方向键微调。
- 分割线拖拽热区以边界为中心，避免指针位置、分割线和内容区重排出现偏差。
- 修复侧栏收窄时搜索框和创建按钮被裁切或溢出到内容区域的问题。

## v0.16.0 — 2026-09-03

### 多 Provider 模型管理

- 新增多 Provider 配置体系，支持 Provider 启停、连接字段、密钥保存和多个模型目录。
- 支持从远程模型目录按需拉取候选模型，也支持手动输入模型 ID；添加模型改为弹窗流程，避免误创建默认项。
- 模型目录改为单行紧凑布局，内联完成显示名编辑、模型启停、默认模型切换和删除。
- 会话级模型选择器支持从可用模型中切换，统一多模型生成、流式生成和问答链路。
- 修复添加模型弹窗提交冒泡触发外层设置保存，以及 Provider 参数错位导致模型添加失败的问题。

## v0.15.0 — 2026-09-03

### 软件更新面板

- 设置中的软件更新改为完整状态卡：展示当前版本、上次检查时间、检查结果与失败恢复入口。
- 发现新版本时显示版本号、发布日期与发布说明，更新操作始终由用户确认。
- 安装过程实时展示下载进度；下载内容长度未知时提供不确定进度反馈。
- 更新检查与安装状态拆分为独立编排，新增进度格式化工具与更新页交互测试。

## v0.14.2 — 2026-09-03

### 目录树移动笔记

- 「移动笔记」弹窗改为目录树选择，默认选中当前目录，并可移动到根目录。
- 移动时保留笔记文件名与 `.md` / `.ainote` 扩展名，避免手工输入完整路径出错。

## v0.14.1 — 2026-09-03

### 笔记重命名与移动

- 将笔记右键菜单中的「重命名」与「移动到…」拆分为两个独立操作，降低误操作风险。
- 重命名对话框默认选中不含扩展名的文件名，只允许修改当前目录中的名称，并保留 `.md` / `.ainote` 扩展名。
- 移动对话框改用明确的「移动笔记」标题与状态文案。

## v0.14.0 — 2026-09-03

### 文件树右键菜单

- 优化笔记与文件夹右键菜单，按创建、组织、版本和危险操作分组。
- 笔记菜单新增打开、移动/重命名、查看版本历史、复制路径和移入回收站。
- 文件夹菜单支持新建笔记、新建子文件夹、展开/收起、复制路径和移入回收站。
- 菜单使用统一图标、语义化菜单角色、焦点样式和窗口边界避让，避免菜单在窗口底部被截断。

## v0.13.1 — 2026-09-02

### 编辑器工具栏优化

- 统一笔记顶栏与富文本工具栏的图标按钮尺寸、图标笔画和交互状态，改善对齐与视觉一致性。
- 主题入口改用调色板图标，更多操作入口改用省略号图标，语义更直观。

## v0.13.0 — 2026-09-02

### 导入 Markdown 笔记

- 统一「+」创建菜单新增「导入 Markdown 笔记」：通过系统文件选择器导入 `.md` / `.markdown` 文件，作为笔记写入当前选中目录。
- 导入时扩展名统一归一化为 `.md`，同目录重名自动追加 `-1`/`-2`… 序号；导入成功后立即 `note: import <path>` 提交版本化并自动打开新笔记。
- 导入的笔记进入笔记列表 / 目录树 / 搜索与双链索引，与「导入文件」（存 `assets/` 附件）分流；路径穿越与隐藏目录仍由后端路径校验拦截。

### 导出 PDF

- Markdown 与富文本笔记的编辑器工具栏新增「导出 PDF」：打开 A4 浅色打印预览（Markdown 复用预览管线，富文本把 TipTap JSON 序列化为 HTML），点击「打印」经 Rust `print_current_page` 命令调用系统原生打印对话框选择「存储为 PDF」导出；打印前自动保存草稿，不落中间文件、不写入 Git。
- 修复 macOS 隐藏标题栏下导出预览的「返回」按钮与系统窗口按钮重叠：预览顶部预留拖拽区。

### 工程质量

- Rust 侧新增 `import_note` 用例、`unique_note_path` 仓库函数与 `print_current_page` 打印命令及单测；前端新增 `useImportNoteMutation`、`useCreateMenu.importNotes`、`features/export`（PdfExportOverlay / usePdfExport / richTextJsonToHtml）及打印样式与测试；`pnpm build` / `pnpm test` / `pnpm lint` / `cargo test` 全量通过。

## v0.12.5 — 2026-09-02

### 设置界面重构

- 设置从单一弹窗重构为全屏设置页：左侧分类导航（仓库 / 外观 / 语言 / AI / 更新 / 账户）+ 右侧内容区，参考 Obsidian / VS Code 布局，为后续持续增加设置项预留清晰结构。
- 分类注册表统一驱动导航与内容渲染，新增设置项只需注册一行 + 一个内容组件。
- 账户区块独立展示当前 GitHub 登录名；AI 问答面板与工具栏的「打开设置」直达「设置 → AI」。
- 修复 macOS 隐藏标题栏下设置页「返回工作区」与系统关闭按钮重叠的问题：设置页顶部预留拖拽区域。

### 工程质量

- 新增设置视图集成测试（分类切换、Esc 关闭、拖拽区域存在性）；`pnpm build` / `pnpm lint` / `pnpm test` 全量通过。

## v0.12.4 — 2026-09-02

### 发布流程修复

- 修复应用内「检查更新」在 macOS / Windows 上偶发提示「检查更新失败」的问题：该问题由发布流水线并发合并 `latest.json` 时随机丢失平台条目导致；本次在正式发布前增加 `latest.json` 完整性校验，任一目标平台条目缺失即拦截发布，避免再次静默发布残缺清单。

## v0.12.3 — 2026-09-02

### 创建与导航体验优化

- 文件树和目录节点统一使用「+」创建入口，可选择 Markdown 笔记、富文本笔记、导入文件或新建文件夹；笔记默认按本地日期命名并保持空白内容。
- 移除目录上方的目录 / 标签 / 回收站 Tab，将标签和回收站提升到左侧导航栏。
- 导航栏默认仅显示图标，鼠标悬停或键盘聚焦时显示文字提示，同时保留原生 `title` 提示与无障碍标签。

## v0.12.2 — 2026-09-02

### 体验优化与缺陷修复

- 编辑器大纲改为悬浮入口，移除多余标题和左侧折叠箭头，增加平滑显示/隐藏动画。
- 所见即所得编辑区增加阅读留白，滚动条保持贴合编辑区域右侧。
- 修复富文本大纲在空标题、重复标题和布局更新时定位不准确或无响应的问题。

## v0.12.1 — 2026-09-02

### 缺陷修复

- 修复软渲染行内标记（加粗/斜体/删除线/行内代码）在 macOS（WebKit）下光标停靠于隐藏标记时无法定位（坐标为空），导致光标消失/错位、输入异常、视觉上“多出空格/抖动”的问题：隐藏样式由 `font-size: 0` 改为 `1px + 透明色`，各内核均可正确定位光标且视觉仍不可见。

## v0.12.0 — 2026-09-02

### AI 能力（新增）

- 设置 → AI：支持 OpenAI 兼容 API 与 Ollama 本地端点，可配置 Base URL / 模型 / API Key / 启用开关；API Key 以 AES-256-GCM 加密存储，前端拿不到明文；未配置时编辑器与问答入口显示引导直达设置。
- 编辑器 AI 写作：选中文本支持润色 / 翻译 / 缩写 / 扩写，光标处支持续写；结果先预览确认再落笔，Markdown（CodeMirror）与富文本（TipTap）编辑器均可用。
- AI 问答面板：可基于「仅当前笔记」或「当前笔记 + 全库关键词检索」提问，回答以 Markdown 渲染并可一键插入笔记。
- 流式输出（打字机效果）：写作与问答均按 SSE 增量实时展示，降低等待感知。
- 一键生成笔记摘要：写入 frontmatter `summary`（可再次覆盖），正文保持不变。
- 标题 / 大纲建议：标题建议产出候选列表、单选即替换首行标题；大纲建议产出层级大纲、可一键插入文末。
- 架构：新增 `commands/ai`、`services/{ai_service,ai_store,secure_store}`、`repositories/llm.rs`、`domain/ai.rs` 与 `AI_6xxx` 错误域；前端新增 `features/ai`（写作 / 问答 / 建议）与 `settings/AiSettings`，错误与隐私边界沿用既有防腐化规范。

## v0.11.1 — 2026-09-02

### 缺陷修复

- 修复软渲染加粗/斜体/删除线/行内代码在光标进入时重新显示原始标记（`**` 等冒出、段落宽度抖动）的问题：改为零宽隐藏，编辑时标记始终不显示、不占宽度。

## v0.11.0 — 2026-09-02

### 体验优化

- 软渲染编辑加粗/斜体/删除线/行内代码时不再淡显原始标记，始终保持渲染效果（消除整段文字宽度突变导致的抖动）；标题/链接/图片/表格等结构元素仍会在编辑时淡显原始标记以便就地修改。
- 所见即所得（软渲染）模式隐藏编辑器行号与活动行标记，仅保留内容排版；源码/分栏模式仍显示行号。
- 预览模式正文限行宽并水平居中（大屏阅读不再贴左、留白对称）；Markdown 预览与富文本编辑均可开关左侧大纲目录，点击标题跳转定位；富文本编辑内容同样限宽居中。

## v0.10.2 — 2026-09-02

### 缺陷修复

- 修复软渲染编辑器点击行内部分区域时光标总回到行首的问题。
- 修复手动滚动后点击编辑可能跳到其他行的问题，改为按实际命中的 DOM 行计算源码位置。
- 增加软渲染点击与 selection 更新诊断日志，便于定位浏览器坐标映射问题。

## v0.10.1 — 2026-09-01

### 缺陷修复

- 分栏视图下编辑侧固定为源码编辑（恢复原始 Markdown 输入），软渲染仅用于单栏编辑视图；分栏模式下隐藏软渲染切换按钮。

## v0.10.0 — 2026-09-01

### Markdown 软渲染（WYSIWYG）

- Markdown 编辑默认启用 CodeMirror 软渲染（Typora 式所见即所得）：标题（ATX 与 Setext）、加粗/斜体/删除线、行内代码、围栏代码块（语法高亮）、引用/Callout、列表与任务勾选、链接/双链、图片、表格、分割线、数学公式（KaTeX）与 Mermaid 图表直接在编辑区渲染。
- 光标或选区命中的元素淡显原始标记以便就地编辑；点击已渲染的代码块/表格/图片等 widget 会自动进入源码编辑，任务项支持点击或空格键切换勾选。
- `Ctrl+/`（macOS 为 `⌘/`）或工具栏按钮在「软渲染 / 源码」间切换，偏好按笔记持久化，默认软渲染；源码 100% 原样保存与提交，Git 保真、全文搜索与 wiki 索引不受影响。
- 新增外部链接点击打开能力（仅允许 http/https 协议），链接/双链可在编辑区直接点击。
- 性能优化：保护区改为有序区间索引 + 二分查询，5000 行密集双链文档单次重算约 5ms，无明显卡顿。

## v0.9.0 — 2026-09-01

### 应用图标

- 重新设计应用图标：采用简约扁平风格，品牌蓝纯色圆角方底 + 白色几何 `N` 字标，移除原有的 Git 分支元素。
- 同步更新 Windows、macOS、iOS、Android 各平台全套图标。

## v0.8.0 — 2026-09-01

### 富文本代码块语言选择

- 代码块头部内嵌语言下拉（参考 Typora/Notion），点击即可从 37 种常见语言中选择，也可切回「自动检测」。
- 语言切换即时生效并随笔记保存，Markdown 互转时保留所选语言，兼容 `ts`、`js` 等常见别名。

## v0.7.0 — 2026-09-01

### 富文本代码块语法高亮

- 富文本编辑器代码块接入 Lowlight（highlight.js）语法高亮，支持 37 种常见语言。
- 指定语言（如 ` ```ts `）按语言着色，未指定语言时自动检测。
- 代码块顶部显示语言徽标，配色与 Markdown 预览共用同一套语义色并随主题切换。

## v0.6.4 — 2026-09-01

### 缺陷修复

- 笔记列表和目录树隐藏 `.md` / `.ainote` 后缀。
- 恢复 Markdown 笔记的 `M` 图标，富文本笔记使用独立图标。
- 修复富文本笔记打开后内容丢失的问题。

## v0.6.3 — 2026-09-01

### 发布修复

- 补齐保存失败重试文案和 Rust 锁定版本，确保发布构建与本地版本一致。

## v0.6.2 — 2026-09-01

### 编辑体验优化

- 自动保存改为停止输入 3 秒后写入本地文件。
- 工作区空闲 15 分钟后批量生成 `note: auto commit`。
- 移除编辑器常驻保存按钮，保留 Cmd/Ctrl+S 快捷保存与失败重试。
- 笔记列表和详情隐藏 `.md` / `.ainote` 后缀；富文本笔记使用独立图标。

## v0.6.1 — 2026-09-01

### 富文本与 Markdown 互转

- 新增「一键转换笔记类型」：富文本工具栏「转换为 Markdown」、Markdown 顶部栏「转换为富文本」，转换后自动提交 Git 并打开新类型笔记。
- 转换走原子命令（`convert_note`）：写新扩展名文件后删除旧文件；内容由前端即时生成（富文本经 `tiptap-markdown`，Markdown 经 TipTap 解析）。
- 新增转换纯函数测试与 Rust 转换仓库测试。

## v0.6.0 — 2026-09-01

### 真富文本编辑（.ainote）

- 新增「真富文本」笔记类型：新建时可选 Markdown / 富文本，富文本以 TipTap JSON（`.ainote`）存储并走 Git 版本化。
- 富文本所见即所得编辑器：标题、加粗、斜体、删除线、行内代码、引用、无序/有序/任务列表、代码块、分割线。
- 图片导入到仓库 `assets/`，存仓库相对路径，跨设备可移植；3×3 表格插入、列宽拖拽与删除表格。
- `[[双链]]` 与 `#标签` 可视化 mark，渲染为可点击元素：双链跳转目标笔记，标签跳转侧边栏标签索引。
- 斜杠命令 `/`：输入弹出命令菜单，支持标题/列表/任务/引用/代码块/表格/分割线/行内格式，键盘上下选择、回车执行。
- 选中文本气泡菜单：块级与行级格式一键切换。
- Markdown 互转导出：富文本内容可复制为 Markdown / 粘贴 Markdown 导入（`tiptap-markdown`）。

### 工程质量

- 富文本索引走双管道：Rust 提取 TipTap JSON 纯文本，富文本笔记进入全文搜索、标签与双链索引。
- 新增斜杠命令过滤、标签/双链 mark 等纯函数测试，工作区标签跳转状态覆盖用例。

## v0.5.3 — 2026-09-01

### Markdown 编辑与预览

- 增加经典、纸张、夜航、森林四套编辑器与预览主题。
- 主题可从编辑器工具栏即时切换，并持久化到本地。
- 主题同时覆盖 CodeMirror、代码块、Callout、表格、链接和分栏预览。

## v0.5.2 — 2026-09-01

### 桌面窗口体验

- 修复隐藏标题栏模式下无法从顶部空白区域拖动窗口的问题。
- 左侧功能导航栏由 88px 收窄至 72px，在保留操作热区的同时增加内容空间。

## v0.5.1 — 2026-09-01

### Markdown 编辑与预览

- 修复编辑/预览分栏模式持续抖动的问题。
- 滚动位置持久化不再触发重复渲染，拖拽分栏比例时保持滚动状态稳定。

## v0.5.0 — 2026-09-01

### Markdown 编辑与预览

- 增加 `[[双链]]` 笔记目标补全和 `#标签` 自动补全。
- 预览中区分已解析与未解析双链，并为未解析目标提供明确状态提示。
- 反向链接展示来源标题、路径和引用上下文片段。
- 按仓库与笔记记忆编辑/分栏/预览模式、分栏比例和滚动位置。
- Cmd/Ctrl+K 命令面板支持切换视图模式和插入 Callout。

### 工程质量

- 双链索引提供行级上下文，前后端 DTO 保持类型一致。
- 新增编辑器偏好和 Callout 插入纯函数测试。
- 保持 Tauri updater 签名校验和 Markdown 原始 HTML 安全边界。
