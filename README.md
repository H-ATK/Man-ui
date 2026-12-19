# Man-ui-application

Man 语言的独立**应用开发 UI 库**（U1/U2；原名 `Man-ui` / 本地目录 `Man语言ui库`）。

## 定位

- 本仓库 = **应用开发用 UI 库**；GitHub `H-ATK/Man-ui-application`；本地 `C:\Users\20823\Desktop\Man语言ui库`；
- **系统 UI 库另仓：`H-ATK/Man-ui-pure-system`**（系统 UI / 桌面壳 / 合成器 / U3/U4 等不在本仓库；本地 `C:\Users\20823\Desktop\pure系统ui库`（已初始化））；**嵌入式 UI 库另仓：`H-ATK/Man-ui-embedded`**（本地 `C:\Users\20823\Desktop\embedded系统ui库`，2026-12-19 建）；
- 应用、编辑器、语言仓库都**只依赖发布包**，不复制源码、不用路径依赖；
- 先跑 host backend（Windows/Linux），不等待系统合成器；
- 最终核心用 Man 写，Rust 只允许 `prototype/` 或平台薄 shim；
- 应用/系统/嵌入式 UI **三仓**独立维护：不互相复制源码；需要共享的纯底层契约以后按明确约定/发布包处理（`Man-ui-core` 未建、按需）。

## 开工先读

1. `C:\Users\20823\Desktop\Man语言ui库-开发规划清单.md`（应用 UI 部分；系统 UI 另仓规划为准）
2. 本仓库 `AGENTS.md`
3. `C:\Users\20823\Desktop\Man语言设计文档\17-路线图、里程碑与验收.md` 的 U 轨道
4. `C:\Users\20823\Desktop\Pure系统设计文档\系统设计路径.md` 的 UI/系统边界

## 当前状态

- 仓库只有 `AGENTS.md` / `README.md` / 环境脚本；
- U1/U2 源码尚未开始；
- U0（契约/骨架/测试 harness）是下一步；
- U0 契约草案：`docs/backend-contract.md`（帧生命周期、伤害区、IME/字体、backend trait）。
- U1 要等语言 L8 的 `String`/`Vec`/`Result`/`?`/切片可用；
- U3/U4（系统 UI/桌面壳/合成器）归**系统 UI 仓库 `Man-ui-pure-system`**；嵌入式显示/HMI 归**嵌入式 UI 仓库 `Man-ui-embedded`**，均不在本仓库。
