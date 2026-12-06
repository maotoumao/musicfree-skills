[English](./README_en.md) | **中文**

# MusicFree Skills

为 [MusicFree](https://github.com/maotoumao/MusicFree) 音乐播放器打造的 AI Agent Skills 合集。Skills 是打包好的指令与参考文档，用于扩展 AI 编程助手的能力。

Skills 遵循 [Agent Skills](https://agentskills.io/) 格式。

## 可用 Skills

### musicfree-plugin-dev

开发 MusicFree 插件（安卓版 / 桌面版通用）。由 AI 完成站点分析、数据对接、代码编写与测试。

适用场景：

- 为 MusicFree 编写/创建音乐源插件
- 将某个音乐网站或 API 适配为 MusicFree 插件
- 分析网站公开接口并生成数据对接代码

涵盖能力：

- 插件协议：插件属性、14 个方法、媒体类型（MusicItem / AlbumItem / ArtistItem / PlaylistItem 等）、结构化 / 逐字歌词
- 运行环境：内置模块，以及安卓版与桌面版的差异
- 站点分析方法（静态 HTML 解析 / API 对接 / Playwright 网络捕获）
- 本地测试与发布更新

### musicfree-themepack-dev

开发 MusicFree 桌面版主题包。AI 提供配色方案，用户确认效果，协作完成主题。

适用场景：

- 为 MusicFree 桌面版创建/设计自定义主题
- 根据参考图、色彩、风格关键词生成主题包
- 制作包含动态效果（iframe 动画）的高级主题

涵盖能力：

- CSS 变量（全部变量的默认值与覆盖规则）
- 暗色 / 浅色 / 纯黑、背景图与动态背景（iframe）
- 打包、安装测试与排错
- 提交到主题市场（校验规则、标签、PR 流程）

## 安装

```bash
npx skills add maotoumao/musicfree-skills
```

## 使用

安装后 Skills 自动生效。当 AI 检测到相关任务时会自动调用对应 Skill。

示例提示词：

```
帮我写一个 MusicFree 插件，数据来源是 https://example.com
```

```
帮我做一个赛博朋克风格的 MusicFree 桌面版主题
```

```
我有一个音乐 API 文档，帮我适配成 MusicFree 插件
```

## Skill 结构

每个 Skill 包含：

- `SKILL.md` — AI Agent 的执行指令
- `references/` — 参考文档（协议、变量清单、操作手册等）

```
skills/
├── musicfree-plugin-dev/
│   ├── SKILL.md
│   └── references/
│       ├── plugin-protocol.md
│       └── site-analysis-playbook.md
└── musicfree-themepack-dev/
    ├── SKILL.md
    └── references/
        ├── css-variable-reference.md
        ├── iframe-guide.md
        └── packaging-checklist.md
```

## 许可证

AGPL-3.0
