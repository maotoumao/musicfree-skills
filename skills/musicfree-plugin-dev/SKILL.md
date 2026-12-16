---
name: musicfree-plugin-dev
description: >
    开发 MusicFree 音乐播放器插件（安卓版 / 桌面版通用）。
    当用户要求编写、创建、修复 MusicFree 插件，或要求把某个音乐网站、API 适配为 MusicFree 插件时使用。
---

# MusicFree 插件开发

MusicFree 插件是一个 CommonJS 模块（单个 `.js` 文件），通过 `module.exports` 导出插件属性和若干异步方法。应用在合适的时机调用这些方法，插件负责取数据并转换成应用要求的格式。

参考文档：

- [references/plugin-protocol.md](references/plugin-protocol.md)：插件属性、全部方法、媒体类型（写代码前必读）
- [references/site-analysis-playbook.md](references/site-analysis-playbook.md)：分析目标站点、找到数据接口和音源的操作手册

## 行为准则

以下规则全程有效：

1. **不盲猜 URL**：每个接口地址都必须来自页面内容或 Playwright 捕获到的真实请求，不要凭空尝试 `/api/search` 之类的路径
2. **不上网搜接口**：数据来源只能是对目标站点的直接观察
3. **不批量探测**：不要同时发多个请求去试参数组合
4. **不重复请求**：每个 URL 只请求一次，结果存到本地文件，之后基于本地文件分析
5. **不以"需要浏览器环境"为由放弃**：axios 失败而浏览器能访问，差别一定在请求头或参数上，用 Playwright 捕获真实请求后补齐

卡住时唯一正确的做法是用 Playwright 观察浏览器的真实行为。

## 与用户协作

- 能自己完成的不交给用户；只有工具确实拿不到数据时，才请用户在浏览器里操作
- 用户可能没有编程基础：不用未解释的术语；需要用户操作时给出逐步指令，一次只给一步
- 对接口含义、字段映射、认证方式拿不准时，先问再做

## 工作流程

1. **准备环境**：确认 `node --version` 可用；询问用户电脑上是否装有 Chrome 或 Edge，然后 `npm install -D playwright`（用 `channel: 'chrome'` / `'msedge'` 复用已装浏览器，无需下载 Chromium）
2. **收集需求**：目标是什么（网站、API 文档、自建服务）；插件作者名
3. **分析数据源**：
    - 有 API 文档 → 直接把接口映射到插件方法
    - 页面 HTML 里直接有数据 → 用 cheerio 解析
    - 页面是骨架 HTML、数据靠脚本异步加载 → 直接用 Playwright 观察网络请求，不要在 axios 上反复尝试
4. **实现**：先做 `search` 和 `getMediaSource`；每完成一个方法就写测试脚本在终端验证，通过后再做下一个。站点支持的能力全部实现，不支持的不写，无需逐项询问用户。站点有逐字歌词时，`getLyric` 额外返回结构化的 `lines`
5. **交付**：输出单个 `.js` 文件，并告诉用户如何安装（见"发布与更新"）

## 插件骨架

```javascript
const axios = require('axios'); // 内置模块，直接 require

module.exports = {
    platform: '插件名', // 必填，插件的唯一标识
    version: '0.0.1',
    author: '作者名',
    srcUrl: 'https://example.com/plugin.js', // 更新地址（可选）
    supportedSearchType: ['music', 'album', 'artist', 'playlist'],

    async search(query, page, type) {
        if (type !== 'music') return { isEnd: true, data: [] };
        // ...
        return { isEnd, data };
    },

    async getMediaSource(musicItem, quality) {
        // ...
        return { url };
    },
};
```

## 关键约定

- **id**：每个媒体项都必须有 `id`，使用字符串
- **platform**：不用设置，应用会把返回的媒体项的 `platform` 统一设为插件名
- **扩展字段**：媒体项可以附带任意可 JSON 序列化的字段，之后调用其他方法时会原样传回。后续方法需要的数据（如文件 hash、专辑 mid）在 `search` 结果里一并带上
- **分页**：`page` 从 1 开始；只有返回 `isEnd: false` 才会继续加载下一页
- **始终声明 `supportedSearchType`**：未声明时，两端在搜索歌单时传入的 `type` 不一致（安卓版传 `'playlist'`，桌面版传 `'sheet'`）
- **歌单相关方法用新名**：`getPlaylistInfo` / `importPlaylist` / `getRecommendPlaylistTags` / `getRecommendPlaylistsByTag`，歌单搜索类型用 `'playlist'`。旧名（`getMusicSheetInfo` 等、`'sheet'`）新版应用仍然兼容；只有在用户明确要求支持 1.0 之前的旧版应用时才改用旧名
- **错误处理**：请求失败直接 `throw`；`getMediaSource` 中某个音质确实不存在时返回 `null`，应用会改试下一个音质

## 运行环境

插件只能 `require` 以下内置模块，其他模块需要用打包工具打进插件文件：

`axios`、`cheerio`、`crypto-js`、`dayjs`、`big-integer`、`qs`、`he`、`webdav`

全局可用：`env`、`console`、`fetch`、`URL`、`setTimeout` / `setInterval`、`Promise` 及 JavaScript 内置对象。

| 项目 | 安卓版 | 桌面版 |
| --- | --- | --- |
| 执行方式 | 与应用共用 JS 引擎，插件代码在**严格模式**下执行 | Node.js `vm` 独立上下文（非严格模式） |
| axios 默认超时 | **2 秒**（耗时的请求需显式设置 `timeout`） | 15 秒 |
| `getMediaSource` 超时 | 播放：单次 10 秒，整次 20 秒；下载：整次 30 秒 | 播放和下载：单次 10 秒，整次插件解析 20 秒 |
| `getLyric` 超时 | 播放取词 10 秒，自动搜索歌词 5 秒 | 播放取词 10 秒 |
| `Buffer`、`TextDecoder`、`btoa` / `atob` | 不保证可用，编码转换用 `crypto-js` | 可用 |
| `env.os` | `'android'` / `'ios'` | `'win32'` / `'darwin'` / `'linux'` |
| `env.lang` | 固定 `'zh-CN'` | 当前界面语言 |
| 默认请求头 | axios 会带 `User-Agent: okhttp/x.x.x`，部分站点会因此拒绝，需手动设置 `headers` | Node.js 默认请求头 |

`env.getUserVariables()` 返回用户在插件设置里填写的变量（见 `userVariables`），`env.appVersion` 为应用版本号。`env.capabilities` 声明应用支持的能力（目前只有表示支持逐字歌词的 `structuredLyric`），旧版本没有这个字段，判断写成 `env.capabilities?.structuredLyric === true`，详见协议文档的 `getLyric`。

插件代码不要修改内置模块的全局配置（如 `axios.defaults`），也不要使用未声明的变量（安卓版严格模式下会直接报错）。

## 本地测试

在插件所在目录安装插件用到的内置模块（只装实际 require 的，如 `npm install axios cheerio`），然后编写测试脚本：

```javascript
// test-plugin.js
global.env = {
    getUserVariables: () => ({ cookie: '' }), // 插件用到 userVariables 时填入测试值
    os: 'android',
    appVersion: '1.0.1',
    lang: 'zh-CN',
    capabilities: { structuredLyric: true }, // 测旧版本的分支时去掉这一项，并把 appVersion 改成 '1.0.0'
};
const plugin = require('./my-plugin.js');

(async () => {
    const res = await plugin.search('关键词', 1, 'music');
    console.log(res.isEnd, res.data.length, JSON.stringify(res.data[0], null, 2));
    const source = await plugin.getMediaSource(res.data[0], 'standard');
    console.log(source);
    const lyric = await plugin.getLyric?.(res.data[0]); // 实现了 getLyric 时
    console.log(lyric && lyric.rawLrc?.slice(0, 200), lyric?.lines?.length);
})().catch((e) => console.error('测试失败:', e));
```

逐个方法验证：返回结构符合协议、`id` 存在、翻页（`page` 为 1 和 2）正常、`getMediaSource` 返回的 URL 能访问（带上返回的 `headers` 请求）。`getLyric` 返回 `lines` 时，再检查时间单位是毫秒、各片段的 `text` 拼起来等于整行、片段的 `start` 不倒退。

## 发布与更新

- **安装**：安卓版在「插件管理」点右上角加号，选「从本地文件安装」或「从网络地址安装」；桌面版在「插件管理」点「安装插件」，选「本地安装」或「网络链接」（链接须以 `.js` 结尾）
- **托管**：上传到 GitHub 等可直链访问的位置（如 `https://raw.githubusercontent.com/用户名/仓库/分支/plugin.js`），把直链填进 `srcUrl`
- **更新**：修改代码并提高 `version`（如 `0.0.1` → `0.0.2`）后重新上传，用户在应用内点"更新插件"即可。版本号不提高时，桌面版不会更新
