---
name: deslop-ui
description: "去 AI 味 UI 与 Apple HIG 审查规范。新建或修改任何 UI（网页、App、游戏界面、工具页面、落地页）时启用；用户说界面「有 AI 味」「太模板」「不够高级」「不像真人做的」时启用；交付 UI 前逐项自查并汇报时启用。"
whenToUse: "新建或修改任何可见界面；用户抱怨界面有 AI 味 / 太模板 / 不够高级；交付 UI 前的自查与设计审查。"
---

# 去 AI 味 UI（deslop-ui）

AI 味的根源：**装饰代替功能、假装有数据、每个元素都想抢眼**。
真人做的界面是克制的：一个主按钮、统一的图标和字号、用留白和字重分层级、所有状态和数据都是真的。

一句话总判据：**删掉这个效果后，信息有没有损失？没有就删。**

## 何时启用

1. 新建或修改任何可见 UI —— 网页、App、游戏界面、工具页面、落地页、弹窗、表单、表格、空状态、邮件模板等。
2. 用户说界面「有 AI 味」「太模板」「不够高级」「不像真人做的」「太花哨」。
3. 交付 UI 前（写完代码、看过预览/截图后）的自查；或对界面做设计审查时。

## 路由索引：按任务读对应 references

| 你要做的事 | 读这个文件 |
|---|---|
| 按 10 条去 AI 味规则检查并修正界面 | `references/deslop-rules.md` |
| 逐条过八大设计原则，给符合 / 违反 / 不适用结论 | `references/principles.md` |
| 查任何数字规格（触控热区、对比度、字号、Dynamic Type、安全区） | `references/accessibility.md`（**唯一数字来源**） |
| 材质分层（Liquid Glass）、语义色、品牌渐变边界 | `references/materials-color.md` |
| 字号阶梯、文本样式、图标 / SF Symbols | `references/typography-symbols.md` |
| 安全区、布局跳动、间距与层级 | `references/layout.md` |
| 主按钮 / 危险操作 / 控件一致性 / 状态真实 / 数据诚实 / 标签栏 · 工具栏 | `references/components.md` |
| 交付前自查清单与汇报模板 | `references/review-checklist.md` |

## 审查流程

1. **读现状**：通读目标界面的代码/截图，列出所有装饰性样式、状态点、按钮、控件、数字与文案。
2. **过八大原则**（`principles.md`）：逐条给结论——符合 / 违反并指出具体元素 / 不适用 + 理由。
3. **过 10 条规则**（`deslop-rules.md`）：逐条检查并修正（检查 → 错误做法 → 正确做法 → 通过标准）。
4. **核对规格**（`accessibility.md`）：触控热区、对比度、字号、安全区逐项对照数字。
5. **交付前自查**（`review-checklist.md`）：逐项打勾并**逐项汇报**，附证据（文件:行 或 选择器），不得跳过。

## 数字与依据

- 具体数值、官方名称一律以 `references/accessibility.md` 的规格表为准；其他文件只引用、不重复抄数字。
- 数值要么查过官方资料，要么标注「未核实」并给出官方链接；**不凭记忆写规格**。

## 硬性规则

- 一组操作只有一个主按钮；**危险操作永远不做主按钮**。
- 状态指示与数据必须真实；没有真实数据不编造，也不摆 0+ / 0.0% / 0x 空占位。
- 玻璃质感（Liquid Glass）只用于控件层，不进内容层，不做装饰性发光卡片。
- 冲突时以「克制、真实、层级清楚」为准。

## 例外

- 游戏 UI、儿童向/卡通风格：可保留鲜艳配色和夸张造型，但仍守一个主按钮、图标统一、层级清楚、数据真实。
- 品牌色渐变承担品牌识别（logo、品牌 hero）可保留，不扩展到每个卡片/按钮。

## 依据

- Apple Human Interface Guidelines 在线版：accessibility、materials、color、typography、layout、buttons、toolbars、tab-bars、sf-symbols、design-principles（核对日期 2026-12-31；URL 见 `references/accessibility.md` 的来源一节）。
- 去 AI 味 10 条：用户提供的素材。
