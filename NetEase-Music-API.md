# 网易云音乐API | NetEase Music API

## 歌词

`GET http://music.163.com/api/song/lyric`

| 参数 | | 
|-|-|
| id | 歌曲ID |
| lv | -1：获取lrc（原歌词LRC），1：不获取 |
| tv | -1：获取tlyric（翻译后的歌词LRC），1：不获取 |
| kv | -1：获取klyric（功能未知），1：不获取 |

### 返回JSON：

| key | | 
|-|-|
| sgc | Boolean，推测代表“上传歌词”。若该项为true，则歌词上传通道开放；若false，则无法上传歌词（页面跳转至404）。 |
| sfy | Boolean，推测代表“上传翻译”。若该项为true，则翻译上传通道开放；若false，则无法上传歌词（页面跳转至404）。 |
| qfy | Boolean，功能尚不知但猜想与翻译有关。|
| lyricUser | 歌词上传者 |
| transUser | 翻译上传者 |
| lrc | 原歌词LRC |
| tlyric | 翻译后的歌词LRC |
| klyric | 功能尚不知 |

注：存在歌词/翻译但上传通道仍然开放的状况。sgc与sfy仅代表上传通道，不代表现在是否已有歌词/翻译。

## 歌曲信息

`GET http://music.163.com/api/song/detail`

| 参数 | | 
|-|-|
| ids | [歌曲ID]，如有多首歌则以逗号分隔 |