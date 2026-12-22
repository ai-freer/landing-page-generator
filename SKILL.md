---
name: landing-page-generator
description: 从零构建或局部改版高质感产品官网、落地页（Landing Page）与单页站点。内置 13 套精选风格原型代码标杆（物理质感、模块化网格、展示即交互、叙事转化四派），结合破框视觉主张、3 字号量化排版纪律与双视口无头 Chrome 渲染验收，输出可直接部署的静态目录。
metadata:
  version: "2.0.0"
---

# Landing Page 生成器

构建一张真正有记忆点的产品落地页，而不是套壳的“紫渐变 Hero + 三列卡片”。

## 破框创意锚点

当用户未指定具体风格时，**默认平庸的行业套路提案已经被否决**：
- 从产品的**真实材质、物理语境、工作机理与核心受众**出发推导色板、字重和版式节奏；
- 避开无脑模板反射：不要遇到“温暖/手工”就刷米白底 + 陶土红，不要遇到“AI/科技”就刷深灰底 + 霓虹紫光晕，不要把首屏机械切成左右 `50/50` 分栏（左 `H1` + 长段 + 双按钮 + 底栏 3–4 个 KPI 数字条 / 右图片框）；
- 允许用全宽巨幕排版、全出血 `y = 0` 摄影/交互画布、前景层次遮挡或高密度实时原型直接开场；如果是文档/工具/目录型页面，跳过营销 Hero 直接进工作台。

## 双模式极简工作流

### 模式 A：修改或改版已有 HTML
- 直接对目标 HTML / CSS / JS 做精准的局部编辑（**无需解析或重建任何 `config.json`**）；
- 保留用户已确认的结构、文案与资产路径，只动与本次要求相关的部分；改完做渲染核验。

### 模式 B：从零构建 Landing Page
1. **定方向**：用户已有参考图或明确调性时直接对齐；需要风格提案或参考高阶实现技巧时，按需查阅 [风格原型索引](references/index.md) 与 `references/templates/` / `template/` 中的 **13 套精选代码标杆**（把它们当成质感、动效与响应式基线灵活化用，**不是死槽位填空模具**）。
2. **备素材**：按实际版面槽位规划图片，优先用宿主可用的生图工具生成独特素材并保存到 `./assets/`（使用相对路径引用）；无生图工具时用高精内联 SVG、Canvas 或 CSS 质感构造，不瞎猜外链或写死本机绝对路径。详见 [图片规划指南](references/image-generation-guide.md)。
3. **写代码**：输出自包含、可直接静态部署的目录（`index.html` + 相对路径 `assets/`，必要时拆分 `styles.css` / `app.js`）。动效与光影进阶手法见 [美学增强指南](references/aesthetic-enhancement-guide.md)，简明协作示例见 [工作流示例](references/workflows.md)。

## 量化排版与微文案纪律

- **字体与字号**：全站最多 `2` 种字体（数字/价格/计数用正文字体开 `font-variant-numeric: tabular-nums`，非代码产品不额外引入第 3 种等宽字体）；首屏 `<h1>` 与导航词标可大胆放大，**Hero 以下正文锁定最多 `3` 档字号**（段落与列表同字号，首屏无 `< 13px` 微字）。
- **克制去噪**：章节直接以 `<h1>` / `<h2>` 起头，**零眉标（Eyebrow/Kicker）、零非交互悬浮装饰胶囊/方框 Badge、零无意义 `01`/`02` 伪序号、零卡片套卡片**；模式/筛选切换用 Segmented Toggle / Tabs / `<select>`，不堆边框按钮墙；CSS 过渡指名具体属性，严禁 `transition: all`，并响应 `prefers-reduced-motion: reduce`。
- **产品级微文案**：标题直接写用户收益而非冷参数；CTA 用具体动词且与反馈状态命名一致；报错和空状态直接指明下一步操作；避免空洞形容词堆砌与破折号泛滥（保留用户原话）。

## 渲染与对比度验收

交付前起本地静态服务加载真实字体与相对路径资源，用 `google-chrome --headless=new`（或浏览器工具）截取并亲自检视：
- **桌面视口**（首屏 + 滚屏后下方各节）与 **`390×844` 移动竖屏**；
- 检查单行导航与滚屏分离、无文字重叠/裁切、无横向溢出、底栏保持首屏同等设计完成度。
- 大图/复杂背景叠字场景，可调用本机可选工具 `~/.agents/skills/nano-banana-parallax/scripts/layer_pipeline.mjs check-contrast` 做像素级 WCAG 对比度与最后一行文字净空校验（无需在模板目录内 `npm install`）。

## 资源索引

- [风格原型索引](references/index.md) — 13 套精选原型（`02–04, 06–15`，已淘汰套路化的 `01/05`）按四派分类
- [template/](template/) · [references/templates/](references/templates/) — HTML 代码标杆与设计解析
- [图片规划指南](references/image-generation-guide.md) — 比例匹配、提示词与相对路径落盘规范
- [美学增强指南](references/aesthetic-enhancement-guide.md) — 玻璃质感、光影、Bento 交互与动效实现参考
- [工作流示例](references/workflows.md) — 从零构建与局部改版示例
