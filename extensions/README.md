# extensions/ — 装进来的扩展

`src/` 之外的第三个入口：主题、部件覆盖、模块都放这里，构建时自动检索，**零 src 接触**。

| 子目录 | 作用 | 约定 |
| --- | --- | --- |
| `themes/<name>/` | 主题包：`theme.json`（颜色/字体/腔调/选项声明）+ 可选 `theme.css`（可用样式挂钩重排任何部件）+ 可选 `widgets/`（主题自带的部件实现） | **只读**：升级 = 整目录替换；一切可调项在 site.yaml 的 `theme` 节 |
| `widgets/<name>.astro` | 站点级部件覆盖（你自己的代码），压过启用主题的同名部件与内置。本站有三个：`bio-header.astro`，首页顶部（姓名、照片、介绍、快捷链接）——介绍的段落里可以写链接（`[文字](地址)`），其余与模板的相同。`news.astro`，首页“近况”一节——链接写在 `content/news.yaml` 的文字里（`[文字](地址)`），只有论文标题是链接；站内地址跟随页面语言；手机上日期排在文字上方（这一节目前在 `content/home.yaml` 里注释掉了）。`publication-list.astro`，首页“论文”一节——论文按年份分组，每个年份上面一个小标题，新的年份在前，与论文页一致；每一条仍由模板的 `publication-row` 绘制 | 名字限于部件清单（首页各节、`publication-row` `post-row` `site-header` `site-footer`）；props 与内置相同 |
| `modules/<id>/` | 站点模块：`module.yaml` 声明导航与文案，放进目录即注册 | site.yaml 里 `modules.<id>: true` 启用 |
| `components/` | 本站自己加的组件，不在模板约定的三类之内，构建时**不会**自动检索：`PublicationFigure.astro` 是论文详情页上的图；`PublicationReport.astro` 是摘要下面的“论文解读”，正文取自 `content/reports/`；`InlineLinks.astro` 把一段文字里的 `[文字](地址)` 画成链接，供 `widgets/` 里的 `bio-header.astro` 和 `news.astro` 使用 | 前两个由 `src/pages/[...lang]/publications/[key].astro` 里本地加的四行引用；模板升级后要补回，见根目录 `README.md` 的 “Upgrade from the template”。`InlineLinks.astro` 只被 `widgets/` 引用，不涉及 `src/` |

自带示例主题 `themes/gutter/`（三层各演示一遍，附 README）：`site.yaml` 里 `theme: { name: gutter }` 即可启用，复制改名就是你自己的主题。

部件查找顺序：`extensions/widgets/` > 启用主题的 `widgets/` > 内置。验收：`pnpm theme:check <name>`。规范：`docs/THEMING.md`。
