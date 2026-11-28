# 插件协议

适用于 MusicFree 安卓版 1.0 与桌面版 1.0。除特别注明外，两端行为一致。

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

已废弃：`cacheControl`（改用 `getMediaSource` 返回值的 `maxAge`；安卓版仍按 `cache` = 永久缓存、`no-store` = 不缓存兼容旧插件）、`primaryKey`（不再使用）。

运行时用 `env.getUserVariables()` 读取用户变量，返回 `{ [key]: string }`。

## 方法

所有方法都是可选的异步函数，未实现则应用中对应功能不出现。

| 方法 | 调用时机 | 参数 | 返回值 |
| --- | --- | --- | --- |
| `search` | 搜索 | `(query, page, type)` | `{ isEnd?, data }` |
| `getMediaSource` | 播放、下载 | `(musicItem, quality)` | `{ url, headers?, maxAge?, quality? }` 或 `null` |
| `getMusicInfo` | 开始播放后，补全歌曲信息 | `(musicItem)` | `Partial<MusicItem>` |
| `getLyric` | 播放时取歌词 | `(musicItem)` | `{ rawLrc, translation? }` |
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
    - `headers`：请求音频时携带的请求头。自定义 UA 写在 `headers['user-agent']`（桌面版不读取单独的 `userAgent` 字段）
    - `maxAge`：链接可复用的秒数（仅安卓版）。`0` 不缓存，负数为永久有效，不填默认 600 秒。链接会过期时据实填写
    - `quality`：实际返回的音质（可选）
- 某个音质不存在返回 `null`；请求出错 `throw`。两种情况应用都会按用户设置的方向改试其他音质
- 未实现此方法时，应用使用 `musicItem.qualities[quality].url` 或 `musicItem.url` 播放

### getMusicInfo

返回需要补充或修正的展示字段（如 `artwork`、`album`），会与原歌曲信息合并。`platform`、`id` 不会被修改（安卓版也不接受 `url`）。

### getLyric

- `rawLrc`：带时间戳的 LRC 文本，如 `[00:01.00]第一句`
- `translation`：带时间戳的翻译歌词（可选）
- 安卓版只读取这两个字段，没有 `rawLrc` 时视为无歌词。桌面版另外支持返回歌词文件地址 `lrc`（已废弃）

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
| `url` | string | 默认音源，未实现 `getMediaSource` 时使用 |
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
