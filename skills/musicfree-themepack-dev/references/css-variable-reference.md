# CSS 变量参考

MusicFree 桌面版在 `:root` 上定义的全部变量，默认值即内置暗色主题。实际写法可参考 [MusicFreeThemePacks](https://github.com/maotoumao/MusicFreeThemePacks/tree/v1/source/themes) 中的主题。

覆盖等级：

- **必须**：不覆盖就没有换肤效果
- **建议**：覆盖后主题才完整；浅色主题必须覆盖
- **风格**：按设计意图决定
- **慎重**：默认不动，只在用户明确要求极端风格时调整，并提醒用户部分组件可能显示异常
- **禁止**：结构性变量，覆盖会破坏布局或交互

## 配色原则

- 品牌色的 `fill-brand`、`text-brand`、`border-brand` 用同一色相；`text-on-brand` 必须在 `fill-brand` 上清晰可读
- 背景按层级递进：`base` 最底，`surface` → `surface-raised` → `modal` / `popover` 越来越"高"
- 暗色主题的填充、边框、弱化文本基于 `rgba(255, 255, 255, x)`；浅色主题对应改为 `rgba(0, 0, 0, x)`，阴影 alpha 降到约 0.04-0.15，遮罩 `--color-bg-overlay` 仍用暗色
- 状态色（信息 / 警告 / 危险）一般保持默认；品牌色与某个状态色色相冲突时再调整该状态色
- 纯黑（AMOLED）：`--color-bg-base` 设为 `rgb(0, 0, 0)`，阴影设为 `none`，`--bg-image` 设为 `none`，层级用低透明度白色叠加区分
- 玻璃质感：背景类变量用半透明值（alpha 0.3-0.7），需要配合背景图或动态背景，可适当增大模糊值
- 扁平风格：阴影设为 `none`，模糊设为 `0px`，层级用实色区分

## 1. Background（背景）

| 变量 | 默认值 | 用途 | 等级 |
| --- | --- | --- | --- |
| `--color-bg-base` | `rgb(18, 18, 18)` | 页面底色 | 必须 |
| `--color-bg-sidebar` | `rgba(30, 30, 30, 0.4)` | 左侧导航栏 | 建议 |
| `--color-bg-player` | `rgba(25, 25, 25, 0.9)` | 底部播放栏 | 建议 |
| `--color-bg-surface` | `rgba(255, 255, 255, 0.04)` | 卡片、列表行悬停、设置区块 | 建议 |
| `--color-bg-surface-raised` | `rgba(255, 255, 255, 0.08)` | 输入框、标签等需要从 surface 中突出的元素 | 建议 |
| `--color-bg-drawer` | `rgba(24, 24, 27, 0.95)` | 播放队列抽屉 | 建议 |
| `--color-bg-overlay` | `rgba(0, 0, 0, 0.6)` | 弹窗遮罩 | 建议 |
| `--color-bg-modal` | `rgb(30, 30, 30)` | 弹窗 | 建议 |
| `--color-bg-popover` | `rgba(30, 30, 30, 0.95)` | 右键菜单、下拉菜单 | 建议 |
| `--color-bg-fullscreen` | `rgb(18, 18, 18)` | 全屏播放页底色 | 建议 |
| `--color-bg-placeholder` | `rgb(39, 39, 42)` | 封面、头像占位 | 建议 |

## 2. Fill（填充）

| 变量 | 默认值 | 用途 | 等级 |
| --- | --- | --- | --- |
| `--color-fill-brand` | `rgb(52, 211, 153)` | 品牌色：主按钮、进度条、高亮 | 必须 |
| `--color-fill-brand-hover` | `rgba(52, 211, 153, 0.85)` | 品牌色悬停 | 建议 |
| `--color-fill-brand-muted` | `rgba(52, 211, 153, 0.15)` | 选中行、标签背景 | 建议 |
| `--color-fill-neutral` | `rgba(255, 255, 255, 0.1)` | 普通按钮 / 控件 | 建议 |
| `--color-fill-neutral-hover` | `rgba(255, 255, 255, 0.16)` | 悬停 | 建议 |
| `--color-fill-neutral-active` | `rgba(255, 255, 255, 0.2)` | 按下 | 建议 |
| `--color-fill-subtle` | `rgba(255, 255, 255, 0.05)` | 最弱的背景区分 | 建议 |
| `--color-fill-subtle-hover` | `rgba(255, 255, 255, 0.1)` | 悬停 | 建议 |

## 3. Text（文本）

| 变量 | 默认值 | 用途 | 等级 |
| --- | --- | --- | --- |
| `--color-text-primary` | `rgb(255, 255, 255)` | 标题、正文 | 必须 |
| `--color-text-secondary` | `rgb(161, 161, 170)` | 副标题、辅助信息 | 建议 |
| `--color-text-muted` | `rgba(255, 255, 255, 0.6)` | 弱化文本 | 建议 |
| `--color-text-placeholder` | `rgba(255, 255, 255, 0.5)` | 占位文本 | 建议 |
| `--color-text-disabled` | `rgba(255, 255, 255, 0.3)` | 禁用文本 | 建议 |
| `--color-text-brand` | `rgb(52, 211, 153)` | 链接、高亮文字 | 必须 |
| `--color-text-on-brand` | `rgb(18, 18, 18)` | 品牌色按钮上的文字 | 必须 |

## 4. Border（边框）与焦点环

| 变量 | 默认值 | 用途 | 等级 |
| --- | --- | --- | --- |
| `--color-border-default` | `rgba(255, 255, 255, 0.08)` | 默认边框 | 建议 |
| `--color-border-subtle` | `rgba(255, 255, 255, 0.05)` | 分隔线 | 建议 |
| `--color-border-strong` | `rgba(255, 255, 255, 0.16)` | 强调边框 | 建议 |
| `--color-border-focus` | `rgba(255, 255, 255, 0.2)` | 焦点边框 | 建议 |
| `--color-border-brand` | `rgba(52, 211, 153, 0.3)` | 品牌色边框 | 建议 |
| `--focus-ring` | `0 0 0 2px var(--color-fill-brand)` | 焦点环 | 风格 |
| `--focus-ring-offset` | `2px` | 焦点环偏移 | 风格 |

## 5. Status（状态色）与收藏色

暗色主题一般不覆盖；浅色主题必须覆盖（默认的 `*-bg` 是暗色）。

| 变量 | 默认值 |
| --- | --- |
| `--color-status-info-bg` | `rgba(23, 29, 34, 0.95)` |
| `--color-status-info-border` | `rgba(34, 211, 238, 0.3)` |
| `--color-status-info-text` | `rgb(34, 211, 238)` |
| `--color-status-warn-bg` | `rgba(32, 23, 20, 0.95)` |
| `--color-status-warn-border` | `rgba(251, 191, 36, 0.3)` |
| `--color-status-warn-text` | `rgb(251, 191, 36)` |
| `--color-status-warn-fill` | `rgb(251, 191, 36)` |
| `--color-status-danger-bg` | `rgba(239, 68, 68, 0.1)` |
| `--color-status-danger-border` | `rgba(239, 68, 68, 0.2)` |
| `--color-status-danger-text` | `rgba(239, 68, 68, 0.8)` |
| `--color-status-danger-fill` | `rgb(239, 68, 68)` |
| `--color-status-success-text` | `rgb(110, 231, 183)` |
| `--color-favorite` | `rgba(239, 68, 68, 0.8)`（收藏红心，独立于危险色） |

## 6. Background Image（背景图）— 风格

```css
--bg-image:
    radial-gradient(at 0% 0%, color-mix(in srgb, var(--color-fill-brand) 12%, transparent) 0px, transparent 50%),
    radial-gradient(at 100% 100%, color-mix(in srgb, var(--color-fill-brand) 6%, transparent) 0px, transparent 50%);
```

- 渐变里用 `color-mix(in srgb, var(--color-fill-brand) X%, transparent)` 引用品牌色，避免写死色值
- 设为 `none` 关闭背景渐变
- 使用图片时必须补充 `background-size` 等规则，见 SKILL.md "背景图"

## 7. Shadow（阴影）— 风格

| 变量 | 默认值 |
| --- | --- |
| `--shadow-xs` | `0 1px 2px 0 rgba(0, 0, 0, 0.05)` |
| `--shadow-sm` | `0 6px 16px rgba(0, 0, 0, 0.25)` |
| `--shadow-md` | `0 10px 30px rgba(0, 0, 0, 0.3)` |
| `--shadow-lg` | `0 20px 40px rgba(0, 0, 0, 0.35)` |
| `--shadow-xl` | `0 25px 50px -12px rgba(0, 0, 0, 0.5)` |
| `--shadow-up` | `0 -8px 16px rgba(0, 0, 0, 0.24)` |
| `--shadow-left` | `-10px 0 30px rgba(0, 0, 0, 0.3)` |

## 8. Blur（模糊）— 风格

`--blur-xs` 8px · `--blur-sm` 12px · `--blur-md` 20px · `--blur-lg` 30px · `--blur-xl` 40px · `--blur-overlay` 12px（遮罩）· `--blur-ambient` 100px（环境光晕）

## 9. Radius（圆角）— 慎重

`--radius-badge` 4px · `--radius-control` 8px · `--radius-card` 12px · `--radius-panel` 16px · `--radius-modal` 20px · `--radius-artwork` 24px（全屏播放页封面）· `--radius-pill` 9999px

## 10. 结构性变量 — 禁止

- 层级：`--z-base` `--z-sticky` `--z-sidebar` `--z-drawer` `--z-header` `--z-player` `--z-fullscreen` `--z-overlay` `--z-modal` `--z-toast` `--z-popover`
- 排版：`--font-family`、`--text-*-size`、`--text-*-leading`、`--font-weight-*`、`--tracking-*`
- 动效：`--duration-*`、`--ease-*`
- 透明度：`--opacity-disabled` `--opacity-muted` `--opacity-pressed` `--opacity-hover-emphasis` `--opacity-ambient` `--opacity-overlay`
- 布局尺寸：`--size-sidebar-w` `--size-player-h` `--size-drawer-w` `--size-modal-w` `--size-modal-w-sm` `--size-topbar-h`
- 控件尺寸：`--size-control-sm` `--size-control-md` `--size-control-lg`
- 间距：`--space-*`
- 图标尺寸：`--icon-xs` `--icon-sm` `--icon-md` `--icon-lg` `--icon-xl` `--icon-2xl`
