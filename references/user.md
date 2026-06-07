# User 用户模块

> **Official Source:** `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/user.py`
> **Docs:** https://nemo2011.github.io/bilibili-api/#/modules/user

## 导入

```python
from bilibili_api import user, Credential
```

## User 类

```python
u = user.User(uid=660303135, credential=credential)  # credential 可选
```

### 基本信息

| 方法 | 说明 |
|------|------|
| `await u.get_user_info()` | 用户信息：name, sex, face, sign, level, birthday, vip 等 |
| `await u.get_relation_info()` | 关系信息：关注数、粉丝数、黑名单数 |
| `await u.get_up_stat()` | UP主数据：总播放量、阅读量、点赞数 |
| `await u.get_live_info()` | 直播间信息 |
| `await u.get_overview_stat()` | 简易订阅和投稿信息 |
| `await u.get_relation()` | 与当前用户的关系 |
| `await u.get_space_notice()` | 空间公告 |
| `await u.set_space_notice(content="新公告")` | 修改空间公告（需 credential） |
| `await u.get_user_medal()` | 粉丝牌列表 |
| `await u.get_top_videos()` | 代表作 |
| `await u.get_masterpiece()` | 代表作列表 |
| `await u.get_elec_user_monthly()` | 充电公示信息 |
| `await u.get_uplikeimg()` | 三连特效 |
| `u.get_uid()` | 获取 UID（同步） |

### 视频/内容获取

```python
# 投稿视频
videos = await u.get_videos(tid=0, pn=1, ps=30, keyword="", order=VideoOrder.PUBDATE)
# 以 medialist 形式获取
mlist = await u.get_media_list(oid=None, ps=20, desc=True, sort_field=MedialistOrder.PUBDATE)
# 投稿音频
audios = await u.get_audios(order=AudioOrder.PUBDATE, pn=1, ps=30)
# 投稿专栏
articles = await u.get_articles(pn=1, order=ArticleOrder.PUBDATE, ps=30)
# 专栏文集
article_list = await u.get_article_list(order=ArticleListOrder.LATEST)
# 相簿
album = await u.get_album(biz=AlbumType.ALL, page_num=1, page_size=30)
# 图文
opus = await u.get_opus(type_=OpusType.ALL, offset="")
```

### 动态

```python
dynamics = await u.get_dynamics(offset=0, need_top=False)        # 旧版
dynamics = await u.get_dynamics_new(offset="")                    # 新版（推荐）
```

### 关注/粉丝

```python
followings = await u.get_followings(pn=1, ps=100, order=OrderType.desc)
all_followings = await u.get_all_followings()
followers = await u.get_followers(pn=1, ps=100, desc=True)
same_followers = await u.get_self_same_followers(pn=1, ps=50)
top_fans = await u.top_followers(since=None)
# 修改关系
await u.modify_relation(RelationType.SUBSCRIBE)    # 关注
await u.modify_relation(RelationType.UNSUBSCRIBE)  # 取关
await u.modify_relation(RelationType.BLOCK)        # 拉黑
await u.modify_relation(RelationType.REMOVE_FANS)  # 移除粉丝
```

### 番剧/频道/课程

```python
bangumi = await u.get_subscribed_bangumi(type_=BangumiType.BANGUMI, follow_status=BangumiFollowStatus.ALL)
channels = await u.get_channels()                                 # 合集列表
channel_list = await u.get_channel_list(pn=1, ps=20)
cheese = await u.get_cheese()                                     # 课程
```

### 充电问答

```python
qa_list = await u.get_upower_qa_list(anchor=0)
qa_detail = await u.get_upower_qa_detail(qa_id=12345)
```

## 枚举类

| 枚举 | 用途 | 值 |
|------|------|-----|
| `VideoOrder` | 视频排序 | PUBDATE, FAVORITE, VIEW |
| `AudioOrder` | 音频排序 | PUBDATE=1, VIEW=2, FAVORITE=3 |
| `ArticleOrder` | 专栏排序 | PUBDATE, FAVORITE, VIEW |
| `ArticleListOrder` | 文集排序 | LATEST=0, VIEW=1 |
| `AlbumType` | 相册类型 | ALL, DRAW, PHOTO, DAILY |
| `BangumiType` | 番剧类型 | BANGUMI=1, DRAMA=2 |
| `BangumiFollowStatus` | 追番状态 | ALL=0, WANT=1, WATCHING=2, WATCHED=3 |
| `RelationType` | 关系操作 | SUBSCRIBE=1, UNSUBSCRIBE=2, BLOCK=5, UNBLOCK=6, REMOVE_FANS=7 |
| `HistoryType` | 历史分类 | ALL, archive, live, article |
| `OrderType` | 排序方向 | desc, asc |
| `OpusType` | 图文类型 | ALL, ARTICLE, DYNAMIC |

## 模块级函数

```python
# 用户名转 UID
uid = await user.name2uid("用户名", credential)

# 获取自己信息
self_info = await user.get_self_info(credential)

# 修改自己信息
await user.edit_self_info(
    birthday="2000-01-01", sex="男", uname="新昵称",
    usersign="签名", credential=credential
)

# 关注分组
await user.create_subscribe_group("分组名", credential)
await user.delete_subscribe_group(group_id, credential)
await user.rename_subscribe_group(group_id, "新名称", credential)
await user.set_subscribe_group(uids=[123, 456], group_ids=[1, 2], credential)

# 历史记录
await user.get_self_history(page_num=1, per_page_item=100, credential=credential)
await user.get_self_history_new(credential, _type=HistoryType.ALL, ps=20)

# 自己的数据
coins = await user.get_self_coins(credential)                    # 硬币数
black_list = await user.get_self_black_list(credential, pn=1)    # 黑名单
friends = await user.get_self_friends(credential)                # 互粉列表
await user.get_self_special_followings(credential)               # 特别关注
await user.get_self_whisper_followings(credential)               # 悄悄关注

# 稍后再看
await user.get_toview_list(credential)
await user.clear_toview_list(credential)
await user.delete_viewed_videos_from_toview(credential)

# 昵称检查
ok, reason = await user.check_nickname("新昵称")
```
