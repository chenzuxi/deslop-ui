# 字体、字号与图标

> 数字规格（默认/最小字号、放大比例）见 `accessibility.md §3`；本文件不重复抄数字。
> 依据：Apple HIG — Typography / SF Symbols（2026-12-31 核对）。

## 字号阶梯（去 AI 味规则 7）

- 全站字号收敛在 **3–4 档**（如 12 / 14 / 16 / 20），定义成 token 复用。
- 同一层级用同一档字号和字重；标题/正文/说明不随手放大缩小。
- 字号下限与 Dynamic Type 上限以 `accessibility.md §3` 为准。

## 系统文本样式（HIG 的做法）

- 系统文本样式把**字重、字号、行高**成套定义，并随 Dynamic Type 自动缩放。
- 优先用内置文本样式（iOS/iPadOS 文本样式名：Large Title、Title 1、Title 2、Title 3、Headline、Body、Callout、Subhead、Footnote、Caption 1、Caption 2）。
- 自定义字体也要实现 Dynamic Type 行为（随字号缩放、响应 Bold Text 等）。
- 用字重、字号、间距建立层级，不靠颜色堆叠或边框（配合去 AI 味规则 4）。
- 文案：用最少最准的词；中文/英文混排时统一处理空格与标点。

## 图标（去 AI 味规则 2 + HIG SF Symbols）

- 功能图标来自**同一套图标库**；统一**尺寸、线宽（stroke width）、风格**（线性或面性二选一）。
- **不用 emoji 当功能图标**。
- SF Symbols 的做法（可迁移到任何平台）：
  - 符号与 San Francisco 文字在**所有字重和尺寸**下自动对齐；
  - 9 个字重（从 ultralight 到 black）、3 个尺寸（small / medium / large）；
  - 渲染模式（monochrome、hierarchical、palette、multicolor）在同一界面内保持一致；
  - 选中态用颜色或填充区分，不靠换一套图标。
- 图标随字号一起缩放（Dynamic Type 下 SF Symbols 会自动缩放）。
- Web 落地示例：`svg { width: 16px; height: 16px; stroke-width: 1.75; }`，全站同一套；`aria-hidden` 用于纯装饰性图标，可交互图标要有可访问名称。

## 图标与文字对齐

- 图标与文字同字号体系对齐；用 flex 居中 + 固定 gap，避免各按钮图标位置飘。
- 图标不要单独承担无法用文字替代的关键信息（无障碍）。
