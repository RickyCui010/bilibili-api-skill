# Dynamic 动态模块

> **Official Source:** `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/dynamic.py`
> **Docs:** https://nemo2011.github.io/bilibili-api/#/modules/dynamic

## 导入

```python
from bilibili_api import dynamic, Credential
from bilibili_api.dynamic import BuildDynamic, Dynamic, DynamicType, SendDynamicType
```

## Dynamic 类 — 动态操作

```python
d = Dynamic(dynamic_id=123456789, credential=credential)  # credential 可选
```

### 方法

| 方法 | 说明 |
|------|------|
| `await d.get_info()` | 获取动态信息 |
| `await d.get_reaction(offset="")` | 获取点赞、转发 |
| `await d.get_reposts(offset="0")` | 获取转发列表 |
| `await d.get_likes(pn=1, ps=30)` | 点赞列表 |
| `await d.set_like(status=True)` | 点赞/取消点赞 |
| `await d.delete()` | 删除动态 |
| `await d.repost(text="转发动态")` | 转发动态 |
| `await d.set_favorite(status=True)` | 收藏/取消收藏 |
| `await d.set_top()` | 置顶 |
| `await d.remove_top()` | 取消置顶 |
| `await d.get_lottery_info()` | 抽奖信息 |
| `await d.is_article()` | 是否专栏动态 |
| `await d.turn_to_article()` | 转为 Article 对象 |
| `await d.is_opus()` | 是否图文 |
| `await d.turn_to_opus()` | 转为 Opus 对象 |
| `await d.markdown()` | 生成 Markdown |
| `d.get_dynamic_id()` | 获取动态 ID（同步） |

## BuildDynamic — 构建动态

链式构建动态内容然后发送。

### 创建方式

```python
# 方式 1: 空构建器
builder = BuildDynamic.empty()

# 方式 2: 通过参数快速创建
builder = BuildDynamic.create_by_args(
    text="动态文字内容",
    pics=[image1, image2],      # List[Picture]
    topic_id=-1,
    vote_id=-1,
    live_reserve_id=-1,
    send_time=None,             # 定时发送: datetime(2024, 12, 31, 20, 0)
)
```

### 链式方法

```python
builder = BuildDynamic.empty()
builder.add_plain_text("普通文本")
builder.add_at(uid=123456)
builder.add_emoji("[大笑]")
builder.add_vote(vote_id=123)
builder.add_image(Image.open("pic.png") or Picture())
builder.add_text("含@和表情的文本")
builder.set_attach_card(oid=123456)          # 直播预约卡片
builder.set_topic(topic_id=123)
builder.set_options(up_choose_comment=False, close_comment=False)
builder.set_send_time(datetime(2024, 12, 31, 20, 0))
```

### 发送动态

```python
# 发送已构建的动态
result = await dynamic.send_dynamic(builder, credential)
```

## 模块级函数

### 获取动态列表

```python
# 获取动态页 UP 主列表
up_list = await dynamic.get_dynamic_page_UPs_info(credential)

# 获取动态页信息
page_info = await dynamic.get_dynamic_page_info(
    credential,
    _type=DynamicType.ALL,     # ALL/ANIME/ARTICLE/VIDEO
    host_mid=None,             # 指定 UP 主
    pn=1,
)

# 获取动态列表（返回 Dynamic 对象）
dyn_list = await dynamic.get_dynamic_page_list(
    credential,
    _type=DynamicType.ALL,
    pn=1,
)
```

### 定时动态

```python
# 获取定时动态列表
schedules = await dynamic.get_schedules_list(credential)
# 立即发送定时动态
await dynamic.send_schedule_now(draft_id=123456, credential=credential)
# 删除定时动态
await dynamic.delete_schedule(draft_id=123456, credential=credential)
```

### 关注者动态

```python
# 更新动态的关注者
users = await dynamic.get_new_dynamic_users(credential)
# 正在直播的关注者
live_users = await dynamic.get_live_users(size=10, credential=credential)
```

### 上传图片

```python
# 上传图片到动态
pic_data = await dynamic.upload_image(image=Picture(), credential=credential)
```

## 枚举

| 枚举 | 说明 |
|------|------|
| `DynamicType.ALL` | 所有动态 |
| `DynamicType.ANIME` | 追番追剧 |
| `DynamicType.ARTICLE` | 文章 |
| `DynamicType.VIDEO` | 视频投稿 |
| `SendDynamicType.TEXT` | 纯文本动态 |
| `SendDynamicType.IMAGE` | 图片动态 |
