# 编辑器 UI 需求（合并入 Man-ui-application）

> 仓库：`Man-ui-application`（本地 `Man应用ui库`）；2026-12-19 用户决定：**编辑器 UI 库合并入应用开发 UI 库**（ED-52）。
> 本文是**编辑器 UI 需求/编辑器专用控件的单一来源**，取自 `Man编辑器开发\设计文档/06-UI框架与man-ui集成.md` §3.5、§3.8（2026-12-19 迁移/合并）；编辑器 06 保留编辑器侧架构/集成/交互说明并指向本文。
> 范围：应用 **+ 编辑器** UI 库；实现属 `Man-ui-application`；编辑器仓库只保留编辑器产品/工作台集成，不写 UI 库、不另立编辑器 UI 仓；系统 UI=`Man-ui-pure-system`、嵌入式 UI=`Man-ui-embedded` 不受影响。
> 状态：设计/需求，未实现；Gate-L 未过，按 D72 不写代码；本文件不是实现/ABI 冻结承诺。
> **ED-53（2026-12-19 用户确认）**：Gate-E 的 E5 只验 **U2 最小 a11y**（role/name/键盘可达/焦点可见）；完整 U5 无障碍后置 Gate-E 后，不作为 Gate-E 前置；Gate-E 内顺序 U0→U1→U2→E0；U2 含 E0 P0 MU-REQ。
> 文中 `man-ui`/`Man应用ui库` 均指本仓 `Man-ui-application`；U1/U2 为应用 UI 库阶段；U3/U4 属系统 UI 另仓，不在本文件。

---

## A. 归属与迁移说明

- 编辑器 UI 需求、编辑器专用控件/工作台组件归本仓（UI 库 AI 实现、测试、发布）；编辑器 AI 消费发布包，不再另立编辑器 UI 库；
- 本文件是编辑器 UI 需求的规范来源；编辑器 06 的相同表格属于集成上下文/历史快照，若冲突以本仓 + 应用 UI 规划清单为准；
- 三 UI 仓：应用 UI（app+editor，本仓）、系统 UI（`Man-ui-pure-system`）、嵌入式 UI（`Man-ui-embedded`）；不复制、不混用；
- 本地目录保留 `Man应用ui库`（中文名）；GitHub `Man-ui-application`；不另建 `Man-editor-ui`/`Man-ui-editor` 仓；
- 编辑器 UI 需求/验收仍受 D72 与 Gate-L 约束；实现随 U1/U2 与编辑器 E0–E5 推进。

---

## B. 编辑器 UI 需求（原 06 §3.5）

#### 3.5.1 控件需求（MU-REQ-01..14）

| 编号 | 控件 | 编辑器需要的 API 形态（建议） | 必须的事件 | 性能/约束 | 优先级 | 状态 |
|---|---|---|---|---|---|---|
| MU-REQ-01 | **布局容器** `ui::layout::DockLayout` | `new(spec: LayoutSpec)`；`apply(spec)`；`insert(zone, PanelId, pos)`；`remove(PanelId)`；`set_splitter(zone, pm: u16)`；`set_zone_size(zone, pm)`；`hover_target() -> Option<DropZone>` | `layout_changed{zone, size_pm}`、`splitter_drag_start/move/end`、`drop_preview{zone}` | 单次布局重算 ≤ **2ms**；拖动分割时每帧只重算受影响子树；100 个 panel 仍 ≤2ms | P0 | ⬜ |
| MU-REQ-02 | **分割面板** `ui::layout::Split` | `new(axis, ratio_pm, min_a, min_b)`；`ratio()`；`set_ratio(pm)`；子控件 slot 两个 | `ratio_changed(pm)` | 4px 视觉 + 8px 命中区；拖动 60fps | P0 | ⬜ |
| MU-REQ-03 | **标签页** `ui::tabs::TabStrip` | `add(TabId, title, icon, tooltip)`；`close(TabId)`；`set_modified(TabId, bool)`；`select(TabId)`；`reorder(from,to)`；`overflow_menu()`；支持拖出成浮动/分屏 | `tab_selected`、`tab_close_requested`（可否决：未保存）、`tab_reordered`、`tab_detached{pos}` | 200 个 tab 仍 ≤1ms 重排；tab 宽 80–240px 自适应，超出滚动 | P0 | ⬜ |
| MU-REQ-04 | **树** `ui::tree::Tree` | 虚拟化：`set_rows(row_source: RowSource)`（**arena + 稳定 `RowId`**，按需查询；不持有 `Box`/闭包），数据源用 `&dyn RowSource` 或函数指针表；`expand/collapse(NodeId)`；`select`/`multi_select`；`scroll_to(NodeId)`；`filter(text)`；行内图标 + 右侧徽标（错误数） | `node_expanded`、`node_selected`、`node_activated`（双击/Enter）、`context_menu{node, pos}`、`filter_changed` | 10 万节点可展开（虚拟化，只实例化视口 ±20 行）；展开一帧 ≤4ms；**不允许**一次性 materialize 全树 | P0 | ⬜ |
| MU-REQ-05 | **表格** `ui::table::Table` | 列定义（宽/对齐/排序）、行数据源（**arena + 稳定 `RowId`**，`&dyn TableSource`/函数指针）、单元格自定义绘制钩子（函数指针或命令 ID）、可编辑单元格、行选择、列宽拖动与持久化 | `sort_changed`、`cell_edited`、`row_activated`、`column_resized` | 1 万行 ≤1ms/帧；列宽拖动 60fps | P1 | ⬜ |
| MU-REQ-06 | **文本输入（单行/多行）** | `text()`/`set_text`；光标/选区 API；`placeholder`；输入过滤（路径/数字）；`history`（命令面板用） | `text_changed`、`submit`、`cancel`、`selection_changed` | 击键 ≤2ms（单行）；支持 IME 组合（§3.6.2） | P0 | ⬜ |
| MU-REQ-07 | **代码编辑面** `ui::code::Editor` | 见 §3.8.1（文本引擎由 08 章提供；控件只负责视口/绘制/命中/光标/装饰层；装饰数据用 arena + 稳定 ID + `&dyn` 查询，不用闭包存储） | `caret_moved`、`selection_changed`、`scroll`、`edit{range, text}`、`ime_*`、`context_menu` | 见 §3.7 帧预算；10 万行可滚动；**支持装饰层叠加**；**IME/60fps 依赖 GL-08 host backend** | P0 | ⬜ |
| MU-REQ-08 | **菜单** `ui::menu::Menu` | 声明式：`MenuBar`（顶层项 + 子菜单 + 快捷键文本 + 勾选/禁用）；`ContextMenu` 同构；支持图标与分组分隔线 | `item_invoked(CommandId)`、`menu_opened`、`menu_closed` | 打开 ≤8ms（含快捷键文本布局）；键盘导航完备（↑↓←→/Enter/Esc/字母跳转） | P0 | ⬜ |
| MU-REQ-09 | **对话框** `ui::dialog` | `message(kind, text, buttons) -> Choice`；`confirm`；`prompt`；`custom(node, size, modal)`；`progress{text, cancel}`；**非阻塞**（事件/Msg 返回；不持有闭包/`Box`） | `dialog_closed(choice)`、`dialog_cancelled` | 窗口级模态；`Esc` = 取消；焦点陷阱；打开 ≤16ms | P0 | ⬜ |
| MU-REQ-10 | **toast** `ui::toast` | `show(kind, text, actions, timeout_ms)`；可堆叠（最多 5 条，超出合并计数）；位置右下；可手动关闭 | `toast_action(action_id)`、`toast_dismissed` | 出现/消失 ≤150ms；**不夺焦点**；同 key 合并（如"保存成功"连发只留一条） | P0 | ⬜ |
| MU-REQ-11 | **tooltip** `ui::tooltip` | `set(node, text, shortcut)`；延迟 500ms；跟随键盘焦点；富文本（两行：说明 + 快捷键） | `tooltip_shown` | 显示 ≤8ms；不遮挡被指控件；屏幕边缘自动翻转 | P0 | ⬜ |
| MU-REQ-12 | **滚动条** `ui::scroll` | 垂直/水平；`set_range(content, viewport, offset)`；`scroll_to`；平滑滚动开关；细条 8px/悬停 12px | `scroll{dx,dy}`、`scroll_end` | 滚动 60fps；**必须支持"滚动锚定"**（编辑时内容不跳） | P0 | ⬜ |
| MU-REQ-13 | **状态栏** `ui::status::Bar` | `add_item(slot, widget)`；文本/图标/进度三种；点击触发命令；tooltip | `item_clicked(id)` | 更新 ≤1ms；**禁止**每帧重排（只在内容变化时） | P1 | ⬜ |
| MU-REQ-14 | **dock / 浮动窗口** | 见 §3.3；`float(panel, rect)`、`dock(panel, zone, pos)`、`drag_preview(zone)` | `panel_docked`、`panel_floated`、`panel_closed` | 拖动 60fps；无闪烁（双缓冲） | P1 | ⬜ |

#### 3.5.2 基础能力需求（MU-REQ-15..22）

| 编号 | 能力 | 编辑器需要什么 | 约束 | 优先级 | 状态 |
|---|---|---|---|---|---|
| MU-REQ-15 | **主题/样式** | token 表注入（`Theme` 对象）+ `theme_changed` 事件；按 token 取色/字号/间距；**不重启热切换** | 切换 ≤50ms；见 07 章 | P0 | ⬜ |
| MU-REQ-16 | **图标** | 按 `IconId` + 尺寸（16/20/24）+ 状态（normal/hover/selected/disabled）取图标；单色图标可染 `ui.icon.fg` | 无平台图标依赖（HC：不用 shell32/GTK theme icon）；见 07 §3.8 | P0 | ⬜ |
| MU-REQ-17 | **绘制原语** | 矩形/圆角/线/文本 run/图片/裁剪/透明度；**设备像素对齐**；离屏缓冲 | 一次 `paint` 回调内完成，别在绘制里分配 | P0 | ⬜ |
| MU-REQ-18 | **字体/文本布局** | 字体栈加载、按 run 断行、CJK 回退、字形缓存、`measure(text)`、`caret_rect` | 首帧字体加载 ≤50ms；见 §3.7.3 | P0 | ⬜ |
| MU-REQ-19 | **剪贴板** | 读/写 text/plain（UTF-8 与平台换行转换）；变更通知（外部复制影响 Paste 可用态） | 大文本 10MB 不阻塞 UI（异步） | P1 | ⬜ |
| MU-REQ-20 | **IME** | 组合事件 + preedit 文本 + caret 屏幕矩形 + 候选窗定位；平台后端封装（Windows IMM32/TSF、Linux fcitx/ibus）；**host backend 依赖 GL-08** | 见 §3.6.2；**必须**能取消组合（`Esc`）；**中文 IME 是 U2 P0 门**（man-ui v1.1） | P0 | ⬜ |
| MU-REQ-21 | **拖放** | 窗口级 drop target（文件/文本/内部 drag payload）；拖拽源（tab/panel/文本） | Windows OLE `IDropTarget`；X11 XDND；Wayland `wl_data_device` | P1 | ⬜ |
| MU-REQ-22 | **无障碍** | 角色/名字/状态/动作暴露（UIA / AT-SPI2）；焦点顺序；屏幕阅读器播报 API | 见 §3.6.8；**E5 前必须有**（HC-04 的"无障碍"）；最小集 U2、完整版 U5 | P1（最小）/P2（完整） | ⬜ |

#### 3.5.3 对 man-ui 的**非功能**要求

| # | 要求 | 判据 |
|---|---|---|
| N-1 | 控件**不得**直接读全局状态/单例 | 所有输入走参数或注入的 `Context`；否则多窗口/测试不可行 |
| N-2 | 控件**不得**在 `paint` 里分配堆内存 | code review + 分配计数断点（E5 后） |
| N-3 | 事件处理**不得**阻塞 >8ms | 超时日志 + 采样断言（§3.7 表） |
| N-4 | 所有尺寸用**逻辑像素**，绘制前统一乘 scale | DPI 测试（§6） |
| N-5 | API 版本化（semver），破坏性变更在 `man-ui` 变更日志标注；当前无 registry/semver 发布（GAP-09/11）→ 先 dev-latest/tarball + `mans.lock` | 编辑器 `mans.toml` 固定次版本范围（registry 就绪后） |
| N-6 | 每个控件有**最小可用测试宿主**（离屏绘制 + 事件注入） | 否则编辑器侧 UI 自动化无法写（18 章，外部 harness） |
| N-7 | **core portable/no_std**：`core/layout/events/render/text/theme` 不得出现 `fs`/`thread`/`time`/OS 句柄；只依赖语言 core 子集 + arena/allocator + `PlatformSpec`（GAP-20） | `--freestanding` 构建通过；应用 UI core 可移植（系统 UI 是否复用另定） |
| N-8 | **资源生命周期显式**：字体/纹理/窗口资源 `init → use → close/deinit` 成对；GL-04a 未收口前不依赖自动 Drop | 泄漏测试 + 评审；GAP-06 |
| N-9 | 控件与数据源**不拥有对方内存**：arena + 稳定 ID；无 `Box`、无用户泛型（GAP-05）、无 `Box<dyn Fn>` | API 评审 + 源码扫描 |

---

## C. 编辑器专用控件（原 06 §3.8）

### 3.8 编辑器专用控件

#### 3.8.1 代码编辑面（装配清单）

> 文本引擎（rope/piece table/undo/多光标数据）在 **08 章**；本节只定义"面"上要挂什么。

| 挂载点 | 内容 | 数据来源 | 状态 |
|---|---|---|---|
| 文本绘制 | 可视行 + 装饰层（09 章） | 08 章文本模型 | ⬜ |
| caret | 主光标 + 多光标（最多 200 个，超出提示） | 08 章 | ⬜ |
| 选区 | 矩形选择（`Alt+拖动`）、多选区、列选择 | 08 章 | ⬜ |
| 行号 gutter | 行号（宽随位数自适应，最小 48px）、折叠标记、断点、诊断标记、VCS 标记⬜ | 08/09/12 章 | ⬜ |
| 折叠 | 折叠区间：**LSP `foldingRange` 优先**；无 LSP 时用**括号配对的词法启发式**，并在设置里标明"启发式" | LSP / 词法 | ⬜ |
| 高亮 | 见 09 章 | 09 章 | ⬜ |
| minimap | 80–120px，按 token 色画缩略；视口框可拖；>2 万行自动关 | 09 章 token | ⬜ |
| 缩进参考线 | 每 4 列一条，`ui.editor.indent-guide.fg` | 08 章 | ⬜ |
| 空白符 | 空格点/制表符箭头（默认关） | 08 章 | ⬜ |
| 拼写检查 | **关闭且不实现**（标识符不是自然语言；避免误报） | — | ✅ 不做（设计决定） |
| 悬停 | hover（LSP 有则显示，无则只显示"Ctrl+单击跳转定义"提示） | 11 章 | ⬜ |
| 上下文菜单 | 剪切/复制/粘贴/格式化/查找/跳转/重构（有的命令才显示） | 10 章 | ⬜ |
| 拖放 | 文本移动/复制（§3.6.4） | — | ⬜ |

#### 3.8.2 diff 视图

| 项 | 规则 |
|---|---|
| 模式 | 并排（side-by-side）默认；统一（unified）可切 |
| 数据源 | 两个文本（v1：工作区文件 vs 另一文件/粘贴内容）；VCS diff ⬜（等 14 章索引与 VCS 支持） |
| 行对齐 | 基于行 diff（LCS/Myers），空白差异可选忽略 |
| 颜色 | 见 07 §3.4.1（`ui.diff.*`）；**新增行**仅背景色，不改进前景 |
| 交互 | 同步滚动（可关）、跳转上/下一处差异（`F7`/`Shift+F7`）、从 diff 复制 |
| 性能 | 1 万行 diff 计算 ≤300ms（后台线程），>5 万行走"仅统计 + 按需展开" |

#### 3.8.3 搜索与替换

| 项 | 规则 |
|---|---|
| 范围 | 当前文件（默认）、选区、整个工作区（⬜ 需索引/ripgrep 等价物） |
| 选项 | 区分大小写、全词、正则（**RE2 子集**，避免回溯爆炸）、保留大小写替换 |
| 交互 | `Ctrl+F` / `Ctrl+H` / `F3` / `Shift+F3`；`Enter` 下一个、`Shift+Enter` 上一个；`Esc` 关闭并回编辑器 |
| 显示 | 命中数 "3/17"；无命中红框 + 状态；正则非法 → 输入框下方错误（不弹窗） |
| 性能 | 1 万行文件首次搜索 ≤20ms；输入防抖 120ms；后台可取消（换关键词即取消） |
| 全项目替换 | **必须**先预览（diff 列表）+ 确认；不允许无声批量替换（19 章） |

#### 3.8.4 问题列表（Problems）

| 列 | 内容 |
|---|---|
| 级别图标 | error/warning（info 只有 LSP 有时） |
| 文件:行:列 | 可点击跳转 |
| 消息 | 单行截断 + tooltip 全文 + help |
| 来源 | `lanc`（LSP）/ 构建输出解析（13 章）/ 索引 |
| 分组 | 按文件（默认）/ 按严重级 / 按规则码 |
| 过滤 | 文本过滤 + 级别过滤；"只显示当前文件"开关 |
| 性能 | 5000 条诊断列表虚拟化，滚动 60fps；批量更新合并为一次重排 |

#### 3.8.5 终端面板

| 项 | 规则 |
|---|---|
| 实现 | 终端仿真在编辑器侧（Man），**PTY 由 host backend 提供**（ConPTY / `posix_openpt`） |
| Shell | Windows：PowerShell 7 → Windows PowerShell → `cmd`（探测顺序，可配）；Linux：`$SHELL` → `/bin/bash` → `/bin/sh`；**不假设 `sh`**（HC-04） |
| 能力 | ANSI 颜色（16/256/truecolor）、光标控制、滚动缓冲 1 万行、复制粘贴、清屏、重启 |
| 不是 | 不是 IDE 的构建通道（构建走 CLI 任务，13 章）；终端崩溃不影响编辑器 |
| 性能 | 输出 1MB/s 不卡（批量刷新，16ms 合帧）；滚动 60fps |

#### 3.8.6 大纲与面包屑

| 项 | 规则 |
|---|---|
| 大纲（Structure） | **LSP `documentSymbol` 优先**（⬜ 语言侧未实现）；无 LSP 时用**词法级**顶层声明列表（`fn`/`struct`/`enum`/`const`/`static`/`mod` + 属性），UI 标注"（词法）"，点击跳到声明行 |
| 面包屑 | 同上数据源；显示 `文件 › 类型 › 函数`；点击弹同层兄弟列表 |
| 刷新 | 编辑防抖 300ms + LSP 结果到达时覆盖；不阻塞输入 |
| 禁止 | 为了大纲/面包屑在编辑器里解析类型/作用域（HC-07） |

#### 3.8.7 状态栏字段（顺序固定）

`行:列` │ `选区 (n 行/字符)` │ `编码 UTF-8` │ `换行 CRLF/LF` │ `Man` │ `lanc 版本` │ `LSP ●/◐/○` │ `⚠ n ✖ m` │ `target: host/freestanding` │ `索引 ◐`

| 字段 | 交互 | 数据源 |
|---|---|---|
| 行:列 | 点击 → 跳到行对话框 | 08 章 |
| 编码 | 点击 → 换编码菜单（重载/转换） | 08 章 |
| 换行 | 点击 → CRLF/LF/自动 | 08 章 |
| `lanc 版本` | 点击 → 显示版本/工具链/target（13 章） | CLI |
| `LSP ●` | 绿=就绪、黄=重启中、红=不可用；点击看日志/重启 | 11 章 |
| 诊断计数 | 点击 → 打开 Problems 并过滤该级别 | 11 章 |
| target | 点击 → 目标选择（host/freestanding/cdylib） | 13 章 |

---

## D. 合并后的执行约束

1. 编辑器专用控件（Dock/Split/TabStrip/Tree/Table/CodeEditor/Menu/Dialog/Toast/Tooltip/Scrollbar/StatusBar/Theme/Icon/Text/IME/Clipboard/DnD/A11y 等）由本仓按 U1/U2 阶段实现；编辑器侧只提 `MU-REQ`/验收，不复制控件/不写第二套 UI 库；
2. 需求优先级/阶段以本文件 + 编辑器 06 + 应用 UI 规划清单为准；P0/P1/P2 的调整需修订两者并记录；
3. 编辑器 UI 代码/测试/发布包在本仓；编辑器仓库只保留编辑器产品/工作台集成（布局/命令/功能/LSP/DAP 等）与对应用 UI 发布包的消费；
4. 任何“编辑器专属”与“通用应用”的组件边界如出现冲突：先保通用 API 的可复用性，编辑器专用能力以组合/上层封装实现；禁止复制源码进编辑器仓；
5. 系统 UI、嵌入式 UI 不消费本文；编辑器的 UI 需求不得进 `Man-ui-pure-system`/`Man-ui-embedded`；
6. 本地 `Man应用ui库` 项目即本仓工作副本；GitHub `Man-ui-application`；不同步/不另建第二个编辑器 UI 项目。

> 迁移/合并记录：2026-12-19 ED-52；原编辑器 06 §3.5/§3.8 需求合并至本仓；编辑器 06 保留集成/架构并引用本仓。未改变 D72，不构成实现承诺。
