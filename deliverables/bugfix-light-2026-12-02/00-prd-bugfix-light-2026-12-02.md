# MDnote 轻量 Bug 修复迭代 PRD（2026-12-02）

> 产品经理：元策（metago-pm）· 来源：用户 2026-12-02 报障 + 真机探针取证
> 范围：4 条报障中 3 条纳入（#1 / #2 / #4），#3 因无法复现关闭
> 状态：**待工程执行**；实现者不自验，验收由真人真机点测

---

## 一、迭代目标

修复 Mermaid 放大浮层的查看完整性、内联 HTML 标签兼容缺口，以及插件版状态栏长路径换行变形。三条均为**回归/体验修复**，不引入新功能，不动安全基线。

## 二、需求清单

| # | 需求 | 优先级 | 根因证据 | 验收标准（真人点测） |
|---|------|--------|----------|---------------------|
| R1 | 放大浮层高图/长图可完整查看（拖动方式） | P0 | `MermaidZoomOverlay.tsx:396-405` 平移钳制 ±1 视口 | 高图放大后能拖到顶部与底部；超宽图放大后能拖到左右两端；Reset 仍能复位 |
| R2 | mermaid 内联 HTML 标签兼容 | P1 | `mermaid-sanitize.ts:103-104` 白名单缺 u/font/small/code（`<br>` 探针证正常，非当前 bug） | 含 `<u>/<small>/<code>` 等标签的节点正常显示内容；`<br>` 在最新构建点测确认；安全回归通过 |
| R4 | 插件版长路径不换行、状态栏不变形 | P1 | `StatusBar.tsx:84-86` 走 `.file-path-text`；globals.css 未定义该类（仅 `.file-path-btn` 有 nowrap） | 插件版打开长路径文档，状态栏单行显示、省略号、高度仍为 28px；不影响桌面版 |

## 三、R1 详述：放大浮层拖动钳制

**现象**：点击图表放大后，若图较高，无法查看图下方内容且向上拉不动；横向同理，长图右侧看不到。

**根因（闭环）**：
- `MermaidZoomOverlay.tsx:396-405` 的 `onPointerMove` 把平移量钳制在 `±body.clientWidth/Height`（约 ±1 视口）。
- 图放大到 `MAX_SCALE=4` 后视觉尺寸远超视口，钳制导致边缘永远不可达。
- CSS `.preview-mermaid-zoom-body { overflow:hidden }`，溢出只能靠拖动查看，没有滚动兜底。

**需求定义**：
- 用户裁决 **1A**：保留拖动交互，放开平移边界，不引入滚轮滚动语义变更。
- 钳制边界应按「图的当前视觉尺寸 vs 视口」计算，允许把图任意边缘拖入视口，同时不允许把图完全拖出视口（拖不丢）。
- `Reset` 行为、锚点缩放几何模型（`MermaidZoomOverlay.tsx` 文件头公式）、双击切换不得回归。

**范围红线**：
- 不改滚轮缩放语义（用户明确选 1A，非 1C）。
- 不引入第三方 lightbox 依赖。

## 四、R2 详述：内联 HTML 标签兼容

**现象**：用户报「含 `<br>` 等 HTML 标签的图无法显示」，并附截图（2026-12-02 07:20）。

**截图实证**：
- 源码：`B -->|是| C[执<br>行]`（中文 + `<br>` 在方括号内、不带引号）。
- 预览：C 节点**只显示「执」**，「行」缺失，节点框按单行高度渲染。

**取证结论（真机探针 `qa-mermaid-tags-*`，两轮，推翻初判）**：

第一轮（通用标签矩阵）：
| 标签 | 真机结果 | 判定 |
|------|----------|------|
| `<br>` / `<br/>` | `<p>A<br>B</p>` | ✅ 正常换行 |
| `<b>` `<strong>` `<i>` `<em>` `<span>` `<sub>` `<sup>` `<a>` `<div>` | 标签存活 | ✅ 已支持 |
| `<u>` `<font color>` `<small>` `<code>` | 被剥成 `<p>AB</p>` | ❌ 内容丢失（白名单外） |

第二轮（**用户确切源码复现**）：
- 用截图逐字源码 `flowchart LR / A[开始] --> B{判断} / B -->|是| C[执<br>行] / …` 走真实 `renderMermaidSvg`（strict + 我方 sanitize）渲染并截图（`qa-mermaid-tags-user-case.png`）。
- 结果：**「执」「行」分两行正常显示，节点框自动加高** —— 与用户截图「只显示执」**不一致**。
- 即：**当前代码库（mermaid 11.17.2）已能正确渲染该 case**。用户截图很可能是**旧构建产物**（v0.5.0 前或缓存的旧 SVG）所见，非当前源码的缺陷。

- 源码依据：mermaid 11.17.2 `chunk-GMAD6QVW.mjs:281,290,635-636` 原生处理 `<br>`；`chunk-DU6HZSFF.mjs:5091-5100` strict 走 `removeScript()`（DOMPurify 默认清洗），不转义 `<br>`。
- 我方白名单：`mermaid-sanitize.ts:103-104` 只含 `b/i/em/strong/sub/sup/ul/ol/li/a/img`（另有 `br/span/div/p`）。

**⚠️ 结论修正（对 PM 与工程同样重要）**：`<br>` 不是当前版本的 bug，**不得为此改动 `securityLevel` 或重渲染逻辑**。R2 的可执行工作只剩下白名单补齐（下表）。用户截图的 `<br>` 现象需在新构建上**重新点测确认**——若新构建正常，该子项直接关闭。

**需求定义（用户裁决 2A = 安全评估 + 标签盘点）**：
- 补齐常见**无害内联标签**：`u`、`small`、`code`、`mark`、`del`、`s`、`kbd` 等（具体清单由工程按「无脚本执行面、无需新增危险属性」原则收敛）。
- `<font color="…">` 涉及 `color` 属性放行，单独评估；若风险不可控则**明确不支持**并在 UI 给出提示，不放宽安全策略。
- 不得扩展全局白名单 `src/lib/sanitize.ts`；只在 mermaid 专用独立第二实例（TB-01 方案 A+B）内调整。

**安全红线**：
- `securityLevel:'strict'` 保持不变；X10 验证结论不推翻。
- 不放开 `%%{init:…}%%` 降级；DOMPurify 三陷阱（KEEP_CONTENT=true / HTML_INTEGRATION_POINTS 传对象 / 不用 USE_PROFILES.svg）保持。
- 验收必须含 XSS 回归用例。

**待用户点测（阻塞 `<br>` 子项，不阻塞标签补齐）**：请在**最新构建**上用截图源码 `C[执<br>行]` 重新点测。若显示正常（探针预期），`<br>` 子项关闭；若仍只显示「执」，需提供所用产物版本号与构建时间——可能是产物未更新或另有 DOM 层裁切。截图源码已收到，不再需要补充。

## 五、R4 详述：插件版状态栏长路径换行

**现象**：插件版路径过长时，左下角路径换行，界面样式变形。

**根因（闭环）**：
- `StatusBar.tsx:84-86`：插件版（非 desktop）渲染 `<span className="file-path-text">`。
- `globals.css`：`.file-path-btn` 有 `white-space:nowrap / overflow:hidden / text-overflow:ellipsis / max-width:280px`；`.file-path-text` **完全无定义** → 长路径不换行 → 撑破 `.status-bar` 固定 `height:28px`。
- `truncatePath()`（`StatusBar.tsx:40-46`）按字符数截到 50，未随容器像素宽自适应（叠加因素）。

**需求定义**：
- 为 `.file-path-text` 补齐与 `.file-path-btn` 等效的单行省略样式，使长路径在状态栏内单行显示、超出省略号、状态栏高度稳定 28px。
- 桌面版行为（`file-path-btn` + Reveal in Finder）不得回归。
- tooltip 仍显示完整路径。

**范围红线**：只改插件版显示路径，不改截断策略的业务语义（中间截断保留）。

## 六、已关闭项

| # | 报障 | 处置 | 依据 |
|---|------|------|------|
| R3 | mermaid 嵌套内部不能控制横向/纵向 | 关闭，不开工 | 用户 2026-12-02 自述「也没复现出来」；无复现输入不臆测 |

## 七、验收约定（铁律）

- **实现者不自验**：验收由真人真机点测，AI 自检/脚本/E2E 均不代替。
- 双产物线：R1/R2 涉及桌面 + 插件（共享源码），R4 仅插件版；桌面装 arm64 DMG（见 MEMORY 装机条），插件走 clang 启动器 + Playwright Chromium 真机。
- 防假完成：报完成须带硬指标（tsc / 产物时间戳 / grep 关键标志），不信 "completed" 声明。
- R2 安全项须附 XSS 回归结果。
- 遗留债务：v0.5.0 的 `06` 验收报告仍欠，本轮点测后同步补齐。

## 八、数据来源

- 源码：`MermaidZoomOverlay.tsx` / `StatusBar.tsx` / `globals.css` / `mermaid-renderer.ts` / `mermaid-sanitize.ts`
- mermaid 11.17.2 包内源码：`chunk-GMAD6QVW.mjs` / `chunk-DU6HZSFF.mjs` / `config.type.d.ts`
- 真机探针：`qa-mermaid-tags-harness.html` + `qa-mermaid-tags.vite.config.mts` + `qa-mermaid-tags-run.mjs`（产物 `dist-qa-mermaid-tags/`，走真实 `renderMermaidSvg` + strict + 我方 sanitize）
- 用户裁决：2026-12-02 06:50（1A / 2A / R3 关闭）、07:06（追加 R4）
