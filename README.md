# 1688 首页纯净静态复刻 · Web 前端期末项目

> **Gitee 仓库**：<https://gitee.com/zhou-junpu/porject>  
> **GitHub 仓库**：<https://github.com/zhp1233/project>  
> **在线预览（GitHub Pages）**：<https://zhp1233.github.io/project/>  
> **项目类型**：门户首页静态复刻 / 前端页面重构  
> **技术关键词**：HTML5、CSS3、Flex 弹性布局、Grid 网格布局、定位布局、盒子模型、字体与配色、响应式布局、零 JavaScript

![桌面端首页预览](preview-desktop.png)

<p align="center">
  <img src="preview-mobile.png" width="300" alt="手机端响应式预览">
</p>

## 在线访问

- **GitHub Pages 部署地址**：<https://zhp1233.github.io/project/>
- **GitHub 仓库**：<https://github.com/zhp1233/project>
- **Gitee 仓库**：<https://gitee.com/zhou-junpu/porject>

## 一、项目简介

本项目以 **1688 首页**（`https://www.1688.com/zw/hamlet.html?scene=6&cosite=msdaohang`）为还原对象，使用原生 HTML5 和 CSS3 完成一个**不包含任何 JavaScript** 的静态首页。

页面定位为**电商门户首页**：从顶部工具栏开始，依次展示品牌与功能入口、搜索区、品类市场、热卖榜单、推荐商品列表、活动推广位、采购助手与页脚。项目没有使用 Vue、React、Bootstrap、Tailwind CSS 等框架，也没有使用构建工具；所有样式均手写在 `assets/css/style.css` 中。

项目的重点有三个：

1. **高还原度**：桌面端 1920×1080 下，页面总高度与原页一致（均为 16563px），首屏约 97.3% 的像素完全相同。
2. **零 JavaScript**：搜索使用原生表单，面板开合使用复选框技巧，滚动悬浮搜索条使用 CSS 滚动驱动动画。
3. **离线可用与响应式**：235 个图片/图标文件与 1 个字体文件全部本地化，页面无任何第三方运行时请求；并在 320px–1920px 宽度下完成响应式适配。

## 二、页面板块与功能清单

### 2.1 页面板块总览

| 序号 | 板块 | 页面位置 / 主要类名 | 主要内容 | 主要技术 |
| --- | --- | --- | --- | --- |
| 1 | 顶部工具栏 | `.site-topbar` / `.topbar-inner` | 「手机阿里」、登录注册、消息、旺旺图标；右侧「1688首页、我的阿里、官方插件 N、采购车 0、我的收藏、诚信通、源头旗舰、超级工厂、我是供应商、客服中心、网站导航、网站无障碍」 | Flex 两端对齐、定位上下文、`z-index` 层级、CSS 绘制下拉箭头与数字角标 |
| 2 | 品牌与功能导航栏 | `.site-header` / `.header-top` / `.header-actions` | 1688 品牌 Logo；采购车、消息、下载插件、请登录四个带图标入口 | Flex 横向排列、背景图、图片 `object-fit`、悬停文字变色 |
| 3 | 商品搜索栏 | `.search-row` / `.search-form` / `.search-field` | 圆角搜索输入框、占位文字、图片搜索相机图标、渐变「搜 索」按钮 | 原生表单、绝对定位、`border-radius`、线性渐变、`:hover` / `:focus-visible` |
| 4 | 品类市场 | `.category-panel` / `.category-list` | 12 行品类，共 25 个可点击品类词（服饰内衣、运动户外、日用百货、食品饮料、母婴、玩具等） | 绝对定位悬浮于主视觉左侧、Flex 行内对齐、`@font-face` 本地图标字体 |
| 5 | 热卖榜单 | `.hot-board` / `.hot-card` / `.hot-tile` | 「低价热卖榜、包邮特卖榜、好物严选榜、工业品精选集」四组榜单，共 12 张商品图，含「疯狂星期一」角标 | Flex 换行、`justify-content: space-between`、卡片圆角/阴影/渐变、`overflow:hidden`、悬停图片放大 |
| 6 | 推荐商品列表 | `.offers-panel` / `.offer-grid` / `.offer-card` | 199 张商品卡片：商品图、标题、价格、成交件数、优惠/服务标签、商家名称或商家标识、回头率、旺旺图标 | Flex 多行列表、精确盒子模型、文字省略、绝对定位旺旺入口、`:hover` 交互 |
| 7 | 活动推广位（静态轮播卡片） | `.promo-card` / `.promo-dots` | 穿插在推荐流中的竖版活动海报，底部三个轮播指示点 | 绝对定位指示点、圆角/边框、`overflow:hidden`、图片缩放；**仅静态展示，不自动轮播** |
| 8 | 悬浮采购助手 | `.assistant-widget` / `.assistant-panel` / `.assistant-dock` | 采购助手标题、说明文案、采购商品、联系电话、详细要求、采购周期下拉框、登录提示、用户协议、提交按钮、右侧固定抽屉 | `position:fixed` 固定定位、`:checked` 复选框开合、原生表单控件、圆角/阴影/背景图 |
| 9 | 滚动悬浮搜索条 | `.scroll-search` / `.scroll-search-inner` | 页面向下滚动后从顶部出现的 Logo、快捷搜索框与搜索按钮 | `position:fixed`、CSS 滚动驱动动画 `animation-timeline: scroll()`、`@supports` 渐进增强 |
| 10 | 页脚 | `.site-footer` / `.footer-main` | Alibaba Group 标识、三组阿里系与法律链接、四条备案与版权信息、五枚备案徽章、无障碍勋章 | Flex 两栏、行内块排版、CSS 背景雪碧图、低对比辅助文字配色 |

### 2.2 登录注册、轮播图、列表、详情等功能的实际情况

课程项目答辩时容易把「入口」误解为「完整功能」，因此这里明确区分：

| 功能 | 本项目情况 | 具体说明 |
| --- | --- | --- |
| 登录 / 注册 | **已实现入口**，非独立账号页面 | 顶部工具栏和头部均有「请登录」，顶部有「免费注册」，采购助手有「去登录」。它们都是普通 `<a>` 链接，点击后在新标签页打开 1688 官方登录/注册地址；本项目没有后端，不保存账号、密码或验证码。 |
| 导航栏 | **已实现** | 包括顶部工具栏、头部功能导航、品类市场侧栏导航和页脚站点导航，全部使用语义化链接。 |
| 搜索 | **已实现前端表单** | 头部搜索与滚动悬浮搜索均使用原生 `<form method="get" target="_blank">`，输入关键词后提交到官方 1688 搜索地址。相机图标是视觉还原元素，未接入图片上传/识别接口。 |
| 轮播图 / 活动位 | **已还原视觉，静态展示** | 首页推荐流中的活动卡片被还原为圆角海报和三个指示点，第一点高亮；没有实现自动播放、左右切换或多图轮播逻辑。四组热卖榜单是静态图片矩阵，不属于轮播图。 |
| 列表 | **已实现** | 199 个推荐商品卡片使用 Flex 多行排列，每张卡片内部也是「图片 + 标题 + 价格 + 标签 + 商家」的列表结构；手机端切换为两列 Grid 列表。 |
| 商品详情 | **未单独实现本地详情页** | 本项目的还原对象是首页，因此没有编写商品详情路由、详情图库、规格选择、评价等页面。199 张商品卡片的链接会根据快照中的商品 ID 打开官方详情页 `https://detail.1688.com/offer/{offerId}.html`。 |
| 采购助手表单 | **已实现可视化表单与纯 CSS 开合** | 输入框、多行文本框、下拉框均可操作；面板默认展开，右上角 `×` 可收起，右下角抽屉可重新打开。由于没有后端，「提交采购需求」只跳转官方登录页，不上传、不保存填写的商品、电话或需求内容。 |
| 购物车 / 消息 / 订单 | **仅实现页面入口** | 采购车、消息、官方插件、下载插件等按钮均还原了图标、角标与悬停样式，点击后跳转到官方对应页面，没有实现本地购物车、即时通讯或交易流程。 |

### 2.3 各主要板块的详细说明

1. **顶部工具栏**：高 30px，白色背景、底部 `1px solid #ddd` 分隔线，内部固定 1200px 宽度居中。左侧放置手机阿里、登录、注册、消息和阿里旺旺，右侧依次排列 12 个快捷入口。「N」与采购车「0」通过行内块、橙色背景和圆角实现，下拉箭头用带边框的小方块旋转 45° 绘制。
2. **品牌头部与搜索区**：桌面端 `.header-top` 宽 1400px，两端对齐；Logo 通过 `background-image` 展示 213×40px 的品牌图。右侧四个功能入口使用图标在上、文字在下的纵向 Flex。搜索框宽 984px、高 60px，外层 `2px solid #ff4000` 全圆角边框，相机图标与「搜 索」按钮均绝对定位到输入框内部，按钮使用 `linear-gradient(124deg, #ff640f, #ff0909)`。
3. **品类市场**：白色面板宽 220px、高 412px，使用绝对定位覆盖在榜单区域左侧。标题和每一行都是 Flex；图标使用 `cp-menu-iconfont` 字体，渲染为原站的 30px 线性图标；品类词字号 14px、词间距 8px，悬停时变为品牌橙色并显示下划线。
4. **四组热卖榜单**：容器宽 1040px，两列卡片各 514×196px，间距 12px，卡片上边距 20px。每张卡片含 `8px` 上边距、`12px` 下间距的标题区，以及三张 146×146px 商品图。卡片使用 16px 圆角、浅色阴影和淡红色渐变背景；图片默认 `object-fit: contain`，鼠标悬停时由父卡片驱动放大到 1.04 倍；部分商品图左上角叠加 50×50px 的活动角标。
5. **为你推荐列表**：白色大面板宽 1280px，顶部 18px 圆角，标题「为你推荐」为 22px 半粗橙色字，底部叠加一条 86×8px、带透明度的橙红渐变阴影线。桌面端商品卡片固定为 234×371px，图片区 234×234px，圆角 12px；每行 5 张，间距 18px。卡片悬停时边框变橙、图片放大到 1.05 倍、标题变橙、旺旺图标放大到 1.2 倍。
6. **活动推广位**：位于第 5 个商品之后的第 6 个格位，尺寸同样为 234×371px，使用 1px 橙色边框。海报高度 336px，底部三个指示点绝对定位，当前项为 12×4px 的橙色渐变胶囊，其余为 6×6px 灰点。整个推广位由静态 HTML 结构构成，没有计时器或轮播脚本。
7. **采购助手**：桌面端默认以 280px 宽卡片出现在右下角，距右侧 76px、底部 20px，层级 `z-index: 99999`；固定抽屉宽 66px、距右侧 0、底部 80px。卡片内边距为 `16px 20px 20px`（`border-box` 下内容宽 240px），使用本地渐变背景图、18px 模糊阴影和 6px 圆角输入框。表单项标签宽 80px 并右对齐，必填星号为红色，聚焦时边框变橙并出现浅色光圈。
8. **滚动悬浮搜索条**：紧贴页面顶部，宽 100%、高 54px，白色背景并带阴影；内部 1200px 居中，左侧 91×36px 小 Logo，右侧 720px 宽搜索表单。滚动到约 190–260px 区间时淡入并下滑出现，回到顶部自动隐藏。
9. **页脚**：浅灰 `#ebebeb` 背景，内容宽 1200px，左侧 264px 放 Alibaba Group 标识，右侧 936px 放链接和信息。三组站点链接字号 12px、颜色 `#888`；备案与版权信息行高 24px、颜色 `#bbb`；五枚备案徽章通过同一张 826×226px 背景雪碧图的不同 `background-position` 裁切显示。

## 三、技术栈与实现细节

### 3.1 技术栈总览

| 类别 | 使用的技术 | 具体应用 |
| --- | --- | --- |
| 页面结构 | HTML5 | `header`、`nav`、`main`、`section`、`aside`、`article`、`figure`、`footer` 等语义化标签 |
| 样式 | CSS3 | 选择器、层叠与继承、盒模型、Flex、Grid、定位、背景、渐变、圆角、阴影、过渡、关键帧动画、媒体查询 |
| 交互 | 原生 HTML + CSS | 复选框开合面板、表单提交、下拉选择、`:hover`、`:focus-visible`、`:checked` |
| 字体 | `@font-face`、系统字体栈 | 引入本地 `cp-menu-iconfont.woff` 显示品类图标；正文使用中英文混合字体栈 |
| 响应式 | 媒体查询、Grid `auto-fill/minmax`、`aspect-ratio` | 桌面、平板、手机多断点适配 |
| 动画 | `transition`、`@keyframes`、`animation-timeline` | 悬停反馈、滚动搜索条、减少动态效果偏好 |
| 脚本 | **无** | 无 `<script>`、无内联事件、无 `javascript:` 链接、无第三方统计/埋点 |
| 工程 | 纯静态目录 | 无需 npm、Node、打包、预处理器或开发服务器 |

### 3.2 HTML 结构设计

- 使用单个 `index.html` 作为入口，文档语言 `lang="zh-CN"`，包含完整的 `meta charset`、`viewport`、描述和标题。
- 页面按「顶部工具栏 → 头部 → 主内容 → 页脚 → 固定悬浮层」组织，主内容分为「品类与榜单」「为你推荐」两大区块。
- 商品卡片使用 `<article>`，每张卡片有独立的 `aria-labelledby` 标题引用；商品主链接只包裹卡片主体，旺旺入口作为独立链接绝对定位到右下角，避免 `<a>` 嵌套 `<a>` 的非法结构。
- 图片均声明 `width` / `height`，首屏关键图 `loading="eager"`，下方图片 `loading="lazy"`；装饰性图片 `alt=""`，商品图与榜单图保留完整中文 `alt`。
- 页面包含一个跳到主内容的无障碍跳转链接、原生 `label for` 关联、`aria-required`、`aria-label` 等可访问性属性。

### 3.3 CSS 布局技术

#### 3.3.1 Flex 弹性布局

| 应用位置 | Flex 配置 | 作用 |
| --- | --- | --- |
| `.topbar-inner` | `display:flex; justify-content:space-between; align-items:center` | 左右两组工具栏两端对齐并垂直居中 |
| `.site-header .header-top` | `display:flex; justify-content:space-between; align-items:flex-start` | Logo 靠左，四个功能按钮靠右 |
| `.header-action` | `display:inline-flex; flex-direction:column; align-items:center` | 图标在上、文字在下，组成纵向功能入口 |
| `.search-row` | `display:flex; justify-content:center` | 让 984px 搜索表单水平居中 |
| `.category-row` / `.category-links` | `display:flex; align-items:center` | 图标、品类词在一行内垂直居中 |
| `.hot-board` | `display:flex; flex-wrap:wrap; justify-content:space-between` | 四张榜单卡片两列换行，左右间距自动分配 |
| `.hot-card-content` | `display:flex; flex-wrap:wrap; justify-content:space-around` | 三张 146px 商品图在卡片内均匀分布 |
| `.offer-grid` | `display:flex; flex-wrap:wrap` | 桌面端 199 张商品卡片自动排成每行 5 张 |
| `.offer-tags` | `display:flex; flex-wrap:wrap` | 多个优惠/服务标签横向排列并裁剪溢出 |
| `.offer-company` | `display:flex; justify-content:space-between; align-items:center` | 商家名称与回头率、旺旺图标分居两侧 |
| `.assistant-title` / `.form-row` | `display:flex; justify-content:space-between` / `align-items:center` | 采购助手标题栏、表单标签与控件水平对齐 |
| `.footer-main` | `display:flex; flex-wrap:wrap` | 左侧 Logo 与右侧页脚链接两栏并排 |

#### 3.3.2 Grid 网格布局

Grid 主要承担响应式重排任务，桌面端则优先使用更贴近原站的 Flex / 普通流：

- 当视口 ≤1279px 时，`.category-list` 变为 `grid-template-columns: repeat(2, minmax(0, 1fr))`，12 行品类变成两列六行。
- `.hot-board` 在平板端为 `repeat(2, minmax(0, 1fr))` 两列网格，在 ≤767px 时变为单列；每张卡片的 `.hot-card-content` 为三列等宽网格。
- `.offer-grid` 在平板端使用 `repeat(auto-fill, minmax(158px, 1fr))`，根据容器宽度自动决定列数；手机端固定为两列，≤359px 超窄屏改为单列。
- 网格单元使用 `minmax(0, 1fr)` 与 `min-width:0` 思路约束，避免图片或长标题把卡片撑破；移动端图片配合 `aspect-ratio: 1` 保持正方形。

#### 3.3.3 定位布局

| 定位类型 | 元素 | 关键属性 |
| --- | --- | --- |
| 相对定位 | `.hero-inner`、`.search-form`、`.offer-card`、`.promo-card`、`.offers-header` | `position:relative`，作为绝对定位子元素的参照物 |
| 绝对定位 | `.category-panel` | `position:absolute; top:20px; left:0`，压在榜单区左侧 |
| 绝对定位 | `.search-camera` | `top:19px; right:113px`，固定在搜索框内右侧 |
| 绝对定位 | `.search-submit` | `top:6px; right:6px`，位于圆角搜索框内部 |
| 绝对定位 | `.title-shadow` | `left:25.5px; bottom:13.5px`，垫在「为你推荐」标题下方 |
| 绝对定位 | `.ww-link` | `right:11px; bottom:14px`，把旺旺链接叠在商品卡片底部 |
| 绝对定位 | `.offer-dacu-icon` | `top:0; left:0; z-index:1`，把活动角标叠在榜单图片左上角 |
| 绝对定位 | `.select-wrap::after` | 伪元素画下拉箭头，`pointer-events:none` 不拦截点击 |
| 固定定位 | `.assistant-panel` / `.assistant-dock` | `position:fixed; right:76px/bottom:20px` 与 `right:0/bottom:80px` |
| 固定定位 | `.scroll-search` | `position:fixed; top:0; left:0; z-index:999` |
| 固定定位 | `.skip-link` | 默认移出视口，键盘聚焦时滑入，方便无障碍跳转 |

层级关系：普通内容 < 头部 `z-index:20` < 顶部工具栏 `50` < 滚动搜索条 `999` < 采购助手抽屉 `9999` < 采购助手面板 `99999`。通过 `z-index` 明确浮层层级，避免遮挡错乱。

#### 3.3.4 盒子模型

- 全局使用 `*, *::before, *::after { box-sizing: border-box; }`，让宽度/高度包含 `padding` 与 `border`，便于精确还原固定尺寸卡片。
- 典型计算 1：`.assistant-card` 设 `width:280px; padding:16px 20px 20px`，在 `border-box` 下实际内容宽为 `280 - 20 - 20 = 240px`，因此标题、提示、输入行均以 240px 布局。
- 典型计算 2：`.category-panel` 设 `width:220px; height:412px; padding:16px 0 0 24px`，内容区宽 196px，与 `.hero-inner` 中绝对定位的 220px 占位对应。
- 典型计算 3：`.offer-card` 固定 234×371px，内部 `.offer-link` 为 `1px` 边框、12px 圆角并 `overflow:hidden`，图片区 234×234px；标题高 28px（上内边距 10px），价格区 33px，标签高 14px、上外边距 10px，商家栏高 39px、上外边距 10px。
- 外边距控制：标题区、价格区、标签区、商家栏通过 `margin-top`、`padding`、固定高度与 `overflow:hidden` 配合，做到多行卡片高度一致；文字溢出使用 `text-overflow:ellipsis; white-space:nowrap`。
- 背景裁剪：按钮、标签、圆角卡片、品类面板通过 `border-radius` 与 `overflow:hidden` 实现圆角裁切；图片默认 `display:block` 消除行内图片的基线空隙。

### 3.4 字体、字号与颜色设计

#### 3.4.1 字体设置

- 正文默认字体栈：

  ```css
  font-family: Roboto, "Helvetica Neue", Helvetica, Tahoma, Arial,
               "PingFang SC", "Microsoft YaHei", sans-serif;
  ```

- 正文字号 `12px`，基准行高 `1.2857`；导航、提示与标签根据层级使用 `12 / 13 / 14 / 16 / 18 / 22 / 28 / 30px`。
- 字重：普通正文 `400`；品类标题、面板标题等 `500`；搜索按钮、价格、推荐标题等 `600`；热卖榜标题 `700`。
- 品类图标使用 `@font-face` 引入本地 `assets/fonts/cp-menu-iconfont.woff`，设置 `font-family:"cp-menu-iconfont"`、`font-size:30px`、`line-height:12px`、`-webkit-font-smoothing:antialiased`，以字体字形绘制 12 个线性图标，避免额外切图。
- 列表标题、商家名、回头率等通过 `overflow:hidden + text-overflow:ellipsis + white-space:nowrap` 处理不同长度的文本，保证卡片整齐。

#### 3.4.2 颜色规范

| 用途 | 色值 | 应用示例 |
| --- | --- | --- |
| 品牌主色 | `#ff4000` | 搜索框描边、推荐标题、价格、优惠标签、悬停标题与边框 |
| 搜索按钮渐变 | `#ff640f → #ff0909`（124°） | 头部「搜 索」按钮、热卖价格背景 |
| 页面主背景 | `#f2f2f2` | 榜单区与推荐区背后的浅灰底 |
| 页脚背景 | `#ebebeb` | 页脚整块区域 |
| 纯白 | `#ffffff` | 头部、搜索框、品类面板、榜单卡片、商品卡片、固定抽屉 |
| 主要文字 | `#222` / `#333` | 商品标题、正文、品类词 |
| 次要文字 | `#666` / `#888` / `#999` / `#bbb` | 助手说明、页脚链接、销量、回头率、备案与版权信息 |
| 链接蓝 | `#0072fd` / `#07f` | 助手「去登录」及用户协议链接 |
| 分隔线 | `#ddd` / `#efefed` / `#f4f4f4` | 顶部栏底边、商品商家栏上边框、推荐标题区底线 |
| 提交按钮 | `#ff5b00` | 采购助手「提交采购需求」，悬停加深为 `#f05200` |

#### 3.4.3 圆角、边框、阴影与背景

- 圆角：搜索框与按钮使用 `100px` 全圆角；榜单卡片 `16px`；推荐大面板 `18px`；商品卡片 `12px`；采购助手输入框 `6px`、多行文本框外框 `8px`。
- 边框：品类/榜单/商品分别使用白色、浅灰 `#efefed`、悬停橙色 `#ff4000` 边框；活动卡固定橙色边框。
- 阴影：头部底部 `0 4px 6px rgba(0,0,0,.03)`；榜单与品类卡片浅阴影；采购助手 `0 1px 18px rgba(0,0,0,.08)`；多行文本框 `0 2px 4px rgba(0,0,0,.1)`；商品悬停增加橙色系柔和阴影。
- 背景：Logo、相机、采购助手背景、角标、页脚徽章均使用本地 `background-image`；页脚五枚徽章通过 `background-position` 使用一张雪碧图；搜索按钮与高亮指示点使用 CSS 渐变。
- 图像适配：榜单图 `object-fit:contain` 保留完整商品图；推荐商品图 `object-fit:cover` 填满 234×234px 图片区；图标类图片使用固定宽高与 `object-fit:contain`。

### 3.5 纯 CSS 交互与动画

#### 3.5.1 复选框实现采购助手开合

采购助手的默认状态为展开。页面只使用一个隐藏复选框，两个 `label` 的 `for` 都指向它：

```html
<input class="assistant-toggle" id="assistant-toggle" type="checkbox" checked>
<aside class="assistant-panel">...<label for="assistant-toggle">关闭</label>...</aside>
<label class="assistant-dock" for="assistant-toggle">采购助手</label>
```

```css
.assistant-toggle:checked ~ .assistant-panel { display: block; }
.assistant-panel { display: none; position: fixed; right: 76px; bottom: 20px; z-index: 99999; }
```

- 点击面板右上角 `×` 对应的 `label`，复选框取消选中，面板 `display:none`，右侧固定抽屉保留。
- 点击抽屉对应的 `label`，复选框恢复选中，面板重新显示。
- 复选框本身通过 `clip-path: inset(50%)` 视觉隐藏但保留键盘焦点能力；`:focus-visible` 时给抽屉描边，支持键盘 Tab + 空格切换。

#### 3.5.2 CSS 滚动驱动悬浮搜索

```css
@supports (animation-timeline: scroll()) {
  .scroll-search {
    display: flex;
    visibility: hidden;
    animation: scroll-search-reveal linear both;
    animation-timeline: scroll(root block);
    animation-range: 190px 260px;
  }
}
```

- `animation-timeline: scroll(root block)` 直接把根元素的滚动进度映射成动画进度，不需要 `scroll` 事件监听。
- 190px 之前完全隐藏，190–260px 之间由上方滑入并淡入，之后保持可见；回到顶部后反向隐藏。
- 外层用 `@supports` 做特性检测，不支持滚动时间线的浏览器不会出现错位，只保留原头部搜索框，页面功能不受影响。

#### 3.5.3 悬停、聚焦与过渡

- 导航链接悬停变橙；头部功能入口、品类词、榜单标题、商品标题与边框在 `:hover` 时变色。
- 商品图 `transform:scale(1.05)`、榜单图 `scale(1.04)`、旺旺图标 `scale(1.2)`、采购助手关闭按钮旋转 90°，均配合 `transition` 平滑过渡。
- 搜索框与表单控件通过 `:focus-visible`、`:focus-within` 提供可见焦点环和边框变色。
- `@media (prefers-reduced-motion: reduce)` 下把过渡/动画时长压缩到接近 0 并隐藏滚动动画搜索条，尊重用户的减少动态效果偏好。
- 另有 `@media print` 打印样式，隐藏工具栏、搜索栏与悬浮层，并将商品网格重排为三列。

### 3.6 响应式布局与媒体查询

| 媒体查询 | 布局变化 |
| --- | --- |
| 默认（≥1440px） | 头部功能区内宽 1400px，内容区 1280px 居中，推荐区每行 5 张卡片 |
| `(max-width:1439px) and (min-width:1280px)` | 顶部工具栏与头部宽度收为 1200px，避免横向滚动；主体仍保持 1280px 桌面版式 |
| `(max-width:1279px)` | 切换为流式布局：头部内边距 16px，搜索框最大宽 660px；品类面板回到普通文档流并变成两列 Grid；热卖榜两列 Grid；推荐商品 `auto-fill + minmax(158px,1fr)` 自适应列数；隐藏桌面固定采购助手；页脚改为单列与可换行链接；备案徽章换行 |
| `(max-width:767px)` | 热卖榜改为单列；推荐商品固定两列；标题副文案换行；标签字号缩小；隐藏部分次要信息（回头率）以适配窄卡片；价格与成交件数改为上下排列；隐藏卡片标题内的小图标以保留标题文字空间 |
| `(max-width:359px)` | 顶部工具栏隐藏「手机阿里」文字和注册入口；推荐商品改为单列，避免 320px 超窄屏内容过度拥挤 |

图片在移动端通过 `width:100%; aspect-ratio:1; object-fit:cover` 随卡片等比缩放；商品面板圆角、间距同步缩小，保持视觉连续。

### 3.7 表单与链接的原生实现

- **头部搜索**：`<form action="https://www.1688.com/zw/page.html" method="get" target="_blank">`，隐藏域传递 `hpageId=old-sem-pc-list` 与 `cosite=msdaohang`，关键词输入框 `name="keywords"`，按钮 `type="submit"`，完全由浏览器原生提交。
- **滚动搜索条**：同一官方搜索地址与相同隐藏参数，窄表单结构，原生提交。
- **采购助手**：使用 `role="form"` 的容器承载原生 `input`、`textarea`、`select`。它不是会提交数据的 `<form>`，没有 `action`，因此页面本身不收集、不发送用户填写的信息；其主按钮是普通链接，跳转官方登录页。
- **下拉选择**：`<select>` 保留三种采购周期选项，使用 `appearance:none` 隐藏浏览器默认箭头，由 `.select-wrap::after` 绘制统一风格的细线箭头。
- **外链安全**：外部链接统一使用 `target="_blank"` 与 `rel="noopener"`，推广/登录类链接附加 `nofollow`；无障碍跳转与顶部「网站无障碍」指向页面内锚点 `#main-content`。

### 3.8 可访问性设计

- 语义化地标：`header`、`nav`、`main`、`section`、`aside`、`article`、`footer`，屏幕阅读器可识别页面区域。
- 图片替代文本：商品图、榜单图、页脚 Logo 有中文/英文 `alt`；纯装饰图标 `alt=""` 且设置 `aria-hidden`。
- 表单可访问性：每个输入框、文本域、下拉框都有显式 `<label for>` 或 `aria-label`，必填项用 `aria-required="true"`。
- 键盘可访问：跳转链接、链接和原生表单控件均可 Tab 聚焦；`:focus-visible` 提供橙色轮廓；采购助手复选框虽视觉隐藏仍可键盘切换。
- 动效可访问性：支持 `prefers-reduced-motion`；滚动悬浮搜索条在降低动态偏好下直接隐藏。
- 链接语义：商品卡片避免嵌套交互元素；旺旺外链有独立可读标签。

### 3.9 素材本地化

- 页面包含 235 个图片/图标文件（商品图、榜单图、活动海报、Logo、图标、背景、雪碧图等）、1 个本地字体和 1 个样式文件；这些资源全部位于 `assets/`，通过相对路径引用。
- 页面运行时不请求任何外部图片、字体、样式或脚本；断网时除点击外链外，页面仍可完整显示与操作。
- 商品图按 URL 内容哈希去重：199 张卡片中部分商品复用同一张图，最终保存 197 张唯一商品图；重复商品图片共享同一文件，降低仓库体积。

### 3.10 浏览器兼容性

- 主要面向现代桌面与移动浏览器：Microsoft Edge、Google Chrome、Firefox、Safari 的较新版本。
- Flex、Grid、定位、媒体查询、CSS 过渡与原生表单为广泛支持特性，是页面的基础能力。
- `animation-timeline: scroll()` 属于渐进增强：Chromium/Edge 等支持时出现滚动搜索条；不支持时该悬浮条保持 `display:none`，不影响头部搜索与其他内容。
- 没有使用 IE 专属滤镜或已废弃的浮动布局来搭建骨架。

## 四、项目目录结构

```text
porject/
├─ index.html                         # 唯一页面入口，含全部板块与 199 张商品卡片
├─ assets/
│  ├─ css/
│  │  └─ style.css                    # 全部手写样式、动画、响应式与打印样式
│  ├─ fonts/
│  │  └─ cp-menu-iconfont.woff        # 品类市场线性图标字体
│  └─ images/
│     ├─ site/                        # Logo、头部图标、页脚徽章雪碧图、旺旺图标等
│     ├─ assistant/                   # 采购助手背景、头像、关闭与登录图标
│     ├─ hotlist/                     # 12 张榜单商品图 + 活动角标
│     ├─ offers/                      # 197 张唯一商品图 + 5 个严选/商家标识
│     └─ slider/                      # 推荐流中的竖版活动海报
├─ preview-desktop.png                # 1920×1080 桌面端截图
├─ preview-mobile.png                 # 390×844 手机端截图
├─ README.md                          # 项目中文说明（本文件）
└─ README.en.md                       # 英文摘要
```

技术结构是「单页面 + 外置样式 + 本地静态资源」，没有运行时数据层、路由层或组件框架：

```text
浏览器
  └─ index.html（HTML5 结构 + 本地资源引用）
       ├─ assets/css/style.css（布局、视觉、交互、响应式）
       ├─ assets/fonts/*（@font-face 图标）
       └─ assets/images/*（商品图、图标、背景）
```

## 五、运行方式

### 方式一：直接打开（推荐）

克隆或下载仓库后，直接双击 `index.html`，用现代浏览器打开即可，不需要安装任何依赖或执行构建。

```bash
git clone https://gitee.com/zhou-junpu/porject.git
# 或从 GitHub 克隆
git clone https://github.com/zhp1233/project.git
```

### 方式二：静态服务器

```bash
cd porject
python -m http.server 8080
# 浏览器访问 http://localhost:8080
```

页面没有后端接口、数据库或环境变量，两种方式展示效果一致。点击商品、登录、注册等外链需要联网并跳转到 1688 官方站点。

## 六、验证结果

最终文件在同一台 Windows 机器上使用无头 Edge（Chromium）检查，结果如下：

| 检查项 | 结果 |
| --- | --- |
| JavaScript 脚本数量 | `document.scripts.length === 0`；无内联事件属性、无 `javascript:` 链接、无统计/埋点脚本 |
| 外部运行时资源 | 无外部 `src` / 样式表 / 字体 / 图片请求；全部为本地相对路径 |
| 图片加载 | 页面 364 个 `<img>` 引用全部加载成功，`naturalWidth` 均不为 0 |
| 桌面端高度 | 1920×1080 下 `scrollHeight = 16563px`，与原页快照一致 |
| 桌面端像素对比 | 首屏约 97.3% 像素完全一致，平均绝对色差约 1.12/255；差异主要来自系统字体抗锯齿与顶部工具栏细节 |
| 采购助手开合 | 默认可见；点击关闭后复选框取消、面板 `display:none`、抽屉保持可见；点击抽屉恢复显示 |
| 采购周期下拉 | 正常采购（14天）、紧急采购（7天）、大宗采购（30天）三项可正常选择，输入框可填写 |
| 滚动搜索条 | 顶部 `visibility:hidden / opacity:0`；滚动到 900px 时可见、不透明、固定于顶部 54px；回顶后隐藏 |
| 响应式溢出 | 1920、1440、1366、1280、1024、768、430、390、320px 宽度下均 `scrollWidth === innerWidth`，无横向滚动条 |
| 响应式列数 | 1024px 推荐区 5 列；768px 4 列；430/390px 2 列；320px 单列；平板榜单两列，手机榜单单列 |

## 七、项目亮点、不足与改进方向

### 项目亮点

1. **零脚本完成交互**：用复选框技巧替代面板显隐脚本，用原生表单替代搜索事件处理，用 CSS 滚动时间线替代滚动监听，体现对 HTML/CSS 能力的深入运用。
2. **布局技术覆盖全面**：Flex、Grid、相对/绝对/固定定位、普通文档流、盒子模型、背景雪碧图、图标字体、渐变、阴影、圆角与过渡均在真实页面中有明确落点。
3. **视觉还原与工程整洁兼顾**：199 张卡片、页脚低对比文字、固定采购助手等细节均按原站尺寸还原；同时页面无框架、无第三方资源、目录清晰，可直接提交与离线演示。
4. **响应式并非简单缩放**：桌面端保持原站固定规格，平板和手机端重新编排信息层级，并处理窄屏文字溢出与隐藏次要信息。

### 不足与改进方向

- 本项目是**首页静态复刻**，没有独立登录/注册、商品详情、购物车结算、订单查询、个人中心等后端页面；若课程要求完整电商闭环，可在后续课程中补充多页面路由与后端接口。
- 活动轮播卡片当前为静态海报，后续可在保持「少 JS」原则下用 CSS 关键帧实现有限的自动轮播，并补充 `prefers-reduced-motion` 暂停策略。
- 数据为抓取时的静态快照，商品价格、榜单与推荐内容不会实时更新；可改为 JSON 数据源 + 服务端模板或前端框架重新渲染。
- 图片搜索相机图标目前仅还原视觉；如需真实识图，需要接入上传接口和图像搜索服务。
- 顶部工具栏与页脚的小字在低对比配色下接近原站风格，若按 WCAG AA 严格评估，可适当加深灰色文字颜色。

## 八、版权与提交说明

- **Gitee 仓库**：<https://gitee.com/zhou-junpu/porject>（`master` 分支）
- **GitHub 仓库**：<https://github.com/zhp1233/project>（`main` 分支）
- **GitHub Pages 在线地址**：<https://zhp1233.github.io/project/>
- **入口文件**：`index.html`
- **说明文档**：`README.md`（中文）、`README.en.md`（英文摘要）
- 本项目为非官方课程学习作品，与阿里巴巴集团 / 1688 官方无关。1688、Alibaba Group 品牌标识、商品图片、文案及字体等素材来自公开页面的渲染快照，仅用于学习与页面重构练习，不作商业再发布或冒充官方服务。
