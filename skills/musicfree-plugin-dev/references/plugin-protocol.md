# 插件协议

适用于 MusicFree 安卓版 1.0 与桌面版 1.0。除特别注明外，两端行为一致。结构化 / 逐字歌词（`getLyric` 返回的 `lines`、`romanization`）从两端的 1.0.1 起支持。

## 插件属性

| 属性 | 必填 | 说明 |
| --- | --- | --- |
| `platform` | 是 | 插件名，也是插件的唯一标识：同名插件视为同一个。不能为 `"本地"` |
| `version` | 否 | 语义化版本号，默认 `"0.0.0"`。安装时若已装版本更高则拒绝安装；桌面版更新时要求新版本号更高 |
| `author` | 否 | 作者，仅展示 |
| `description` | 否 | 插件说明，桌面版支持 Markdown |
| `srcUrl` | 否 | 插件 `.js` 文件直链，用于"更新插件"。安卓版通过链接安装时，优先使用安装链接作为更新地址 |
| `supportedSearchType` | 否 | 支持的搜索类型数组，取值见 `search`。务必声明，见 `search` 的说明 |
| `userVariables` | 否 | 用户可填写的变量：`[{ key, name?, hint? }]`。`key` 必填；`name` 为展示名称（缺省显示 `key`）；`hint` 为提示文案 |
| `hints` | 否 | 导入时的提示文案：`{ importMusicItem?: string[], importPlaylist?: string[] }` |
| `appVersion` | 否 | 要求的应用版本范围（如 `">=1.0.0"`）。安卓版不满足时拒绝安装，桌面版忽略。一般不填 |

已废弃：`cacheControl`（改用 `getMediaSource` 返回值的 `maxAge`；返回值没有 `maxAge` 时，按 `cache` = 永久缓存、`no-store` = 不缓存兼容旧插件）、`primaryKey`（不再使用）。

运行时用 `env.getUserVariables()` 读取用户变量，返回 `{ [key]: string }`。

## 方法

所有方法都是可选的异步函数，未实现则应用中对应功能不出现。

| 方法 | 调用时机 | 参数 | 返回值 |
| --- | --- | --- | --- |
| `search` | 搜索 | `(query, page, type)` | `{ isEnd?, data }` |
| `getMediaSource` | 播放、下载 | `(musicItem, quality)` | `{ url, headers?, userAgent?, maxAge?, quality?, size?, loudness?, peak? }` 或 `null` |
| `getMusicInfo` | 开始播放后，补全歌曲信息 | `(musicItem)` | `Partial<MusicItem>` |
| `getLyric` | 切换歌曲时取歌词；歌词搜索结果也用它取具体歌词 | `(musicItem)` | `{ rawLrc?, translation?, romanization?, lines? }` 或 `null` |
| `getAlbumInfo` | 进入专辑页 | `(albumItem, page)` | `{ isEnd?, musicList, albumItem? }` |
| `getArtistWorks` | 进入歌手页 | `(artistItem, page, type)` | `{ isEnd?, data }` |
| `getPlaylistInfo` | 进入歌单页 | `(playlistItem, page)` | `{ isEnd?, musicList, playlistItem? }` |
| `importMusicItem` | 用户输入链接导入单曲 | `(urlLike)` | `MusicItem` |
| `importPlaylist` | 用户输入链接导入歌单 | `(urlLike)` | `MusicItem[]` |
| `getTopLists` | 进入排行榜页 | 无 | `PlaylistGroup[]` |
| `getTopListDetail` | 点开某个榜单 | `(topListItem, page)` | `{ isEnd?, musicList, topListItem? }` |
| `getRecommendPlaylistTags` | 进入推荐歌单页 | 无 | `{ pinned?, data? }` |
| `getRecommendPlaylistsByTag` | 选中某个推荐分类 | `(tag, page)` | `{ isEnd?, data: PlaylistItem[] }` |
| `getMusicComments` | 查看歌曲评论（仅安卓版） | `(musicItem, page)` | `{ isEnd?, data: Comment[] }` |

旧方法名仍兼容：`getMusicSheetInfo`（返回 `sheetItem`）、`importMusicSheet`、`getRecommendSheetTags`、`getRecommendSheetsByTag`；`hints` 中的 `importMusicSheet` 同理。插件同时实现新旧两个名字时，应用调用新名。

### search

- `type`：`'music'` / `'album'` / `'artist'` / `'playlist'` / `'lyric'`，`data` 对应 `MusicItem[]` / `AlbumItem[]` / `ArtistItem[]` / `PlaylistItem[]` / `LyricItem[]`
- 声明了 `supportedSearchType` 时，应用只会用其中的类型调用 `search`；未声明视为支持全部类型
- 歌单类型：声明里写 `'playlist'` 时两端都传 `'playlist'`；声明里写 `'sheet'`（旧插件）时两端都传 `'sheet'`；未声明时安卓版传 `'playlist'`、桌面版传 `'sheet'`
- 不支持的类型返回 `{ isEnd: true, data: [] }`
- 歌词搜索的结果是歌曲，可附带 `rawLrcTxt`（不带时间戳的歌词文本）用于展示命中内容

### getMediaSource

- `quality`：`'low'` / `'standard'` / `'high'` / `'super'`。插件不区分音质时，所有音质都返回同一个链接
- 返回值：
    - `url`：音频地址（必填）
    - `headers`：请求音频时携带的请求头。自定义 UA 写在 `headers` 的 `User-Agent` 里
    - `userAgent`：请求音频用的 UA。`headers` 里已有 `User-Agent`（不区分大小写）时以 `headers` 为准，否则用它（两端规则相同）
    - `maxAge`：播放解析时链接的复用上限（秒）。`0` 不缓存，负数或 `Infinity` 为永久，不填默认 600 秒。客户端可在此时间内复用，也可能提前重新获取，音质回退等结果不保证复用，不要依赖两端复用细节。链接会过期时据实填写
    - `quality`：实际返回的音质（可选）
    - `size`：文件大小，单位字节（可选）
    - `loudness`、`peak`（可选）：见下方「响度与峰值」
- 某个音质不存在返回 `null`；请求出错 `throw`。两种情况应用都会按用户设置的方向改试其他音质
- 取源顺序见下：先按音质依次调插件，都拿不到（含未实现此方法）再用歌曲自带的 `source[q]`、`qualities[q].url`、`url`
- 歌曲可内嵌 `source: { [quality]: { url?, headers?, userAgent?, maxAge?, quality?, size?, loudness?, peak? } }`，字段同返回值；`url` 可省略，但只有带非空 `url` 的音源才能用
- 播放取源顺序：先按音质依次调 `getMediaSource`；都拿不到时，逐档试 `source[q]`、`qualities[q].url`，最后是顶层 `url`
- 下载：安卓版只调 `getMediaSource`；桌面版拿不到时回退到自带直链（`source[q]`、`qualities[q].url`、顶层 `url`），只接受 http(s) 直链，不接受 HLS / DASH

#### 响度与峰值

`loudness`、`peak` 可选、相互独立，只描述音频本身。客户端目前只校验并随音源解析结果传递，暂未用于播放处理，不要承诺响度均衡效果。

- `loudness`：整首积分响度，LUFS，按 BS.1770 测量，按原始声道布局；范围 -70 ~ 0
- `peak`：所有声道、整首最大峰值，dBFS，最好是 true peak，sample peak 也可以；范围 -60 ~ +6。`0` 表示满幅，不是未知
- 两者测量对象都是解码后、任何播放增益 / 音效 / 下混之前的整首音频；只接受范围内的有限数，越界按未知处理，不需要自行钳制
- 拿不到绝对值就不填，不要用 `0` 等值占位；不要从别的量臆造
- 不同音质的峰值可能不同，分别测；响度同一母带可共用

| 手里的数据 | 怎么填 |
| --- | --- |
| 绝对积分响度（LUFS / LKFS，BS.1770） | 直接填 `loudness` |
| ReplayGain 2.0 track gain（参考 -18 LUFS） | `loudness = -18 - gain` |
| Opus `R128_TRACK_GAIN`（Q7.8，参考 -23 LUFS，相对头部 output gain） | 已应用头部 output gain 时 `loudness = -23 - R128_TRACK_GAIN / 256` |
| 相对增益，参考电平 R 已知，且确认按 BS.1770 测、增益定义为 `R - L`、未被截断或加工 | `loudness = R - gain` |
| ReplayGain 1.0、参考电平未知、或增益被截断过（如偏响曲目一律给 0） | 不填 |
| 线性峰值 p（p > 0，可大于 1） | `peak = 20 * log10(p)` |
| 线性峰值为 0、静音、未知，或换算后越界 | 不填 |
| 峰值已是 dBFS / dBTP | 直接填 `peak` |

```js
return { url, quality: 'super', loudness: -9.4, peak: -0.3 };
```

### getMusicInfo

返回需要补充或修正的展示字段（如 `artwork`、`album`），会与原歌曲信息合并。`platform`、`id` 不会被修改（安卓版也不接受 `url`）。

### getLyric

两种返回方式可以同时使用：

- **行级歌词**：`rawLrc`（原文）、`translation`（译文）、`romanization`（音译，如罗马音、拼音）三个字符串，内容只能是标准行级 LRC（如 `[00:01.00]第一句`）或纯文本，不要带 `<00:01.00>` 之类的行内时间标记
- **结构化歌词**：`lines` 数组，可以携带逐字时间、演唱者、背景人声。站点能提供逐字歌词时返回它

旧版本会忽略 `lines` 和 `romanization`，要在所有版本上稳定显示原文，就始终返回 `rawLrc`。`lrc`（歌词文件地址）是旧协议遗留字段，仅为兼容旧插件保留，不要再用。

播放时取歌词，两端最多等 10 秒，超时按取词失败处理；安卓版自动搜索歌词时每次只等 5 秒。也有路径不设上限（如桌面版手动选歌词搜索结果），所以插件自己要给请求设超时，不要挂起不返回。

#### lines 的结构

```typescript
interface RawLyricLine {
    start: number;                  // 必填，毫秒，从曲目 0 ms 起算
    end?: number;                   // 毫秒；不知道就不填，不要拿下一行的 start 凑
    original: RawLyricText;         // 必填，原文
    translation?: RawLyricText;     // 译文
    romanization?: RawLyricText;    // 音译（不限于拉丁字母）
    voice?: string;                 // 演唱者标识，只用来区分「相同 / 不同」
    isBackground?: boolean;         // 背景人声（和声、叠句），与 voice 互不影响
}
type RawLyricText = string | { start: number; end?: number; text: string }[];
```

`RawLyricText` 给字符串表示整行文字；给片段数组表示逐字（逐词）时间，各片段的 `text` 按顺序直接拼接就是整行，应用不插入空格。

规则：

1. 所有时间都是毫秒、从曲目开头算起的最终值。片段的 `start` 也是绝对时刻，不是相对行首的偏移；音源带 `[offset:]` 之类的偏移时由插件先算进去
2. 没有时间轴的纯文本歌词不要放进 `lines`，只放 `rawLrc`
3. 片段按阅读顺序排列，`start` 不能倒退，且落在所在行的时间区间内；每个字符（含空格、标点）恰好属于一个片段
4. 行与行可以时间重叠、`start` 可以相同（对唱、叠句）。数组顺序不代表任何含义，应用按 `start` 排序
5. **原文整首只取一处**：只要 `lines` 里有一行有效，整首原文就全部取自 `lines`，不再读 `rawLrc`。所以要返回 `lines`，就把这首歌所有带时间的句子都放进去；没有逐字数据的句子，`original` 直接给字符串，不要指望应用从 `rawLrc` 补齐
6. **译文 / 音译**分别判断：可以写在每一行里，也可以只放在顶层的 `translation` / `romanization` 字符串里由应用合并。只要有一行写了行内的，顶层同名字符串就不再读取，所以同一种文本不要两种方式混用。合并规则：顶层带时间戳时，按时间差从小到大分配，相差不超过 300 ms，一行、一句都最多用一次，时间差相同时数组里靠前的行先配；顶层是纯文本时按行号对应，空行表示对应的歌词行没有这类文本；背景行不参与合并
7. 只返回可 JSON 序列化的纯数据，同一首歌每次返回的内容应一致（结果会被缓存）；拿不到逐字数据时照常返回行级歌词，不要抛错
8. `lines` 有效时可以不返回 `rawLrc`，但仍建议返回，否则不认识 `lines` 的旧版本会显示无歌词

应用不修复不合规的数据，只逐级降级（逐字片段 → 整行文字 → 去掉这段文本 → 去掉这一行 → 放弃整个 `lines`、改按行级歌词 `rawLrc` + `translation` + `romanization` 处理）：

- 片段时间不合规（早于行的 `start`、晚于行的 `end`、比前一个片段早）：这段文本降级为整行文字，失去逐字效果
- 某段文本超过 300 个片段、不是字符串也不是数组、或有片段的 `text` 不是字符串：去掉这段文本；去掉的是 `original` 时整行去掉
- 行的 `start` 不是非负数，或 `original` 没有可显示的文字：去掉这一行
- `lines` 不是数组、超过 3000 行、或一行有效的都没有：放弃 `lines`
- `end` 不合法当作没填；小数时间四舍五入到整数毫秒

完整规则以 [官方插件协议](https://musicfree.catcat.work/plugin/protocol.html#structured-lyric) 为准。

#### env.capabilities

支持结构化歌词的应用里，`env.capabilities.structuredLyric` 为 `true`。它是只读的，由应用版本决定，与用户设置无关；旧版本没有这个字段，缺失即不支持。判断要写成 `env.capabilities?.structuredLyric === true`。这个判断是可选的，只用来在不支持的版本上省掉获取逐字数据的请求：

```javascript
module.exports = {
    // ...
    async getLyric(musicItem) {
        // 行级歌词：所有版本都能显示，始终返回
        const result = {
            rawLrc: '[00:01.00]你好 世界\n[00:05.00]再见',
            translation: '[00:01.00]Hello world\n[00:05.00]Goodbye',
        };
        if (env.capabilities?.structuredLyric === true) {
            // 实际插件里这里请求逐字数据并组装；请求失败就跳过，只返回行级歌词，不要让 getLyric 整体失败
            result.lines = [
                {
                    start: 1000,
                    end: 4000,
                    original: [
                        { start: 1000, end: 1500, text: '你' },
                        { start: 1500, end: 2200, text: '好 ' }, // 空格也要归到某个片段里
                        { start: 2200, end: 3000, text: '世' },
                        { start: 3000, end: 4000, text: '界' },
                    ],
                },
                { start: 5000, original: '再见' }, // 没有逐字数据的句子直接给字符串
            ];
            // 行内没写 translation：应用会把顶层的 translation 按时间合并到每一行
        }
        return result;
    },
};
```

### getAlbumInfo / getPlaylistInfo / getTopListDetail

- 返回当前页的 `musicList`
- `page` 为 1 时可以额外返回 `albumItem` / `playlistItem` / `topListItem`，补充描述、封面等信息，会与原对象合并
- 点开 `getTopLists` 中的榜单调用的是 `getTopListDetail`；点开推荐歌单、搜索到的歌单调用的是 `getPlaylistInfo`

### getArtistWorks

`type` 为 `'music'` 时 `data` 是 `MusicItem[]`，为 `'album'` 时是 `AlbumItem[]`。

### importMusicItem / importPlaylist

`urlLike` 是用户输入的原始文本，可能是链接、分享文案或 ID，需要自行提取。识别失败时 `throw`。

### getTopLists

榜单数据很少变化时可以直接写死在代码里。

```javascript
[{ title: '官方榜', data: [{ id: 'hot', title: '热歌榜', artwork: '...' }] }]
```

### getRecommendPlaylistTags / getRecommendPlaylistsByTag

```javascript
{
    pinned: [{ id: 'pop', title: '流行' }],          // 直接显示在顶部的分类
    data: [{ title: '风格', data: [{ id: 'rock', title: '摇滚' }] }], // "更多"面板中的分组
}
```

- 每个 tag 必须有非空字符串 `id`，可携带扩展字段，会原样传给 `getRecommendPlaylistsByTag`
- 桌面版有一个默认分类，其 tag 为 `{ id: '', title: '' }`，`getRecommendPlaylistsByTag` 需要能处理空 `id`（通常返回默认推荐）；安卓版默认选中第一个 tag

## 媒体类型

所有媒体项都可以附带扩展字段。`platform` + `id` 唯一确定一个媒体项。

### MusicItem（歌曲）

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | string | 必填 |
| `title` | string | 必填，标题 |
| `artist` | string | 必填，歌手 |
| `album` | string | 专辑名 |
| `artwork` | string | 封面图 URL |
| `duration` | number | 时长，单位**秒** |
| `url` | string | 默认音源，`getMediaSource` 拿不到时作为最后兜底，见取源顺序 |
| `source` | object | 各音质的内嵌音源：`{ [quality]: { url?, headers?, maxAge?, loudness?, peak?, ... } }`，取源顺序见 getMediaSource |
| `qualities` | object | 各音质信息：`{ low?: { url?, size? }, standard?: ..., high?: ..., super?: ... }`，有 `url` 时可直接播放 |
| `alias` | string | 别名 |

### AlbumItem（专辑）

`id`、`title`（必填），`artist`、`artwork`、`description`、`date`（发行日期，字符串）、`worksNum`（曲目数）。

### PlaylistItem（歌单 / 榜单）

`id`（必填），`title`、`artist`（创建者）、`artwork`、`description`、`worksNum`、`playCount`、`createAt`（创建时间，毫秒时间戳）。

### ArtistItem（歌手）

`id`、`name`（必填），`avatar`、`description`、`fans`、`worksNum`。

### PlaylistGroup（分组）

`{ title?: string, data: PlaylistItem[] }`，用于 `getTopLists`。

### Comment（评论）

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `nickName` | string | 必填，用户名 |
| `comment` | string | 必填，内容（为空的评论不显示） |
| `id` | string | 评论 ID |
| `avatar` | string | 头像 |
| `like` | number | 点赞数 |
| `createAt` | number | 发表时间，毫秒时间戳 |
| `location` | string | 地区 |
| `replies` | Comment[] | 回复，只显示一层 |
