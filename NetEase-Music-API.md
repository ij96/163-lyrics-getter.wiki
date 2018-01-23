# 网易云音乐API | NetEase Music API

## 歌词

`GET http://music.163.com/api/song/lyric`

| 参数 | | 
|-|-|
| id | 歌曲ID |
| lv | -1：获取lrc（原歌词LRC），1：不获取 |
| tv | -1：获取tlyric（翻译后的歌词LRC），1：不获取 |
| kv | -1：获取klyric（猜想为某种卡拉OK格式，见下文），1：不获取 |

### 返回JSON：

| key | | 
|-|-|
| sgc | Boolean，推测代表“上传歌词”。`true`：歌词上传通道开放，`false`：无法上传歌词（页面跳转至404）。 |
| sfy | Boolean，推测代表“上传翻译”。`true`：翻译上传通道开放，`false`：则无法上传歌词（页面跳转至404）。 |
| qfy | Boolean，功能尚不知，但猜想与翻译有关。|
| lyricUser | 歌词上传者 |
| transUser | 翻译上传者 |
| lrc | 原歌词LRC |
| tlyric | 翻译后的歌词LRC |
| klyric | 猜想为某种卡拉OK格式，见下文 |
| nolyric | Boolean, 表示歌曲是否应有歌词。`true`：该曲为纯音乐，不含歌词（如有，则此key不存在）<br>如果`true`，则`sgc, sfy, qfy`皆为false |
| uncollected | Boolean, 推测表示是否有人上传过歌词。`true`：从未有人上传（如有，则此key不存在） |
| code | HTTP状态 |

注：
- 存在歌词/翻译但上传通道仍然开放的状况。sgc与sfy仅代表上传通道，不代表现在是否已有歌词/翻译。
- klyric：目前找到ID=220477的歌曲有klyric，据其而推测klyric格式如下：
    - meta信息同LRC格式：`[key:value]`
    - 歌词：`[start,duration](start,duration)一(start,duration)段(start,duration)歌(start,duration)词`
        - `[start,duration]`关乎整句歌词，`start`：开始时间，`duration`：长度
        - `(start,duration)`关乎其后单字，`start`：距上一个字的间隔，`duration`：长度
        - `start`和`duration`的单位都是毫秒

## 歌曲信息

`GET http://music.163.com/api/song/detail`

| 参数 | | 
|-|-|
| ids | [歌曲ID]，如有多首歌则以逗号分隔 |