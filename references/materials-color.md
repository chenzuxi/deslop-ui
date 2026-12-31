# 材质分层（Liquid Glass）与颜色

> 依据：Apple HIG — Materials / Color（https://developer.apple.com/design/human-interface-guidelines/materials、/color），2026-12-31 核对。

## Liquid Glass 材质分层

- **定位**：Liquid Glass 是**控件与导航元素**（标签栏、侧边栏、工具栏等）的功能层，浮在**内容层**之上；内容可以从下方透出，同时保持控件可读。它在视觉上把「功能元素」与「内容」分开。
- **不要把它用在内容层**：内容层用**标准材质**（如 app 背景）。例外：slider、toggle 这类瞬态交互控件在被激活时会呈现 Liquid Glass 外观，以强调可交互性。
- **少用**：只在最重要的功能性元素上用 Liquid Glass；系统控件会自动获得该外观。自定义控件上要克制，别到处用。
- **两种变体**：
  - **regular（默认）**：模糊并调整背景亮度以保持文字可读；有大量文字或重要文本的组件（alert、sidebar、popover）用 regular。
  - **clear**：高透，只用于浮在**视觉丰富背景**（照片、视频）上的组件。若底层内容较亮，可加一层 **35% 不透明度**的压暗层。
- **标准材质**（iOS/iPadOS 内容层）：ultra-thin、thin、regular、thick —— 越厚越不透明，对文字/细元素对比更好；越薄越透，更能保留上下文。
- **活力（vibrancy）层级**：label（默认，对比最高）→ secondaryLabel → tertiaryLabel → quaternaryLabel（最低）。**不要在 thin / ultraThin 材质上使用 quaternary**（对比太低）。填充同理：fill → secondaryFill → tertiaryFill。

## 颜色

- **用语义化系统色**：label、secondaryLabel、separator、systemBackground 等动态系统色按用途语义命名，自带浅色/深色/增强对比变体，自动适配。
- **不要硬编码系统色值**；**不要重新定义语义色含义**（例如把 separator 当文字色、把 secondaryLabel 当背景色）。
- 深浅两种外观都要验；即使只做单外观，也提供深浅两个变体，以适配 Liquid Glass 的自适应。
- 内容背景色彩丰富时，控件标签（工具栏、标签栏）用**单色**外观，或选对比足够的强调色，避免撞色。
- 不要只用颜色传达信息：配合形状、图标、文字（见 `accessibility.md §2`）。
- 优先系统色，其次自定义色板；自定义色板要补齐浅色、深色、增强对比三套变体。

## 与去 AI 味规则 1 的边界（冲突处理）

- **规则 1 要删的是「纯装饰」的发光/渐变**：卡片、按钮上没有信息作用的 glow、渐变、光晕都删。
- **Liquid Glass 的玻璃质感只用于控件层**，不是装饰：不要把每个卡片都做成发光玻璃——那正是规则 1 要去掉的 AI 味。
- **品牌色渐变**承担品牌识别（logo、品牌 hero）可保留，但不扩展到每个卡片、每个按钮。
- 冲突时以「**克制、真实、层级清楚**」为准：材质服务于功能分层，不服务于「显得高级」。
- 目标不是把界面做灰做无聊：强调色只用在真正重要的地方（主按钮、选中态、警告态）。
