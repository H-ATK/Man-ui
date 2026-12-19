# AGENTS.md — Man-ui-application（应用 + 编辑器 UI 库）

> **Gate-E 顺序（2026-12-19 审查）**：U0→U1→U2（含编辑器 E0 P0 MU-REQ）→E0；完整 U5 无障碍依赖 U3（Gate-S 后），与 Gate-E E5 冲突——已确认（2026-12-19 用户“按你的建议来”，ED-53）：Gate-E E5 只验 U2 最小 a11y、完整 U5 后置 Gate-E 后；驱动/嵌入式/Pure 不属本仓；本仓实现属 Gate-E 内（Gate-L 前只文档）；Gate-E 前不写驱动/嵌入式/Pure。

> **📢 2026-12-19 规划清单已入项目仓**：本仓规划在 `docs\Man应用ui库-开发规划清单.md`；编辑器 UI 需求在 `docs\editor-ui-requirements.md`；旧 Desktop 根路径、`workspace/design/ui` 镜像已失效。完整迁移表见 `Man语言开发\AGENTS.md` 顶部公告。

> 你在这个目录里只写 **Man 语言应用 + 编辑器 UI 库源码**：`C:\Users\20823\Desktop\Man应用ui库`（GitHub `H-ATK/Man-ui-application`，实现 U1/U2；应用/编辑器用）。**编辑器 UI 库已合并入本仓（2026-12-19，ED-52）**：编辑器 UI 需求/专用控件见 `docs/editor-ui-requirements.md`；编辑器仓库只保留编辑器产品/工作台集成，不写 UI 库、不另立编辑器 UI 仓。**系统 UI 库另仓：`H-ATK/Man-ui-pure-system`；嵌入式 UI 库另仓：`H-ATK/Man-ui-embedded`（本地 `embedded系统ui库`）——均不在本仓库**。本仓库=应用+编辑器 UI。
> 设计依据：`C:\Users\20823\Desktop\Man语言开发\设计文档\`（语言/标准库契约）+ `C:\Users\20823\Desktop\Pure系统开发\设计文档\系统设计路径.md`（U 轨道与边界）+ 本仓库自己的设计文档；**编辑器 UI：`docs/editor-ui-requirements.md`（合并后单一来源）+ `Man编辑器开发\设计文档/06`（集成/架构上下文）**。
> **应用 UI 库已从系统仓库 `Pure系统开发\ui\` 独立出来**：本目录是**应用 + 编辑器 UI 库**仓库；**系统 UI 库另仓 `Man-ui-pure-system`（系统 UI/桌面壳/合成器/U3/U4 不放进本仓库）；嵌入式 UI 库另仓 `Man-ui-embedded`（嵌入式显示/HMI 不放进本仓库）**；系统/编辑器/应用只依赖对应发布物，**不得把本仓库源码复制/链接进任何产品**。
>
> **开工第一件事**：读 `C:\Users\20823\Desktop\Man应用ui库\docs\Man应用ui库-开发规划清单.md`（**应用 + 编辑器 UI** 的 U0–U2、MVP 控件、编辑器 UI 需求、测试/性能/发布/协作流程；系统 UI 部分以另仓规划为准）与 `docs/editor-ui-requirements.md`；按清单顺序做，不跳步。
>
> **顺序（D72 严格串行）**：语言 Gate-L（1.0+L8+L9+L9.5）通过后才开 U0；U1 用 Gate-L 内的 `String`/`Vec`/`Result`/`?`/切片；U2 再进控件/文本/host backend。语言未过 Gate-L 前只读文档、不写代码。

## 🧹 轮末清理测试孤儿进程（强制；2026-12-15 用户要求）

> **每轮结束时必须把测试时启动的孤儿程序关掉**；否则残留进程会持续占用 CPU/GPU/内存。**未清理 = 本轮未完成，不得进入下一轮。**

- **检查**：本轮测试启动的 `lanc`（含 lsp/dap/run 子进程）、UI 测试 harness、渲染/截图/benchmark/demo 进程、测试用浏览器/Electron/WebView 原型进程、QEMU（若测试用到）、后台 `powershell`/`cmd`/`sh` 脚本、DSH 后台作业，全部收尾。
- **先查后杀**：
  ```powershell
  Get-CimInstance Win32_Process | Where-Object {
    $_.Name -match '^(lanc|qemu-system)' -or $_.CommandLine -match 'lanc-\d+|man-temp|man-ui|target\\debug'
  } | Select-Object ProcessId,ParentProcessId,Name,CreationDate,CommandLine | Format-List
  Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Id,ProcessName,CPU,StartTime
  ```
  核对命令行/路径/父进程后按 PID 清理：`Stop-Process -Id <pid> -Force`（必要时 `taskkill /PID <pid> /T /F`）；PowerShell 作业 `Get-Job | Stop-Job | Remove-Job`；DSH 后台作业 `job_kill`。
- **禁止**无差别按名杀：会误杀并行 AI、其他项目或用户程序；拿不准先报告 PID/命令行，不杀别人正在跑的测试。
- **测试写法**：不 detach；超时/看门狗；`try/finally` 或 trap 回收子进程树；测试服务/LSP/DAP 管道显式关闭；QEMU 超时并回收；临时目录/截图/基准产物清理；不要用孤儿进程当常驻服务。
- **收尾证据**：轮次汇报写清理前后候选进程数、已杀 PID/名称/原因、确认无本仓库测试孤儿；清不掉就报告并阻塞下一轮。语言仓库 2026-12-15 曾发现 10 个孤儿 `a.out`（`lanc-*` 临时目录）持续占 CPU，已清理。

## 🧭 版本口径与 1.0 范围（2026-12-15，用户明确；D82）

- **当前没有任何已发布版本**；当前开发主线=未来 1.0 本体；1.0 未发布。
- **1.0 语言本体 = Gate-L 全部内容**（1.0 门 + L8 + L9 + L9.5 + GL-08/09/10 + 手册 + dogfood + 契约生成）；**L8/L9/L9.5 是 1.0 必选，不是 1.x 可选**。
- 1.0 **采用承诺**仍只覆盖内核/驱动/裸机；UI 库是编辑器产品的一部分。NLL、宏/L10、完整 std、async 库、服务器、本地 AI、GPU/加速器、认证 = **1.x 可选/非目标**。
- **不可逆核心一次性进 1.0；可选增量不进 1.0**。U0 等 Gate-L；**Gate-L 未过不写 UI 库代码**（D72）。

## 🌐 GitHub 同步（开发期强制，2026-12-12）

- **仓库**：`https://github.com/H-ATK/Man-ui-application.git`（应用开发 UI 库；SHA-256 对象格式；不要用 SHA-1 重新 init）。
- **本机网络**：`github.com:443` 被网络阻断，`origin` 已改为 SSH 别名 `gh-man-ui`（`ssh.github.com:443` + deploy key）；**不要改回 HTTPS**。
- 改完源码后运行：`powershell -NoProfile -ExecutionPolicy Bypass -File scripts\github-sync.ps1 -Message "..."`；只推 `main`。
- **只提交**：项目源码（文本）。
- **产物不入库**：用 `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\publish-artifacts.ps1` 发到 GitHub Releases 的滚动 `dev-latest` 预发布（替换附件，不 bump 版本）。
- **不提交**：`dist/out/`、`target/`、`build/`、`node_modules/`、日志/临时文件、密钥、IDE 配置。
- **换行**：`.gitattributes` 统一 LF（`.cmd`/`.bat` 除外）。
- **不打版本 tag、不按每次变动发 Release、不 bump 版本号**（开发期）。
- 推送失败（认证/网络）→ 停下报告；不 force push、不改 remote、不重新 init。


## 🧰 开发工作区（D54）

- 本仓库提交全部源码/文档/测试/脚本/配置；`target/`、`build/`、`dist/out/` 等生成物不入库。
- **非项目文件**：临时测试文档、截图、笔记、一次性脚本、下载/解压内容、备份，一律放 `C:\Users\20823\Desktop\Man本地文件\`（大文件放 `Man大文件`）；**不要往项目目录加无关紧要的东西**。
- **不下载 LLVM**：依赖已安装的 Man 语言 full 包（含私有 LLVM/LLD）；运行 `环境准备\检查环境.ps1` 检查 `lanc`。
- 本仓库不需要大文件下载脚本；需要编译器时先装 Man，找不到 `lanc` 就停下报告。
## 🧠 编译器主从（D55）

- **主力/官方编译器 = stage0**：Man 语言 `lanc`（Rust `crates/`）；本项目的构建、编辑器、发布只认它。
- **自编译 = 秀肌肉/验证**：Man 写的 bootstrap 编译器只用于证明 Man 能自编译、固定点一致、暴露语言缺陷；**不得替换 `lanc`、不得作为默认**，产物不入库。
- 新关键字/特性先由 Man 语言 stage0 提供；本项目不自行改编译器。
- **规则同步**：改完本文件立即运行 `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\同步AI规则.ps1`。
## 硬规则

1. **最终实现语言是 Man。** Rust 只允许放 `prototype/` 或平台薄绑定（host backend 的 OS 调用），且必须在交付说明列出、在 U2/E5 前替换或明确为可替换 shim；**不得把 Rust 当最终 UI 核心**。
2. **源码边界**：只改本目录。不要写 `Man语言开发/`、`Man编辑器开发/`、`Pure系统开发/`、`Man编辑器开发\设计文档/`、`Man语言开发\设计文档/`。
3. **跨平台**：Windows x86_64/arm64、Linux x86_64/aarch64（macOS 不做）；平台差异集中在 `backend/`（host backend），控件/布局/主题跨平台一致。
4. **UI 库不绑定编译器**：不 import 编译器 crate、不读 AST；需要语言智能时由调用方（编辑器）通过 LSP/CLI 提供。
5. **只依赖发布物**：依赖 `lanc` 工具链与 Man 标准库（版本 pin）；应用/编辑器通过本仓库发布包（semver）使用应用 UI 库；**系统 UI 使用系统 UI 仓库的发布包，不依赖本仓库**。
6. **不复制源码**：不用 submodule/junction/`../` 路径依赖另一个产品。
7. **缺能力就停**：Man 缺 String/Vec/Result/?/dyn/闭包等（L8/L9）时，登记到语言路径（`Man语言开发\设计文档/19` 章 OQ），不要换语言绕过。

## 职责范围（应用 UI 库 U1/U2）

- **本仓库只负责应用开发 UI 库**：控件、布局、主题、文本渲染、输入/键盘/IME、剪贴板、拖放、DPI 缩放、字体回退、无障碍语义注入点。
- host backend：应用 UI 的窗口/输入/渲染/DPI/fontconfig 等 OS 集成；Windows 与 Linux 两套实现。
- 不负责：编辑器功能（项目/索引/LSP 客户端）、**系统 UI/桌面壳/合成器（U0/U3/U4 的系统部分，另开仓库）**、构建工具链。
- 对外接口：稳定本库发布包 API + 平台 backend 抽象；semver 版本化，破坏性变更需主版本。

## 开工前

```powershell
Get-Location
# 必须是 C:\Users\20823\Desktop\Man应用ui库
```

- 读 `Man语言开发\设计文档\README.md` 与 13 章（运行时/标准库）、17 章（U1/U2 时序）；
- 读 `Pure系统开发\设计文档\系统设计路径.md` §0.2 四产品边界、§9.1 U 轨道；
- 确认 `lanc` 版本；确认依赖的 Man 标准库版本。

## 交付说明

- 哪些文件是 Man；
- 哪些是 `prototype/` / platform shim 例外；
- 依赖的 `lanc` 版本；
- 应用/编辑器如何消费（发布包 semver）；系统 UI 另仓，不在本仓库交付；
- U1/U2 验收证据（跨平台、输入法/DPI、控件截图）。
