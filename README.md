# deslop-ui

去 AI 味 UI 与 Apple HIG 审查 skill：`SKILL.md` 做入口（触发条件 + 路由），细节拆到 `references/`，数字规格集中在 `references/accessibility.md`。

给 coding agent 用：把界面做得克制、真实、层级清楚，并在交付 UI 前逐项自查、逐项汇报。

## 触发场景

- 新建或修改任何可见 UI：网页、App、游戏界面、工具页面、落地页、弹窗、表单、表格、空状态
- 用户说界面「有 AI 味」「太模板」「不够高级」「不像真人做的」
- 交付 UI 前的自查与设计审查

## 内容结构

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 入口：何时启用、路由索引、审查流程、硬性规则、例外 |
| `references/deslop-rules.md` | 10 条去 AI 味规则：检查 → 错误做法 → 正确做法 → 通过标准 |
| `references/principles.md` | 八大设计原则审查：逐条给 符合 / 违反 / 不适用 + 证据 |
| `references/accessibility.md` | **唯一数字规格来源**：触控热区、对比度、字号、Dynamic Type、安全区、动效 |
| `references/materials-color.md` | Liquid Glass 材质分层、语义色、与「去装饰」规则的冲突处理 |
| `references/typography-symbols.md` | 字号阶梯、系统文本样式、SF Symbols / 图标统一 |
| `references/layout.md` | 安全区、布局稳定（scrollbar-gutter / aspect-ratio）、间距与层级 |
| `references/components.md` | 主按钮 / 危险操作 / 标签栏 / 工具栏 / 控件一致性 / 状态真实 / 数据诚实 |
| `references/review-checklist.md` | 交付前自查清单 + 汇报模板 |

## 核心判据

> 删掉这个效果后，信息有没有损失？没有就删。

## 安装

把本仓库目录放到 agent 的 skills 根目录下，保证 `SKILL.md` 在目录根部即可。

DeepSeek Harness：

```
~/.dsh/skills/deslop-ui/SKILL.md
~/.dsh/skills/deslop-ui/references/*.md
```

## 数字规格

所有数字规格（触控热区、对比度、字号、安全区等）只写在 `references/accessibility.md`；其他文件引用它、不重复抄数字。数值已对照 Apple Human Interface Guidelines 在线版核对（2026-12-31）；未核实的数值要求标注「未核实」并附官方链接，不凭记忆写规格。

## 依据

- Apple Human Interface Guidelines：<https://developer.apple.com/design/human-interface-guidelines/>
  （accessibility、materials、color、typography、layout、buttons、toolbars、tab-bars、sf-symbols、design-principles）
- WCAG 2.2 Understanding SC 1.4.11：<https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html>
- 去 AI 味 10 条规则：用户提供的素材
