# 规格表 —— 数字规格的唯一来源

> **本文件是整个 skill 里所有数字规格的唯一来源。** 其他 references 文件提到具体数值时，引用本表（写 `accessibility.md §N`），不重复抄写，避免前后矛盾。
>
> 依据：Apple Human Interface Guidelines 在线版（developer.apple.com/design/human-interface-guidelines，2026-12-31 核对）+ WCAG 2.2 AA。**没核对过的数值不写成规格**；要在文档里写「未核实」并给官方链接。

## §1 触控 / 点击热区（control size）

Apple HIG > Accessibility > Mobility > Offer sufficiently sized controls：

| 平台 | 默认控件尺寸 | 最小控件尺寸 |
|---|---|---|
| iOS, iPadOS | 44×44 pt | 28×28 pt |
| macOS | 28×28 pt | 20×20 pt |
| tvOS | 66×66 pt | 56×56 pt |
| visionOS | 60×60 pt | 28×28 pt |
| watchOS | 44×44 pt | 28×28 pt |

- **默认尺寸是设计目标；最小尺寸是绝对下限，不是设计目标。**
- 控件之间留足间距：有 bezel 的元素周围约 **12 pt** padding；无 bezel 的元素可见边缘周围约 **24 pt** padding（HIG 原文 "about 12 points" / "about 24 points"）。
- 落地：热区用 padding / 伪元素扩大，不放大视觉尺寸。Web 按 iOS/iPadOS 档取 44×44 CSS px 作为目标。

## §2 对比度（WCAG Level AA）

HIG 说明：Accessibility Inspector 以 WCAG Level AA 的下列数值作为对比度是否合格的判断依据（HIG > Accessibility > Vision > "Strive to meet color contrast minimum standards"）：

| 文本大小 | 字重 | 最低对比度 |
|---|---|---|
| 17 pt 及以下 | 全部 | 4.5 : 1 |
| 18 pt | 全部 | 3 : 1 |
| 全部 | Bold | 3 : 1 |

- **深色模式与浅色模式都要单独检查**；默认不达标时，至少在系统「增强对比度（Increase Contrast）」开启时提供更高对比方案。
- 非文本的 UI 组件 / 图形：WCAG 2.2 AA **SC 1.4.11 要求 3 : 1**（W3C 理解文档："Ensure meaningful visual cues achieve 3:1 against the background"）。
- 不要只靠颜色传达信息：配合形状、图标或文字（HIG Accessibility，绿勾/红叉例子）。
- 颜色本身优先用系统语义色（自带深/浅色与增强对比变体），见 `materials-color.md`。

## §3 字号与 Dynamic Type

自定义字号的默认值与最小值（HIG > Accessibility > Vision > Use recommended defaults for custom type sizes）：

| 平台 | 默认字号 | 最小字号 |
|---|---|---|
| iOS, iPadOS | 17 pt | 11 pt |
| macOS | 13 pt | 10 pt |
| tvOS | 29 pt | 23 pt |
| visionOS | 17 pt | 12 pt |
| watchOS | 16 pt | 12 pt |

- **放大文本**：理想情况支持把文字放大到至少 **200%**（watchOS 至少 140%）——HIG Accessibility："Ideally, give people the option to enlarge text by at least 200 percent (or 140 percent in watchOS apps)"。
- **优先用系统文本样式**（随 Dynamic Type 自动缩放），iOS/iPadOS 的文本样式名：Large Title、Title 1、Title 2、Title 3、Headline、Body、Callout、Subhead、Footnote、Caption 1、Caption 2（HIG Typography）。具体字号随 Dynamic Type 档位变化，不在这里抄表；需要时查官方 Typography 规格表。
- 自定义字体也要实现 Dynamic Type 行为；文字放大到最大辅助功能字号时仍需可读、可用。
- 图标随字号一起缩放（HIG：用 SF Symbols 会自动随 Dynamic Type 缩放）。
- 字号阶梯收敛在 3–4 档（去 AI 味规则 7），不随意放大缩小。

## §4 安全区（Safe area）

- **定义**（HIG Layout："A *safe area* defines the area within a window that isn't covered on the edge by a hardware feature or another view within the window, like a toolbar, tab bar, or status bar."）：安全区 = 窗口中未被硬件特性或其他视图（工具栏、标签栏、状态栏）覆盖的区域。
- 内容避开灵动岛（Dynamic Island）、状态栏、工具栏、标签栏等系统区域，不被遮挡。
- **tvOS 专属**：主内容距屏幕上下各 60 pt、左右各 80 pt（HIG Layout > tvOS）。
- Web 落地：`env(safe-area-inset-*)` 处理刘海/圆角安全区。

## §5 动效、声音与可及性

- **Reduce Motion（减弱动态效果）** 开启时：减少自动与重复动画，包括缩放、缩放式过渡和周边运动；可改为淡入淡出，收紧弹簧动画、让动画跟随手势、避免 z 轴深度动画（HIG Accessibility > Cognitive）。
- 避免滥用快速移动、闪烁动画（可能引起眩晕，严重时诱发癫痫）。
- 不要在没有控制的情况下自动播放音视频；让用户能控制播放（HIG Accessibility > Cognitive）。
- 音频信息配文字/字幕；音频提示配触觉或视觉反馈（HIG Accessibility > Hearing）。
- 时间受限的自动消失界面要谨慎：优先用显式操作关闭（HIG Accessibility > Cognitive）。

## §6 来源（核对日期 2026-12-31）

- Accessibility — https://developer.apple.com/design/human-interface-guidelines/accessibility
- Typography — https://developer.apple.com/design/human-interface-guidelines/typography
- Layout — https://developer.apple.com/design/human-interface-guidelines/layout
- Design principles — https://developer.apple.com/design/human-interface-guidelines/design-principles
- Materials — https://developer.apple.com/design/human-interface-guidelines/materials
- Color — https://developer.apple.com/design/human-interface-guidelines/color
- Buttons — https://developer.apple.com/design/human-interface-guidelines/buttons
- Toolbars — https://developer.apple.com/design/human-interface-guidelines/toolbars
- Tab bars — https://developer.apple.com/design/human-interface-guidelines/tab-bars
- SF Symbols — https://developer.apple.com/design/human-interface-guidelines/sf-symbols
- WCAG 2.2 Understanding SC 1.4.11 — https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html

**不确定的数值**：要么不写，要么明确标注「未核实」并附官方链接；不凭记忆报规格。
