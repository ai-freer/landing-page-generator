# template-12: 电影感/硬件流（Cinematic Hardware）

[HTML 原型](../../template/landing-page-12.html) · [返回索引](../index.md)

硬件与精密仪器可从轮廓切到材料细节，再给出支持判断的规格。示例用 CSS 绘制设备与镜头，适合在缺少模型时试验构图和光线。

## 可借用的设计

- `.hero-volumetric` 的径向渐变与 `.device-highlight` 的边缘高光模拟棚拍。黑底上少量银灰 `#c0c0c0` 和冷蓝 `#b0c4de` 能分开金属边缘与背景。已有实拍图时，可按真实光源方向调整高光。
- `.typography-section` 用大字连接外观和规格。`.spec-grid` 通过细线与对齐区分参数，等宽字体或 `font-variant-numeric: tabular-nums` 便于比较数值。单位、测量条件和型号与数据放在一起。
- `.gallery-grid` 将镜头微距与侧面接口并置。可换成获准使用的细节图，或用项目已有的 3D 组件展示结构。概念图和实物图注明差别。

## 动效适配

滚动时的旋转或视差可选。开启 `prefers-reduced-motion: reduce` 或模型未加载时，保留能看清结构的静态视角，规格和购买信息仍可直接阅读。
