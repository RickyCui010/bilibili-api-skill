# Bangumi 番剧模块

> **Official Source:** `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/bangumi.py`
> **Docs:** https://nemo2011.github.io/bilibili-api/#/modules/bangumi

## 导入

```python
from bilibili_api import bangumi, Credential
from bilibili_api.bangumi import Bangumi, Episode, BangumiType, IndexFilter, IndexFilterMeta
```

## Bangumi 类

通过 media_id、season_id 或 epid 之一来初始化：

```python
b = Bangumi(
    media_id=28223046,    # 番剧 ID
    # ssid=-1,            # 或 season_id
    # epid=-1,            # 或 episode_id
    oversea=False,
    credential=credential,
)
```

### 方法

| 方法 | 说明 |
|------|------|
| `await b.get_media_id()` | 获取 media_id |
| `await b.get_season_id()` | 获取 season_id |
| `await b.get_meta()` | 获取番剧元数据（标题、简介、评分等） |
| `await b.get_episodes()` | 获取全部剧集列表（Episode 对象） |
| `await b.get_episode_list()` | 获取剧集列表（dict） |
| `await b.get_stat()` | 统计数据（播放量、追番数等） |
| `await b.get_overview()` | 概览信息 |
| `await b.get_up_info()` | UP 主信息 |
| `await b.get_short_comment_list(order=BangumiCommentOrder.DEFAULT, next=None)` | 短评 |
| `await b.get_long_comment_list(order=BangumiCommentOrder.DEFAULT, next=None)` | 长评 |
| `await b.get_raw()` | 原始数据 |

## Episode 类（继承 Video）

```python
ep = Episode(epid=123456, credential=credential)
```

| 方法 | 说明 |
|------|------|
| `await ep.get_episode_info()` | 剧集信息 |
| `await ep.get_bangumi()` | 获取所属 Bangumi 对象 |
| `await ep.turn_to_video()` | 转为 Video 对象 |
| `await ep.get_bvid()` | 获取 BV 号 |
| `await ep.get_aid()` | 获取 AV 号 |
| `await ep.get_cid()` | 获取 cid |
| `await ep.get_download_url()` | 下载链接 |
| `await ep.get_danmakus(date=None)` | 弹幕 |
| `await ep.get_danmaku_view()` | 弹幕视图 |
| `await ep.get_history_danmaku_index(date=None)` | 历史弹幕日期 |
| `await ep.send_danmaku(danmaku)` | 发送弹幕 |
| `await ep.get_subtitle()` | 字幕 |
| `await ep.get_ai_conclusion(up_mid=None)` | AI 总结 |
| `await ep.get_pbp()` | PBP 数据 |
| `await ep.set_favorite(add_media_ids=[], del_media_ids=[])` | 收藏操作 |
| `ep.get_epid()` | 获取 epid（同步） |

## 追番/追剧

```python
# 追番
await bangumi.set_follow(b, status=True, credential=credential)
# 更新追番状态
await bangumi.update_follow_status(b, status=1, credential=credential)
```

## 番剧索引/筛选

```python
# 番剧时间线
timeline = await bangumi.get_timeline(type_=BangumiType.BANGUMI, before=7, after=0)

# 番剧索引筛选
from bilibili_api.bangumi import IndexFilterMeta

result = await bangumi.get_index_info(
    filters=IndexFilterMeta.Anime(
        version=IndexFilter.Version.ALL,
        area=IndexFilter.Area.JAPAN,
        finish_status=IndexFilter.Finish_Status.ALL,
        year="2024",
    ),
    order=IndexFilter.Order.SCORE,   # 按评分排
    sort=IndexFilter.Sort.DESC,
    pn=1, ps=20,
)
```

### IndexFilterMeta 类型

```python
IndexFilterMeta.Anime(...)       # 动画
IndexFilterMeta.Movie(...)       # 电影
IndexFilterMeta.Documentary(...) # 纪录片
IndexFilterMeta.TV(...)          # 电视剧
IndexFilterMeta.GuoChuang(...)   # 国创
IndexFilterMeta.Variety(...)     # 综艺
```

### BangumiType

| 类型 | 值 |
|------|-----|
| BANGUMI | 1 (番剧) |
| FT | 3 (影视) |
| GUOCHUANG | 4 (国创) |
