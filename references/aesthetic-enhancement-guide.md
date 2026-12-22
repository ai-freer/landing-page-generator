# 导航、动效与视觉细节

以下是可独立取用的实现片段。类名、颜色和尺寸可映射到已有设计系统，局部修改时只取相关部分。需要对照整页布局时看[原型索引](index.md)。

## 导航与移动菜单

短导航可直接换行。链接较多时，可以让菜单默认展开，脚本准备好后再在窄屏折叠。这里用 `sticky` 保留导航在文档流中的位置，背景模糊不可用时仍有实色衬底。示例锚点对应页面上已有的同名区块。

```html
<nav class="site-nav" aria-label="主导航">
  <a href="#intro">工作室</a>
  <button type="button" aria-controls="site-links" aria-expanded="true">菜单</button>
  <div id="site-links">
    <a href="#work">作品</a>
    <a href="#contact">预约参观</a>
  </div>
</nav>
```

```css
.site-nav, #site-links {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}
.site-nav {
  position: sticky;
  top: 0;
  z-index: 10;
  justify-content: space-between;
  padding: .75rem 1rem;
  color: #1d2432;
  background: #fff;
}
.site-nav a { color: inherit; }
.site-nav button { display: none; }
.site-nav :focus-visible { outline: 2px solid currentColor; outline-offset: 3px; }
:is(#intro, #work, #contact) { scroll-margin-top: 5rem; }

@supports (backdrop-filter: blur(12px)) {
  .site-nav {
    background: rgb(255 255 255 / 92%);
    backdrop-filter: blur(12px);
  }
}
@media (max-width: 42rem) {
  #site-links { flex-basis: 100%; }
  .site-nav.ready button { display: inline-block; }
  .site-nav.ready button[aria-expanded="false"] + #site-links { display: none; }
}
```

将脚本放在导航之后或延迟执行。菜单的展开状态与样式共用 `aria-expanded`，键盘按 Escape 时焦点回到按钮。

```js
const nav = document.querySelector('.site-nav');
const toggle = nav?.querySelector('button[aria-controls="site-links"]');
const links = nav?.querySelector('#site-links');
if (toggle && links) {
  const setOpen = open => toggle.setAttribute('aria-expanded', String(open));
  const isOpen = () => toggle.getAttribute('aria-expanded') === 'true';
  toggle.addEventListener('click', () => setOpen(!isOpen()));
  links.addEventListener('click', event => {
    if (event.target.closest('a')) setOpen(false);
  });
  nav.addEventListener('keydown', event => {
    if (event.key === 'Escape' && isOpen() && toggle.getClientRects().length) {
      setOpen(false);
      toggle.focus();
    }
  });
  setOpen(false);
  nav.classList.add('ready');
}
```

若菜单展开后比视口高，可限制面板高度并允许内部滚动，或改用普通文档流。用真实品牌名和长链接检查换行后锚点与键盘焦点是否会被遮住。暗色背景同时调整文字、按钮、焦点框和衬底。

## 滚动进入与悬停

先让正文正常显示，只在元素进入视口时添加动画类。示例给非关键的配图或说明块添加 `data-reveal`。不支持观察器、禁用脚本或偏好减少动效时，内容保持可见。

```css
@media (prefers-reduced-motion: no-preference) {
  @keyframes enter-section {
    from { opacity: .6; transform: translateY(.6rem); }
    to { opacity: 1; transform: translateY(0); }
  }
  [data-reveal].entered { animation: enter-section .4s ease-out; }
  @media (hover: hover) {
    .work-link { transition: transform .2s ease-out; }
    .work-link:hover { transform: translateY(-2px); }
  }
}
.work-link { display: inline-block; }
.work-link:focus-visible { outline: 2px solid currentColor; outline-offset: .25rem; }
```

```js
if ('IntersectionObserver' in window &&
    window.matchMedia('(prefers-reduced-motion: no-preference)').matches) {
  const observer = new IntersectionObserver(entries => {
    for (const entry of entries) {
      if (!entry.isIntersecting) continue;
      entry.target.classList.add('entered');
      observer.unobserve(entry.target);
    }
  });
  document.querySelectorAll('[data-reveal]').forEach(el => observer.observe(el));
}
```

保留浏览器原生锚点行为即可支持链接定位和历史记录。若需要平滑滚动，把 `scroll-behavior: smooth` 放进同一类 `no-preference` 媒体查询。持续运行的视差、轮播或打字演示可提供暂停方式，脚本监听 `matchMedia('(prefers-reduced-motion: reduce)')` 的 `change` 事件，在偏好改变时停止更新并显示完整内容。

## 首屏光影与图像衬底

需要分离产品边缘和背景时，可以用径向渐变代替持续漂浮的装饰图层。下例把光斑放在容器右上方，窄屏下可按图片位置调整圆心。作为背景的光斑不会遮住按钮。

```css
.product-hero {
  background:
    radial-gradient(circle at 78% 26%, rgb(66 153 225 / 16%), transparent 45%),
    var(--surface, #f7fafc);
  color: var(--ink, #1a202c);
}
```

需要叠在图片上方的装饰层可用 `pointer-events: none` 并对辅助技术隐藏。渐变强度依据文字对比和主体边缘调整。尺寸预留、裁切与失败回退见[配图指南](image-generation-guide.md)。

## 问答与数字

问答可以直接展开，长列表可用原生折叠控件。保留焦点样式和开合指示，长答案按内容自然增高。

```html
<details>
  <summary>参观前需要准备什么？</summary>
  <p>请携带预约时收到的入场凭证。</p>
</details>
```

数据展示可在正文写明最终数值和单位，用 `font-variant-numeric: tabular-nums` 减少数字变化时的跳动。需要计数动画时，让辅助技术读取稳定的最终文本，用单独的 `aria-hidden="true"` 元素显示动画。小数、负号、单位与本地化分隔符应保留原意，减少动效时直接呈现结果。
