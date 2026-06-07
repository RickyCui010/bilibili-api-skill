# Comment 评论模块

> **Official Source:** `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/comment.py`
> **Docs:** https://nemo2011.github.io/bilibili-api/#/modules/comment

## 导入

```python
from bilibili_api import comment, Credential
from bilibili_api.comment import Comment, CommentResourceType, OrderType, ReportReason
```

## 获取评论列表

```python
# 传统方式
comments = await comment.get_comments(
    oid=123456789,                # 资源 ID
    type_=CommentResourceType.VIDEO,
    page_index=1,
    order=OrderType.TIME,         # TIME=按时间, LIKE=按点赞
)

# 新的懒加载方式（基于游标）
comments = await comment.get_comments_lazy(
    oid=123456789,
    type_=CommentResourceType.VIDEO,
    offset="",                    # 初始为空，后续用返回的 next_offset
    order=OrderType.TIME,
)
```

### 资源类型

| 类型 | 说明 | 值 |
|------|------|-----|
| `CommentResourceType.VIDEO` | 视频 | 1 |
| `CommentResourceType.ARTICLE` | 专栏 | 12 |
| `CommentResourceType.DYNAMIC_DRAW` | 画册 | 11 |
| `CommentResourceType.DYNAMIC` | 动态 | 17 |
| `CommentResourceType.AUDIO` | 音频 | 14 |
| `CommentResourceType.AUDIO_LIST` | 歌单 | 19 |
| `CommentResourceType.CHEESE` | 课程 | 33 |
| `CommentResourceType.BLACK_ROOM` | 小黑屋 | 6 |
| `CommentResourceType.MANGA` | 漫画 | 22 |

## 发送评论

```python
result = await comment.send_comment(
    text="评论内容",
    oid=123456789,
    type_=CommentResourceType.VIDEO,
    root=None,                    # 根评论 ID（回复时使用）
    parent=None,                  # 父评论 ID（@某人时使用）
    credential=credential,
    pic=Picture(),                # 可选图片
)
```

## Comment 类 — 单条评论操作

```python
c = Comment(
    oid=123456789,
    type_=CommentResourceType.VIDEO,
    rpid=987654321,               # 评论 ID
    credential=credential,
)
```

| 方法 | 说明 |
|------|------|
| `await c.like(status=True)` | 点赞/取消点赞 |
| `await c.hate(status=True)` | 点踩/取消点踩 |
| `await c.pin(status=True)` | 置顶/取消置顶 |
| `await c.delete()` | 删除评论 |
| `await c.get_sub_comments(page_index=1)` | 获取子评论 |
| `await c.report(report_reason=ReportReason.SPAM_AD, content="原因")` | 举报 |
| `c.get_rpid()` | 获取评论 ID |
| `c.get_type()` | 获取资源类型 |
| `c.get_oid()` | 获取资源 ID |

## 举报原因

`ReportReason`: OTHER, SPAM_AD, PORNOGRAPHY, FLOOD, PROVOCATION, SPOILER, POLITICS, PERSONAL_ATTACK, IRRELEVANT_CONTENT, ILLEGAL, VULGAR, ILLEGAL_WEBSITE, GAMBLING_FRAUD, SPREADING_FALSE_INFORMATION, INCITING_INFORMATION, PRIVACY_VIOLATION, FLOOR_TAKING, INAPPROPRIATE_CONTENT_FOR_MINORS
