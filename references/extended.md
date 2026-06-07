# Extended 扩展模块

> **GitHub Repository:** https://github.com/nemo2011/bilibili-api/tree/dev/bilibili_api
> **Docs:** https://nemo2011.github.io/bilibili-api/#/
> Each sub-module has its own source file at `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/{module}.py`

## Audio 音频模块

```python
from bilibili_api import audio, Credential

a = audio.Audio(auid=123456, credential=credential)
info = await a.get_info()           # 音频基本信息
tags = await a.get_tags()           # 标签
```

### Audio Uploader 上传音频

```python
from bilibili_api import audio_uploader

uploader = audio_uploader.AudioUploader(
    song_id=123,          # 已有 song_id 则覆盖上传
    path="/path/to/audio.mp3",
    meta={
        "title": "歌曲名",
        "cover": "/path/to/cover.jpg",
        "lyric": "歌词内容",
    },
    credential=credential,
)
result = await uploader.start()
```

## Login 登录模块

```python
from bilibili_api import login_v2, Credential

# 二维码登录
qr = login_v2.QrCodeLogin()
url = await qr.generate_qrcode()      # 生成二维码 URL
# 用户扫码后
credential = await qr.check_has_done()  # 等待确认
credential = await qr.get_credential()  # 获取 Credential

# 密码登录
login = login_v2.PasswordLogin()
await login.send_sms(phone_number, country_code=86)
credential = await login.login_with_sms(code="123456")
```

## Favorite List 收藏夹

```python
from bilibili_api import favorite_list, Credential

fl = favorite_list.FavoriteList(media_id=123456, credential=credential)

info = await fl.get_info()            # 收藏夹信息
videos = await fl.get_content_video(page=1, page_size=20)  # 视频列表

# 创建收藏夹
new_fl = await favorite_list.create_favorite_list(
    title="新收藏夹", intro="简介", private=True, credential=credential
)

# 收藏视频
from bilibili_api import video
v = video.Video(bvid="BVxxx", credential=credential)
await v.set_favorite(add_media_ids=[123456])
```

## Creative Center 创作中心

```python
from bilibili_api import creative_center, Credential

cc = creative_center.CreativeCenter(credential=credential)

# 数据概览
overview = await cc.get_data_overview()
# 粉丝数据
fans = await cc.get_fans_overview()
# 视频数据
video_data = await cc.get_video_data(start_date="2024-01-01", end_date="2024-12-31")
```

## Interactive Video 互动视频

```python
from bilibili_api import interactive_video, Credential

iv = interactive_video.InteractiveVideo(bvid="BVxxx")

# 获取互动视频图结构
graph = await iv.get_graph()
graph_data = graph.graph()
# 获取所有节点和边
nodes = await iv.get_all_nodes()
edges = await iv.get_all_edges()
```

## Topic 话题

```python
from bilibili_api import topic, Credential

t = topic.Topic(topic_id=123456)
info = await t.get_info()               # 话题信息
videos = await t.get_videos(page=1)      # 话题下视频
```

## Channel Series 合集

```python
from bilibili_api import channel_series, Credential

cs = channel_series.ChannelSeries(
    uid=123456,           # UP主 UID
    sid=789,              # 合集 ID
    credential=credential,
)

info = await cs.get_info()                    # 合集信息
videos = await cs.get_videos(page=1)          # 合集视频
```

## Note 笔记

```python
from bilibili_api import note, Credential

n = note.Note(note_id=123456, credential=credential)
info = await n.get_info()
```

## Opus 图文

```python
from bilibili_api import opus, Credential

o = opus.Opus(opus_id=123456)
info = await o.get_info()
```

## Hot 热门

```python
from bilibili_api import hot

popular = await hot.get_hot_videos(page=1)     # 热门视频
weekly = await hot.get_weekly_hot()            # 每周热门推荐
```

## Manga 漫画

```python
from bilibili_api import manga, Credential

m = manga.Manga(manga_id=12345, credential=credential)
info = await m.get_info()
```

## Game 游戏

```python
from bilibili_api import game

g = game.Game(game_id=12345)
info = await g.get_info()
```

## Cheese 课程

```python
from bilibili_api import cheese, Credential

c = cheese.Cheese(cheese_id=12345, credential=credential)
info = await c.get_info()
```

## Parse Link 链接解析

```python
from bilibili_api import parse_link

# 自动识别链接类型（视频/番剧/直播/动态/专栏等）
result = await parse_link("https://www.bilibili.com/video/BV1xx...")
```

## Common Utilities

```python
# AV/BV 号互转
from bilibili_api.video import bvid2aid, aid2bvid

aid = bvid2aid("BV1xx411c7mD")
bvid = aid2bvid(170001)

# 请求客户端切换
from bilibili_api import select_client, request_settings

select_client("curl_cffi")   # 或 "aiohttp", "httpx"
request_settings.set("impersonate", "chrome131")  # curl_cffi 浏览器指纹
```
