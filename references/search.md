# Search 搜索模块

> **Official Source:** `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/search.py`
> **Docs:** https://nemo2011.github.io/bilibili-api/#/modules/search

## 导入

```python
from bilibili_api import search
from bilibili_api.search import SearchObjectType, OrderVideo, OrderArticle, OrderUser, OrderLiveRoom
```

## 通用搜索

```python
# 简单搜索
result = await search.search(keyword="关键词", page=1)

# 分类搜索
result = await search.search_by_type(
    keyword="关键词",
    search_type=SearchObjectType.VIDEO,
    order_type=OrderVideo.TOTALRANK,  # 综合排序
    time_range=-1,                     # 时长: 0全部/1<10min/2<30min/3<60min/4>60min
    video_zone_type=None,              # 分区 tid
    page=1,
    page_size=42,
)
```

### 搜索类型

| 类型 | 说明 |
|------|------|
| `SearchObjectType.VIDEO` | 视频 |
| `SearchObjectType.BANGUMI` | 番剧 |
| `SearchObjectType.FT` | 影视 |
| `SearchObjectType.LIVE` | 直播 |
| `SearchObjectType.ARTICLE` | 专栏 |
| `SearchObjectType.TOPIC` | 话题 |
| `SearchObjectType.USER` | 用户 |
| `SearchObjectType.LIVEUSER` | 直播用户 |
| `SearchObjectType.PHOTO` | 相册 |

### 排序方式

```python
# 视频排序
OrderVideo.TOTALRANK    # 综合
OrderVideo.CLICK        # 最多点击
OrderVideo.PUBDATE      # 最新发布
OrderVideo.DM           # 最多弹幕
OrderVideo.STOW         # 最多收藏
OrderVideo.SCORES       # 最多评论

# 用户排序
OrderUser.FANS          # 粉丝数
OrderUser.LEVEL         # 等级

# 专栏排序
OrderArticle.TOTALRANK  # 综合
OrderArticle.CLICK      # 最多点击
OrderArticle.PUBDATE    # 最新发布
OrderArticle.ATTENTION  # 最多喜欢
OrderArticle.SCORES     # 最多评论

# 直播排序
OrderLiveRoom.NEWLIVE   # 最新开播
OrderLiveRoom.ONLINE    # 综合
```

## 热搜和搜索建议

```python
# 默认搜索内容
default_keywords = await search.get_default_search_keyword()

# 热搜
hot_keywords = await search.get_hot_search_keywords()

# 搜索联想
suggestions = await search.get_suggest_keywords("关键词")
```

## 特定搜索

```python
# 搜索游戏
games = await search.search_games("游戏名")

# 搜索漫画
manga = await search.search_manga("漫画名", page_num=1, page_size=9)

# 搜索课程
cheese = await search.search_cheese("课程名", page_num=1, page_size=30, order=OrderCheese.RECOMMEND)
```

## 专栏搜索分类

```python
from bilibili_api.search import CategoryTypeArticle
# All, Anime, Game, TV, Life, Hobby, LightNovel, Technology
```
