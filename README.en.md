# 1688 Homepage — Pure Static Front-end Course Project

> **Gitee repository:** <https://gitee.com/zhou-junpu/porject>  
> **GitHub repository:** <https://github.com/zhp1233/project>  
> **Live demo (GitHub Pages):** <https://zhp1233.github.io/project/>  
> **Stack:** HTML5 · CSS3 · Flexbox · CSS Grid · Positioning · Box Model · Responsive Design · **Zero JavaScript**
>
> 中文详细说明请阅读 [README.md](README.md)。

![Desktop preview](preview-desktop.png)

<p align="center"><img src="preview-mobile.png" width="280" alt="Mobile preview"></p>

## Live Demo & Repositories

- **GitHub Pages:** <https://zhp1233.github.io/project/>
- **GitHub:** <https://github.com/zhp1233/project>
- **Gitee:** <https://gitee.com/zhou-junpu/porject>

## Overview

This is a course project that recreates a public **1688 homepage** snapshot as a single, dependency-free static page. All layout and interactions are written by hand in `index.html` and `assets/css/style.css`; there is no JavaScript, framework, package manager, bundler, or external runtime request. Images, icon fonts and backgrounds are stored locally under `assets/`, so the page also works offline.

On a 1920×1080 viewport the rebuilt page has the same total document height as the reference (**16563px**), with about **97.3%** of first-screen pixels matching exactly. The remaining differences come mainly from system-font antialiasing and small top-toolbar details.

## Page Sections

| # | Section | Main content | Main techniques |
| --- | --- | --- | --- |
| 1 | Top utility bar | Mobile Alibaba, login/register entry, messages, Wangwang icon, and a row of quick links with `N` and cart-count badges | Flexbox space-between, CSS carets, badges, `z-index` |
| 2 | Brand and action bar | 1688 logo, cart, messages, browser-plugin download, login entry | Flexbox, background images, hover states |
| 3 | Search bar | 984×60px pill input, camera icon, gradient search button | Native form, absolute positioning, gradients, border radius, focus styles |
| 4 | Category market | 12 category rows / 25 links with outline icons | Absolute positioning, local `@font-face` icon font, Flexbox rows |
| 5 | Hot-sale boards | Four boards with 12 product images and activity badges | Flex wrap, rounded cards, shadows, overflow clipping, hover zoom |
| 6 | Recommendation feed | 199 product cards with image, title, price, sales, tags, seller mark, repurchase rate and Wangwang icon | Flexbox wrapping, detailed box model, ellipsis, absolute overlay link, hover states |
| 7 | Promotional carousel card | One vertical campaign poster with three indicator dots | **Static visual only**; absolute-positioned dots and rounded clipping, no autoplay |
| 8 | Floating procurement assistant | Title, hint, goods/phone inputs, requirements textarea, cycle select, login note, agreement, submit button and fixed dock | `position:fixed`, hidden checkbox + `label` toggle, native controls |
| 9 | Sticky search bar on scroll | Compact logo and search form that slide in after scrolling | CSS scroll-driven animation (`animation-timeline: scroll()`) inside `@supports` |
| 10 | Footer | Alibaba Group logo, three groups of links, four rows of legal/copyright text, five badges and accessibility emblem | Flexbox, inline-block layout, CSS sprite with `background-position` |

### Scope of login, carousel, detail pages and forms

- **Login / Register:** entries are present in the top bar and header, but they are ordinary links to official 1688 pages. There is no local account system or backend.
- **Carousel:** the promotional slot in the feed is recreated as a static poster with three decorative indicators. Autoplay and slide switching are not implemented.
- **Product list:** implemented in HTML/CSS with 199 cards. Each card links to the official detail URL derived from its offer ID. No local product-detail page is included because the target is a homepage.
- **Search:** native `GET` forms open official 1688 search results in a new tab. The camera icon is a visual element only.
- **Procurement assistant:** the panel can be closed/reopened with CSS only, and the native inputs/textarea/select are editable. It is not a data-collecting form; its submit button links to the official login page and sends none of the entered fields.
- **Cart, messages and orders:** only navigation entries and visual states are reproduced.

## Technologies Used

### 1. HTML5

Semantic landmarks and content elements (`header`, `nav`, `main`, `section`, `aside`, `article`, `figure`, `footer`), native forms and controls, descriptive `alt` text, `label for`, `aria-*` attributes, lazy/eager image loading, and explicit image dimensions.

### 2. CSS Layout

- **Normal flow and box model:** global `box-sizing:border-box`; explicit widths, heights, paddings, borders, radii and margins reproduce fixed card geometry. The 280px assistant card with 20px horizontal padding has a 240px content width; each offer card is 234×371px with a 234×234px image area.
- **Flexbox:** top bar, header logo/actions, search centering, category rows, hot boards, board image rows, offer grid, tags, seller meta, assistant title/form rows and footer columns.
- **CSS Grid:** used for responsive reflow at ≤1279px — two-column categories, two-column hot boards, three-column board images, `repeat(auto-fill, minmax(158px, 1fr))` product columns, two columns on phones and one column on very narrow screens.
- **Positioning:** relative/absolute pairs for category overlay, in-input camera and submit button, title underline, Wangwang link, activity badge and select arrow; fixed positioning for the assistant panel/dock, sticky search bar and skip link. A deliberate `z-index` scale prevents floating layers from colliding.
- **Overflow and clipping:** `overflow:hidden`, `border-radius`, `text-overflow:ellipsis`, `white-space:nowrap` and `aspect-ratio` keep card heights uniform across desktop and mobile.

### 3. Typography, Colour and Visual Styling

- Body font stack: `Roboto, "Helvetica Neue", Helvetica, Tahoma, Arial, "PingFang SC", "Microsoft YaHei", sans-serif`.
- Local `@font-face` icon font `cp-menu-iconfont.woff` for category icons; sizes 12/13/14/16/18/22/28/30px; weights 400/500/600/700.
- Brand orange `#ff4000`; button gradient `#ff640f → #ff0909`; grey backgrounds `#f2f2f2` and `#ebebeb`; text hierarchy `#222/#333/#666/#888/#999/#bbb`; link blue `#0072fd`.
- Linear gradients, multiple border radii, shadows, background images, `object-fit`, CSS-drawn carets, and a CSS sprite for footer badges.

### 4. CSS-only Interaction and Animation

- **Assistant toggle:** hidden `<input type="checkbox" checked>` + two `<label for>` controls; `:checked ~ .assistant-panel` changes the panel between `display:none` and `display:block`.
- **Scroll reveal:** `animation-timeline: scroll(root block)` with `animation-range:190px 260px`; unsupported browsers keep the bar hidden via `@supports`.
- **Feedback:** `:hover`, `:focus-visible`, `:focus-within`, transitions, transform scaling/rotation; `prefers-reduced-motion` support and print styles.
- No `<script>`, inline event handler, `javascript:` URL or tracking code.

### 5. Responsive Breakpoints

| Breakpoint | Behaviour |
| --- | --- |
| ≥1440px | Original fixed desktop composition: 1400px header, 1280px content, 5 offers per row |
| 1280–1439px | Header/top bar narrow to 1200px; desktop content remains fixed at 1280px |
| ≤1279px | Fluid header, grid-based categories/hot boards/offers, assistant hidden, single-column footer |
| ≤767px | Single-column hot boards, two-column offer grid, compact card typography, secondary info hidden |
| ≤359px | Ultra-narrow fallback: one-column offers and simplified top bar |

All tested widths from 320px to 1920px have no horizontal overflow (`scrollWidth === innerWidth`).

### 6. Localization and Accessibility

235 image/icon files, one local font and one stylesheet are loaded through relative URLs; there are no third-party runtime requests. The page provides a skip link, landmarks, labels, meaningful `alt` text, `aria-required`, keyboard-operable controls and visible focus styles.

## Project Structure

```text
porject/
├─ index.html                  # Single entry with all sections and 199 cards
├─ assets/
│  ├─ css/style.css           # Handwritten styles, animations and responsive rules
│  ├─ fonts/cp-menu-iconfont.woff
│  └─ images/{site,assistant,hotlist,offers,slider}/
├─ preview-desktop.png
├─ preview-mobile.png
├─ README.md                   # Full Chinese documentation
└─ README.en.md
```

## Run Locally

```bash
git clone https://gitee.com/zhou-junpu/porject.git
# or clone from GitHub
git clone https://github.com/zhp1233/project.git
# Option A: open index.html directly in a modern browser
# Option B: static server
cd porject
python -m http.server 8080
# visit http://localhost:8080
```

No install, build or environment variables are required.

## Verification Summary

- `document.scripts.length === 0`; no inline handlers, no `javascript:` links.
- All external resource references are absent; every local asset exists and all 364 `<img>` elements load successfully.
- 1920×1080 desktop height 16563px; first-screen exact-pixel match ≈97.3%, mean absolute channel difference ≈1.12/255.
- Assistant closes via its label and reopens from the dock; native fields and select accept input.
- Sticky search is hidden at top and visible at `scrollY=900`; hides again after returning to top.
- No horizontal overflow at 1920, 1440, 1366, 1280, 1024, 768, 430, 390 and 320px.

## Copyright

This is an unofficial course project for learning and front-end reconstruction practice. Brand marks, product imagery, text and fonts originate from the public reference page and remain the property of their respective owners. It is not affiliated with 1688 or Alibaba Group and must not be used for commercial republication or to impersonate the official service.
