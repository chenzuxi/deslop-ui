# 布局：安全区、稳定性与层级

> 数字（触控间距、tvOS 安全区）见 `accessibility.md §1 / §4`；本文件不重复抄数字。
> 依据：HIG — Layout 与去 AI 味规则 3、4（2026-12-31 核对）。

## 安全区

- 安全区 = 窗口里未被硬件特性或其他视图（工具栏、标签栏、状态栏）覆盖的区域（HIG Layout 定义）。
- 内容避开灵动岛、状态栏、工具栏、标签栏等系统区域，不被遮挡。
- 使用系统提供的安全区 / 布局参考线，不要手写固定像素去硬顶。
- Web 落地：`padding: env(safe-area-inset-top) env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)`。
- tvOS 的主内容留边数值见 `accessibility.md §4`。

## 布局稳定（去 AI 味规则 3）

- `html { scrollbar-gutter: stable; }`（或等价的预留滚动条方案）；滚动条出现/消失时内容不横移。
- 图片/视频/iframe 预留尺寸：`width`/`height` 属性或 CSS `aspect-ratio`；异步内容用同尺寸的骨架屏占位。
- 占位尺寸必须与真实内容一致（骨架屏→内容的切换不能跳）。
- 字体加载避免跳动：`font-display: swap` / `optional` 按场景选择，并对关键区域预留尺寸。
- 切换 tab / 筛选项 / 加载前后，布局不跳动。

## 间距与层级（去 AI 味规则 4）

- 层级优先用**间距（留白分组）、字重、字号**表达，而不是加边框、加背景色块。
- 禁止「卡片里套卡片、框套框」；一屏内边框越少越好。
- 分组间距建议 16–24px（同一设计系统内保持一致）；分组内元素间距更小，形成呼吸感。
- 分隔线最多一条 `1px solid var(--border)`；能用对齐和间距说清的，不画线。
- 控件之间的可点间距见 `accessibility.md §1`（有 bezel 约 12 pt、无 bezel 约 24 pt）。

## 适配

- 尊重系统安全区、边距与参考线；旋转、改窗口大小、换设备后布局仍保持熟悉、可预期。
- 用弹性布局（flex/grid）+ 约束，而不是写死坐标；让内容自适应不同字号（Dynamic Type）和窗口宽度。
- 文字放大到最大辅助功能字号时，布局不截断、不重叠、关键操作仍可达。
