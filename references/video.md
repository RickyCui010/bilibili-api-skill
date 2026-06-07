# Video 视频模块参考

> **Official Source:** `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/video.py`
> **Docs:** https://nemo2011.github.io/bilibili-api/#/modules/video

## 导入

```python
from bilibili_api import video
```

## Video 类

```python
v = video.Video(
    bvid="BV1xx411c7mD",      # BV 号（推荐）
    # aid=123456,             # 或使用 AV 号
    credential=credential,    # 可选，用于需要登录的操作
)
```

## 核心方法

### 获取信息

```python
# 获取视频基本信息
info = await v.get_info()
# 返回: bvid, aid, title, desc, pic, pubdate, duration, owner 等

# 获取视频详细信息（更完整）
detail = await v.get_detail()

# 获取视频标签
tags = await v.get_tags()

# 获取视频统计数据
stat = await v.get_stat()
# 返回: view, danmaku, reply, favorite, coin, share, like

# 获取分P信息
pages = await v.get_pages()

# 获取视频简介
desc = await v.get_description()
```

### 获取下载链接

```python
# 获取视频流 URL
url = await v.get_download_url(page_index=0)
# page_index: 分P索引，0 为第一P

from bilibili_api.video import VideoDownloadURLDataDetecter
detecter = VideoDownloadURLDataDetecter(data=url)
streams = detecter.detect_all()
# 返回不同清晰度的下载链接
```

### 弹幕

```python
# 获取弹幕
danmakus = await v.get_danmakus(page_index=0)
# 按日期筛选: date=datetime.date(2024, 1, 1)

# 获取历史弹幕日期列表
dates = await v.get_danmaku_dates(page_index=0)

# 获取实时弹幕
from bilibili_api.video import get_danmaku_view
all_danmakus = await get_danmaku_view(bvid="BVxxx", page_index=0)

# 弹幕反查（根据弹幕内容找视频时间点）
segment = await v.get_danmaku_segment(proto="...")
```

### 字幕

```python
# 获取字幕信息
subtitles = await v.get_subtitle(cid=12345678)

# 下载字幕
await v.download_subtitle(cid=12345678, output_dir="./subtitles")
```

### 互动操作（需 Credential）

```python
# 点赞
await v.like(status=True)     # True=点赞, False=取消

# 投币
await v.coin(num=1)           # num: 1 或 2

# 收藏
await v.set_favorite(
    add_media_ids=[123456],   # 收藏夹 ID 列表（添加）
    del_media_ids=[]          # 收藏夹 ID 列表（删除）
)

# 一键三连
await v.triple()
```

### 评论

```python
# 获取评论
comments = await v.get_comments(
    page_index=0,    # 页码
    order="time",    # "time"=最新, "heat"=最热
)

# 获取子评论
replies = await v.get_sub_comments(
    page_index=0,
    root_id=1111111,  # 根评论 ID
)
```

### 其他

```python
# 获取在线观看人数
online = await v.get_online()

# 获取充电信息
charging = await v.get_charging()

# 获取视频快照（视频画面截图）
snapshot = await v.get_snapshot(cid=12345678)

# AV/BV 号互转
from bilibili_api.video import bvid2aid, aid2bvid
aid = bvid2aid("BV1xx411c7mD")
bvid = aid2bvid(170001)
```

## 视频清晰度枚举

```python
from bilibili_api.video import VideoQuality

# 常用清晰度:
# VideoQuality._360P, VideoQuality._480P, VideoQuality._720P
# VideoQuality._1080P, VideoQuality._1080P_PLUS, VideoQuality._4K
```
