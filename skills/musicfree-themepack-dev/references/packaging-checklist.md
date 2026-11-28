# 打包、测试与提交

## 打包前检查

- `config.json` 有 `name`；`config.json` 和 CSS 中所有 `@/` 路径指向的文件都存在
- 没有覆盖结构性变量；浅色主题已覆盖全部颜色类变量和阴影
- 使用背景图时已补充 `background-size` 等规则
- 图片已压缩，优先 WebP；能用 CSS 渐变实现的不用图片
- 有 iframe 时：HTML 可以单独在浏览器打开并正常渲染，资源都用 `@/` 引用，不依赖网络，已做 30fps 限制和不可见时暂停

## 打包

在主题文件夹**内部**打包，保证 `config.json` 位于 ZIP 根目录：

```bash
# macOS / Linux
cd my-theme && zip -r ../my-theme.mftheme .
```

```powershell
# Windows PowerShell（在主题文件夹的上级目录执行）
Compress-Archive -Path "my-theme/*" -DestinationPath "my-theme.zip" -Force
Rename-Item "my-theme.zip" "my-theme.mftheme"
```

## 安装测试（告诉用户）

1. 打开 MusicFree 桌面版，点击左侧「主题广场」
2. 切换到「本地主题」，点击「安装主题」，选择 `.mftheme` 文件
3. 点击新主题的卡片应用
4. 重新安装修改后的版本前，先在旧版本上「卸载主题」，否则会同时存在两份

应用后逐一检查：侧边栏、主内容区（列表文字、悬停）、底部播放栏（进度条、按钮）、搜索结果、弹窗与遮罩、右键菜单、设置页（开关、区块）、全屏播放页（歌词）、播放队列抽屉、提示消息。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 安装失败 | ZIP 多套了一层文件夹，或 `config.json` 缺少 `name` / 不是合法 JSON | 确保 `config.json` 在 ZIP 根目录且内容有效 |
| 应用后没有变化 | CSS 语法错误 | 检查括号、分号 |
| 局部颜色不对 / 暗色残留 | 漏覆盖变量 | 对照 css-variable-reference.md 补全 |
| 背景图重复平铺 | 缺少 `background-size` 规则 | 见 SKILL.md "背景图" |
| 图片不显示 | `@/` 路径错误 | 检查路径与文件名大小写 |
| 动态背景空白 | HTML 路径错误、资源用了相对路径或脚本报错 | 改用 `@/` 路径，单独打开 HTML 排查 |
| 文字看不清 | 文本色与背景对比不足 | 拉开亮度差；按钮文字调 `--color-text-on-brand` |
| 选中状态不明显 | `--color-fill-brand-muted` 太淡 | 提高其不透明度 |

## 提交到主题市场（可选）

应用内「主题市场」与 [MusicFreeThemePacks](https://github.com/maotoumao/MusicFreeThemePacks) 仓库同步，提交方式是向 `v1/source` 分支提 Pull Request：

1. Fork 仓库，基于 `v1/source` 分支开发
2. 在 `themes/` 下新建主题文件夹（文件夹及其子文件夹名只能包含字母、数字、`-`、`_`），放入未打包的主题文件
3. `config.json` 必须包含 `name`、`author`、`preview`、`description`、`version`、`tags`：
    - `preview` 为 `@/目录/文件名`（不能直接放在主题根目录）或 `#` 加 3 / 6 / 8 位十六进制色值
    - `version` 为 `x.y.z`
    - `tags` 为 1-5 个**中文标签名**，取自仓库的 `tags.json`：暗色、亮色、渐变、简约、动漫、风景、插画、赛博、像素、抽象、动态、可爱、游戏、影视、季节、自然；含 iframe 的主题必须带「动态」
    - 不能有 `id` 字段（由仓库统一管理）；除上述字段与 `authorUrl`、`iframe` 外的字段会产生警告
4. 资源限制：单张图片 ≤ 500 KB，单个视频（`.mp4` / `.webm`）≤ 5 MB，整个主题 ≤ 10 MB
5. 本地校验后提交 PR：

```bash
npm install
npm run validate:theme 主题文件夹名
```
