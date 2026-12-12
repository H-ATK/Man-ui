# Man-ui

Man 语言的独立 UI 核心库（U1/U2）。

## 定位

- 源码只在本仓库（`Man语言ui库`，GitHub `H-ATK/Man-ui`）；
- 编辑器、Pure 系统、语言仓库都**只依赖发布包**，不复制源码、不用路径依赖；
- 先跑 host backend（Windows/Linux），不等待系统合成器；
- 最终核心用 Man 写，Rust 只允许 `prototype/` 或平台薄 shim。

## 开工先读

1. `C:\Users\20823\Desktop\Man语言ui库-开发规划清单.md`
2. 本仓库 `AGENTS.md`
3. `C:\Users\20823\Desktop\Man语言设计文档\17-路线图、里程碑与验收.md` 的 U 轨道
4. `C:\Users\20823\Desktop\Pure系统设计文档\系统设计路径.md` 的 UI/系统边界

## 当前状态

- 仓库只有 `AGENTS.md` / `README.md` / 环境脚本；
- U1/U2 源码尚未开始；
- U0（契约/骨架/测试 harness）是下一步；
- U0 契约草案：`docs/backend-contract.md`（帧生命周期、伤害区、IME/字体、backend trait）。
- U1 要等语言 L8 的 `String`/`Vec`/`Result`/`?`/切片可用；
- U3/U4 由系统侧实现，不在本仓库。
