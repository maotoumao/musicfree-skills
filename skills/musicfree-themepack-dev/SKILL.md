---
name: musicfree-themepack-dev
description: >
    开发 MusicFree 桌面版主题包（.mftheme）。
    当用户要求制作、设计、修改 MusicFree 桌面版主题，或要求根据参考图、配色、风格描述生成主题时使用。
---

# MusicFree 桌面版主题包开发

主题包是一个 ZIP 压缩包（扩展名 `.mftheme`），核心是一份 CSS：应用在 `:root` 上定义了一套 CSS 变量（默认是暗色主题），主题包的 `index.css` 覆盖其中需要改变的变量，未覆盖的保持默认值。`index.css` 会作为普通样式表注入主窗口，也可以写其他选择器。

参考文档：

- [references/css-variable-reference.md](references/css-variable-reference.md)：全部 CSS 变量、默认值、覆盖规则（写 CSS 前必读）
- [references/iframe-guide.md](references/iframe-guide.md)：动态背景（iframe）
- [references/packaging-checklist.md](references/packaging-checklist.md)：打包、安装测试、排错、提交到主题市场

## 行为准则

1. **你看不到渲染效果**：配色、背景、覆盖范围等决策都要先用文字描述给用户并得到确认，再写代码；不要自行判断"好看"
2. **最小覆盖**：暗色主题只覆盖需要改变的变量；结构性变量（层级、字号、间距、布局尺寸、动效等）不要覆盖
3. **浅色主题例外**：默认值全是暗色，浅色主题必须覆盖全部颜色类变量（背景、填充、文本、边框、状态色、收藏色）以及阴影，否则会残留暗色
4. **用户可能没有前端基础**：解释术语；描述颜色时同时给出色值和直观说法（如 `rgb(52, 211, 153)`，翡翠绿）；每次给 2-3 个方案让用户选择或混合

## 工作流程

1. **收集需求**（一次问全）：主题名称；暗色 / 浅色 / 纯黑；风格意图（氛围词、参考色、参考图、详细描述均可）；可选：作者名、描述、是否需要背景图或动态背景、自有图片素材
2. **定风格**：给出 2-3 个方向，每个包含品牌色、明暗基调、背景形式（纯色 / 渐变 / 图片 / 动态）。用户需求已经很具体时可跳过
3. **定调色板**：按品牌色、背景层级、文本层级、边框、状态色（如需）分组展示，等用户确认
4. **写 `index.css`**：把调色板映射到变量，参照 css-variable-reference.md
5. **增强（可选）**：背景渐变或背景图、阴影 / 模糊风格、动态背景（见 iframe-guide.md）
6. **打包测试**：生成 `config.json`，打包为 `.mftheme`，指导用户安装检查（见 packaging-checklist.md）
7. **迭代**：根据用户反馈微调，重新打包测试，通常需要 2-3 轮
8. **提交到主题市场（可选）**：见 packaging-checklist.md

## 文件结构

```
my-theme/
├── config.json      # 必须
├── index.css        # 必须
├── imgs/            # 可选：图片
└── iframes/         # 可选：动态背景
    └── app.html
```

ZIP 内部的根目录就是这些文件，不能再套一层文件夹。

## config.json

```json
{
    "name": "主题名称",
    "preview": "@/imgs/preview.webp",
    "description": "主题描述",
    "author": "作者",
    "authorUrl": "https://...",
    "version": "0.0.1",
    "iframe": { "app": "@/iframes/app.html" },
    "blurHash": "..."
}
```

| 字段 | 说明 |
| --- | --- |
| `name` | 必填，缺少时无法安装 |
| `preview` | 主题卡片的预览：图片路径（`@/` 开头）或 `#` 开头的十六进制色值（如 `"#1a1a2e"`） |
| `thumb` | 可选，卡片缩略图，设置后优先于 `preview` 显示 |
| `description` / `author` / `authorUrl` | 展示信息 |
| `version` | `x.y.z` 格式，更新主题时递增 |
| `iframe.app` | 动态背景入口：主题包内的 HTML（`@/iframes/app.html`）或 `http(s)` 地址 |
| `blurHash` | 有 iframe 时可选，iframe 加载完成前显示的模糊占位图 |

提交到主题市场时还有额外要求（见 packaging-checklist.md）。

## `@/` 路径

`@/` 指向主题包根目录，安装时会替换为本地 `file://` 绝对路径。只在以下位置生效：CSS 的 `url(...)` 与 `@import`、HTML 的 `src` / `href` 属性、`config.json` 的路径字段。

## 背景图

`--bg-image` 作用在主窗口 `body` 上，应用只设置了 `background-image`。用图片做背景时必须同时补上尺寸规则，否则图片会平铺：

```css
:root {
    --bg-image: url(@/imgs/bg.webp);
}

body[data-window='main'] {
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
```

背景图上方的侧边栏是半透明的，常见做法是给它加毛玻璃：`.l-sidebar { backdrop-filter: blur(var(--blur-sm)); }`。
