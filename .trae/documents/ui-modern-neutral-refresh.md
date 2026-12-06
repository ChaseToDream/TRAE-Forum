# Web 端 UI 美化优化方案（中性风格重构）

## Context

TRAE-Forum 是一个零构建的纯静态站点：`index.html`（239 行）+ `styles.css`（984 行手写 CSS）+ `app.js`（1505 行单 IIFE，ES5，innerHTML 拼接渲染），外加 Chart.js CDN 按需加载。数据为 `data/posts.json`（79 篇）与 `config.json`（18 个分类的 color/soft/icon/visible）。

**为什么要改**：现有样式是逐组件手写累积出来的，缺少统一的设计系统，具体表现为——

1. **深色模式分类色刺眼（真实缺陷）**：`app.js` 把 `config.json` 的 `soft` 浅色底以 inline style 硬编码进模板（`buildFlatCard` 的 `.flat-card-cat`/`.flat-card-placeholder`、图片 error 回调），深色主题下这些 `#E8F0FE` 级别的亮块原样显示。
2. **设计令牌缺失**：20+ 原始色 + 5 组装饰彩色（teal/violet/rose 等），字号散落 14 档（0.6–1.2rem），间距 12 种（3–48px），圆角 9 种（3–999px），边框混用 1/1.5/2/3px，阴影 3 档 token + 4 处硬编码 rgba（无深色变体）。
3. **组件规格不统一**：refresh/theme（圆形 36px）、export（8px 圆角）、view-btn（6px）、cat-tab（20px 胶囊）、tag-chip（999px）各自为政；导出下拉菜单样式全部写在 `index.html` 内联 style 里，无法主题化。
4. **可访问性不达标**：`--text-tertiary` #9BA3B5 on #F0F2F8 ≈ 2.4:1（深色 #6E7681 ≈ 3.6:1），被大量 0.6–0.72rem 小字使用，低于 AA；`#export-csv/-json`、`.tag-toggle`、`.cat-nav-btn`、`.retry-btn` 无焦点样式；`.fav-btn` 是 `<button>` 却嵌在 `<a>` 内（非法嵌套）。
5. **交互缺陷**：`animation: cardIn/colIn ... both` 的 forwards 填充覆盖 hover/active 的 transform，卡片上浮与按压反馈实际失效；`updateCatTabs`/`updateTagBar`/`renderCalendarView` 每次点击整段 innerHTML 重建，键盘焦点丢失；骨架屏被 `loadData()` 的 `content.style.opacity = '0'` 掩盖，实际不可见。
6. **打印截断**：`@media print` 未覆盖 `.cat-col-body{max-height:70vh;overflow:auto}`，打印只输出前 70vh 内容。
7. **硬编码吸顶偏移**：`--header-h: 73px` / `--toolbar-h: 57px` 写死，header 高度随字号与 badge 换行变化，≥769px 时 toolbar 会被 header 遮住（z 100 > 99）。

**目标**：建立一套语义化设计令牌，把视觉语言收敛为「中性灰阶 + 单一强调色 + 分类色仅作小面积点缀」，统一组件规格与交互反馈，修复上述缺陷，**不改动任何功能逻辑**（URL 同步、localStorage、自动刷新、导出、快捷键、虚拟滚动算法、排序筛选全部保持原样），不引入构建工具/框架/预处理器/外部字体（受 CSP `style-src 'self'` 限制）。

---

## 设计系统

### 色彩（语义层）

保留 `#4F6EF7` 为唯一强调色 `--brand`；装饰性彩色从 UI 表面移除，仅留语义用途。

| Token | 亮色 | 深色 | 用途 |
|---|---|---|---|
| `--bg` | `#F7F8FA` | `#0C0E11` | 页面底 |
| `--surface` | `#FFFFFF` | `#14171C` | 卡片/面板/吸顶栏 |
| `--surface-2` | `#F2F3F5` | `#1B1F25` | 输入框/次级块/segmented 底 |
| `--surface-3` | `#E9EBEF` | `#252A31` | hover 底 |
| `--text-1` | `#14161A` | `#EDEFF2` | 主文本 |
| `--text-2` | `#525866` | `#A2A9B4` | 次要（≥4.5:1） |
| `--text-3` | `#6B7280` | `#8B929E` | 三级（≥4.5:1，原值不达 AA） |
| `--border` | `#E3E5E9` | `#2A2F37` | 统一 1px |
| `--border-strong` | `#D0D3D9` | `#3A404A` | 悬停/强调边框 |
| `--brand` | `#4F6EF7` | `#7C96FF` | 链接/焦点环/主按钮/数据强调 |
| `--brand-soft` | `#EEF1FE` | `#1C2542` | 焦点环底/选中浅底 |
| `--warn`（amber） | `#C2810C` | `#F0B44C` | 收藏星标、搜索高亮 |
| `--danger`（coral） | `#D9483E` | `#FF8A80` | 错误态、置顶标记 |

- 旧变量名（`--bg-white`/`--accent`/`--accent-soft`/`--accent-mid`/`--text-primary`/`--text-secondary`/`--text-tertiary`/`--border-light`）全部保留为指向新语义 token 的别名，避免 `app.js` 与遗漏引用断裂；`--teal` 被 `app.js:317` 的「全部」tab 渐变内联引用，本轮改为纯色后一并清理。
- **选中态中性化**：active chip / active cat-tab / active view-btn 从品牌蓝底改为 `--text-1` 近黑底白字（深色下为浅底深字），去掉彩色投影。品牌色只留给链接、焦点环、主按钮、数据强调。
- **`color-scheme: light|dark`** 加到 `:root`/`[data-theme="dark"]`，修正深色下 `<select>` 原生弹层与滚动条仍为亮色的问题；`applyTheme` 同步更新 `<meta name="theme-color">`。
- **供 JS 读取的 token 必须是字面 hex/rgb**（`getComputedStyle().getPropertyValue` 返回原始串，`color-mix()` 不可用）。

### 分类色降饱和

- UI 表面**不再使用** `config.json` 的 `soft` 浅色底——这是深色刺眼的根因。
- `app.js` 的 4 个注入点改为注入 CSS 变量 `style="--cat:${c.color}"`，CSS 侧消费 `var(--cat)`：
  - `updateCatTabs()` 的 `.cat-tab .dot`
  - `renderColumnsView()` 的 `.cat-col-dot`
  - `buildFlatCard()` 的 `.flat-card-cat`（改为中性 chip + 左侧 6px 色点）
  - `renderCalendarView()` 的 `.cal-dot`
  - 另含 2 处占位背景：`buildFlatCard()` 的 `.flat-card-placeholder` 与 `app.js:1307-1319` 图片 error 回调（最易漏），改为 `--surface-2` 中性底 + 降饱和 emoji。
- 深色模式下小圆点用 `color-mix(in srgb, var(--cat) 75%, white)` 提亮（应对 `#808281`、`#9499B3` 等暗色分类）。`color-mix` 本项目已在 `.hm-l1..l4` 使用，浏览器基线一致。
- 图表分类色继续用 `c.color`，但 doughnut 加 `borderColor: surface` + `borderWidth: 2` 防止深色下相邻色块粘连。
- `config.json` 的 `soft` 字段**必须保留**（`scripts/fetch_posts.py` 校验并带默认值），仅前端不再消费；同步修正 `README.md:132` 与 `SETUP.md:350` 中对 `soft` 的描述。

### 字体 / 间距 / 圆角 / 阴影 / 动效

- **字号 6 档**：`--fs-xs .75rem` / `--fs-sm .8125rem` / `--fs-base .875rem` / `--fs-md .9375rem` / `--fs-lg 1.0625rem` / `--fs-xl 1.25rem`。最小字号从 0.6rem 提到 0.75rem。数字统一 `font-variant-numeric: tabular-nums`（统计数字、计数、时间戳不跳动）。
- **间距 4px 基数**：`--sp-1 4` / `--sp-2 8` / `--sp-3 12` / `--sp-4 16` / `--sp-5 20` / `--sp-6 24` / `--sp-8 32` / `--sp-10 40`。
- **圆角 4 档**：`--r-sm 6` / `--r-md 10` / `--r-lg 14` / `--r-full 999px`。segmented 内圆角 = 外圆角 − 内 padding（同心）。
- **边框**：统一 1px（`.cal-today` 改用 inset 2px 环，避免 1px 位移并保留非颜色线索）。
- **阴影 4 档**，亮暗各一套，替换 4 处硬编码 rgba：`--shadow-xs` / `-sm` / `-md` / `-lg`。
- **动效**：`--dur-fast 120ms` / `--dur 180ms` / `--dur-slow 260ms` + `--ease-out: cubic-bezier(.16,1,.3,1)`；替换全部 `transition: all` 为显式属性。
- **减弱动效**：`prefers-reduced-motion` 块补 `animation-delay: 0 !important`（否则 `fill-mode: both` 期间卡片保持 `opacity: 0`，列 delay 最高 1.02s）；`app.js` 的 `scrollBy`/`scrollTo({behavior:'smooth'})` 加 `matchMedia('(prefers-reduced-motion: reduce)')` 判断。

### 组件

- **按钮**：新增 `.btn` 基类 + `.btn--primary` / `.btn--ghost` / `.btn--icon` 变体。图标按钮从 36px 圆形改为 36px、`--r-md` 圆角方形。**旧类名（`.refresh-btn`/`.theme-toggle`/`.export-btn`/`.back-top`/`.retry-btn`/`.cal-nav-btn`/`.cat-nav-btn`/`.view-btn`/`.stats-panel-close`）全部保留**，作为修饰类叠加，JS 选择器零改动。
- **视图切换**：标准 segmented control（`--surface-2` 底 + 激活项 `--surface` + `--shadow-xs`），保留 `aria-pressed`。
- **导出下拉**：`index.html:47-49` 的内联样式迁入 CSS（`.menu` / `.menu-item`），状态从 `style.display` 改为 `.open` class + `aria-expanded`（同步 `app.js:1233-1244` 的 4 处判断），补 Esc 关闭与 `aria-controls`。
- **搜索框**：「按 / 聚焦」从 placeholder 移出为独立 `<kbd class="kbd" aria-hidden="true">/</kbd>`，用 `:placeholder-shown` 控制显隐；placeholder 精简为「搜索帖子标题、内容或分类」；input 右内边距加宽避免与 `.search-clear` 抢位。
- **Header**：4 个 `.header-stat` 灰色圆角卡片改为紧凑行内 metric（数字 `--text-1` 加粗 + label `--text-3`），去掉色块；header 与 toolbar 合并进 `.topbar` 单一吸顶容器。
- **焦点环**：全局 `:focus-visible` + `--ring: 0 0 0 3px var(--brand-soft)` 替换 `styles.css:881-900` 的 17 个选择器列举；排除 `#search-input`（已有 border + box-shadow，避免双环）；卡片/帖子项因 `overflow: hidden` 会裁掉 outline，改用 `outline-offset: -2px`。
- **卡片**：hover 从「品牌色边框 + shadow-lg + translateY(-4px)」改为「shadow-sm→md + translateY(-2px) + `--border-strong`」；`.cat-col`/`.flat-card` 的圆角裁剪下移到图片容器，释放焦点环空间。
- **触摸目标**：移动端 `.cat-nav-btn`（24×32）、`.search-clear`（18×18）、`.stats-panel-close`（28）、`.fav-btn`（24–28）、`.back-top`（38）、`.cal-nav-btn`（32）、`.view-btn`、`.tag-chip` 统一用 `::after` 伪元素扩命中区到 ≥44px（不改变视觉尺寸，避免 `.search-clear` 压住 input）。
- **Hover 包裹**：卡片上浮、帖子项右移、热力图 outline 等 hover 效果整体包进 `@media (hover: hover)`，避免触屏「粘住」。

---

## 实施步骤

每步独立可验证，可随时中断。改动文件：`styles.css`、`index.html`、`app.js`（`config.json` 不改）。

### Step 1 — 令牌层（只加不删）
`styles.css` 顶部新增语义 token 与旧名别名；新增 spacing/radius/shadow/typography/motion token；加 `color-scheme`。
**验证**：亮/暗双主题截图与改动前零差异。

### Step 2 — 无耦合纯 CSS
焦点环统一、边框统一 1px、阴影/圆角/字号/间距 token 化、三级文字提对比度、`hover: hover` 包裹、reduced-motion 补 delay、打印样式补充（`max-height: none; overflow: visible`、隐藏全部交互控件、`print-color-adjust`、`break-inside: avoid`）。
**验证**：Tab 走查全部控件；打印预览确认列内容完整。

### Step 3 — index.html 结构
导出下拉内联样式迁 CSS + Esc 关闭 + `aria-controls`；搜索 `<kbd>`；按钮追加 `.btn` 变体类（保留旧类名）；header/toolbar 包进 `.topbar`，删除 `--header-h`/`--toolbar-h` 硬编码（移动端 `.topbar` 改 static + header 单独 sticky）。
**验证**：菜单开合/外部点击/Esc/搜索聚焦与清除；DevTools 量 header 实际高度 vs sticky 偏移；5 个断点截图。

### Step 4 — 分类色
`app.js` 4 个注入点 + 2 处占位背景改 `--cat`；CSS 消费 `var(--cat)` + 深色 `color-mix` 提亮；`.cat-tab.active .dot` 去掉 `!important`（原本只为压 inline style）；`--teal` 渐变改纯色。
**验证**：18 个分类逐一对色；断网触发图片 error 走占位分支；亮/暗双主题。

### Step 5 — 图表
`drawCharts()` 从 `getComputedStyle(document.documentElement)` 读字面 token（`--brand`/`--text-2`/`--border`/`--surface`）给柱子、legend labels、tick、grid 配色；`applyTheme()` 触发已打开面板重绘。
**验证**：亮/暗各开关一次统计面板，图例与坐标轴可读。

### Step 6 — 模板与 a11y
`.fav-btn` 移出 `<a>`（用 `.post-item-wrap`/`.flat-card-wrap` 包裹，重验 `closest('.fav-btn')` + `preventDefault` 逻辑）；重渲染后按 `data-cat`/`data-tag`/`data-date` 恢复焦点；热力图容器加 `tabindex="0"` + `role="region"`；骨架屏不再被 opacity 掩盖（改为 `.is-loading` class 切换），清理 11 条无对应标记的死 CSS。
**验证**：纯键盘完成「选分类 → 多选标签 → 切视图 → 选日期 → 收藏」全流程。

### Step 7 — 布局与动效修复
`animation-fill-mode` 从 `both` 改 `backwards`（修 hover/active transform 失效）；`.cat-col-header` 显式 `position: static`（其 sticky 因祖先 `overflow: hidden` 当前是死规则，移除裁剪后会激活并滑到 topbar 下）；`.cat-col-body` 改 `70dvh` + `overscroll-behavior: contain`；`--fs-*` 落地后重估 `VS.EST_ROW_H`；热力图 `min-width` 小屏降档。
**验证**：`VIRTUAL_THRESHOLD` **临时降到 10** 回归卡片视图（当前 79 篇 < 100，虚拟滚动永不触发，真实数据下无法验证），滚到底 + 拖动窗口宽度看跳变；DevTools 实测 hover 时 computed transform；测试后恢复阈值。

### Step 8 — 文档
`UI_FEATURES.md` 新增「设计令牌」与「组件规范」章节，记录色彩/字号/间距/圆角/阴影/动效 token 表与组件变体；同步 `README.md:132`、`SETUP.md:350` 对 `soft` 字段的描述。

---

## 优化前后对比

| 维度 | 优化前 | 优化后 |
|---|---|---|
| 颜色变量 | 20+ 原始色 + 5 组装饰彩色 + `-soft` 副本 | 语义层 `--bg/--surface/--surface-2/--text-1..3/--border/--border-strong/--brand`，旧名别名过渡 |
| 品牌色 | 到处出现（active chip、stat 数字、hover 边框、阴影） | 仅链接 / 焦点环 / 主按钮 / 数据强调 |
| 分类色 | 圆点 + chip 底 + 占位块 + 图表全饱和；深色下浅色块刺眼 | 仅 6–8px 圆点（`--cat`），深色 `color-mix` 提亮；chip 与占位块中性化 |
| 三级文字对比度 | 2.4:1（亮）/ 3.6:1（暗），不达 AA | ≥4.5:1 |
| 字号 | 14 档散落（0.6–1.2rem） | 6 档 scale，最小 0.75rem，数字 tabular-nums |
| 间距 | 12 种混用（3–48px） | 4px 基数 8 档 token |
| 圆角 | 9 种混用（3–999px） | 4 档 + `--r-full`，segmented 同心圆角 |
| 边框 | 1 / 1.5 / 2 / 3px 混用 | 统一 1px（`--border` / `--border-strong`） |
| 阴影 | 3 档 token + 4 处硬编码 rgba（无深色变体） | 4 档 token，亮暗各一套 |
| 动效 | `transition: all` + 4 种时长混用；`fill-mode: both` 覆盖 hover transform | `--dur-*` + 显式属性；`backwards` 修复 hover/active 反馈；reduced-motion 补 delay |
| 按钮 | 10 种按钮各自为政 | `.btn` + `--primary/--ghost/--icon`，旧类名保留为修饰 |
| 图标按钮 | 36px 圆形 | 36px / `--r-md` 方形，命中区 ≥44px |
| 选中态 | 品牌蓝底 + 蓝色投影 | 近黑底白字，无彩色投影 |
| 视图切换 | flex + gap 的三个独立按钮 | 标准 segmented control |
| 导出下拉 | 全内联 style，`style.display` 判状态，无 Esc | CSS class + `aria-expanded` + Esc 关闭 + `aria-controls` |
| 搜索提示 | placeholder 里写「按 / 聚焦」 | 独立 `<kbd aria-hidden>`，`:placeholder-shown` 控制显隐 |
| 吸顶 | header sticky + toolbar `top: 73px` 硬编码（高度变化时被遮挡） | `.topbar` 单一吸顶，移动端仅 header sticky |
| 列头 | `position: sticky; top: 0`（死规则，移除裁剪后会激活错位） | 显式 static |
| 焦点环 | 17 个选择器逐一列举，4 类控件缺失 | 全局 `:focus-visible` + `--ring`，输入框排除，卡片 inset offset |
| 收藏按钮 | `<button>` 嵌在 `<a>` 内（非法嵌套） | 移出链接，包裹层定位 |
| 键盘焦点 | 点分类/标签/日期后 innerHTML 重建，焦点丢失 | 重渲染后按 data 属性恢复焦点 |
| 骨架屏 | 被 `opacity: 0` 掩盖，实际不可见；11 条死 CSS | `.is-loading` 切换，真正可见；死 CSS 清理 |
| 打印 | 列内 70vh 截断；多数控件未隐藏 | `max-height: none`，隐藏全部交互控件，`print-color-adjust`，`break-inside: avoid` |
| 深色模式 | 图表文字/轴用默认色；`<select>` 弹层亮色；`theme-color` 不变 | 图表读 token + 切主题重绘；`color-scheme`；`theme-color` 同步 |
| 响应式 | 4 断点；热力图 795px 强制横滚；触摸目标 <44px | 5 断点；热力图降档 + 可聚焦；命中区 ≥44px；`hover: hover` 包裹；`100dvh` + `overscroll-behavior` |
| 图表 | 柱子 `rgba(79,110,247,.6)` 硬编码，legend/tick 默认色 | 全部读字面 token，doughnut 加分隔描边 |

---

## 验证方式

无自动化测试，全部靠浏览器实测：

1. **本地服务**：`python -m http.server 8080`，访问 `http://localhost:8080`（直接双击 `index.html` 会被 CSP 与 fetch 拦截）。
2. **功能回归**：搜索 / 分类 / 标签多选 / 排序 / 三视图切换 / 日历导航与选日期 / 收藏（刷新后持久化）/ 主题切换 / 导出 CSV+JSON / 快捷键 `/ 1 2 3 D S R Esc` / 刷新按钮 / URL hash 同步，全部行为与改动前一致。
3. **视觉**：亮/暗 × 三视图 × 5 断点（1440/1200/900/768/375）截图对比。
4. **虚拟滚动**：`VIRTUAL_THRESHOLD` 临时降到 10，滚到底 + 拖动窗口宽度，确认无跳变、无空白，测试后恢复 100。
5. **可访问性**：纯键盘走完全流程；DevTools 检查对比度与 focus ring；打印预览。
6. **图表**：亮/暗各开关一次统计面板。
7. **深色分类色**：18 个分类逐一对色；断网触发图片 error 走占位分支。
