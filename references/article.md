# Article 专栏模块

> **Official Source:** `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/article.py`
> **Docs:** https://nemo2011.github.io/bilibili-api/#/modules/article

## 导入

```python
from bilibili_api import article, Credential
from bilibili_api.article import Article, ArticleList, ArticleRankingType
```

## Article 类

```python
a = Article(cvid=12345678, credential=credential)  # credential 可选
```

### 方法

| 方法 | 说明 |
|------|------|
| `await a.get_info()` | 获取专栏基本信息 |
| `await a.get_detail()` | 获取专栏详细信息 |
| `await a.get_all()` | 一次性获取尽可能多的数据 |
| `await a.fetch_content()` | 获取并解析专栏内容 |
| `await a.set_like(status=True)` | 点赞/取消点赞 |
| `await a.set_favorite(status=True)` | 收藏/取消收藏 |
| `await a.add_coins()` | 投币 |
| `await a.turn_to_dynamic()` | 转为对应 Dynamic 对象 |
| `await a.turn_to_opus()` | 转为对应 Opus 对象 |
| `await a.is_note()` | 是否为笔记 |
| `a.turn_to_note()` | 转为 Note 对象（同步） |
| `a.markdown()` | 生成 Markdown（同步） |
| `a.json()` | 生成 JSON 数据（同步） |
| `a.get_cvid()` | 获取 cvid（同步） |

## ArticleList 文集类

```python
al = ArticleList(rlid=12345, credential=credential)
articles = await al.get_content()    # 获取文集中文章列表
al.get_rlid()                         # 获取 rlid
```

## 专栏排行榜

```python
from bilibili_api.article import get_article_rank, ArticleRankingType

rank = await get_article_rank(ArticleRankingType.YESTERDAY)
# ArticleRankingType: MONTH=1, WEEK=2, DAY_BEFORE_YESTERDAY=4, YESTERDAY=3
```

## 专栏内容节点

专栏内容被解析为节点树结构。常用节点类型：

| 节点 | 说明 | 属性 |
|------|------|------|
| `TextNode` | 纯文本 | text |
| `ImageNode` | 图片 | url, alt |
| `HeadingNode` | 标题 | children |
| `ParagraphNode` | 段落 | children, align |
| `BoldNode` | 粗体 | children |
| `ItalicNode` | 斜体 | children |
| `DelNode` | 删除线 | children |
| `UnderlineNode` | 下划线 | children |
| `ColorNode` | 颜色文字 | color, children |
| `BlockquoteNode` | 引用块 | children |
| `UlNode` | 无序列表 | children |
| `OlNode` | 有序列表 | children |
| `CodeNode` | 代码块 | code, lang |
| `LatexNode` | 公式 | code |
| `AnchorNode` | 超链接 | url, text |
| `SeparatorNode` | 分割线 | - |
| `VideoCardNode` | 视频卡片 | aid |
| `ArticleCardNode` | 专栏卡片 | cvid |
| `BangumiCardNode` | 番剧卡片 | epid |
| `MusicCardNode` | 音乐卡片 | auid |
| `LiveCardNode` | 直播卡片 | room_id |

所有节点都有 `markdown()` 和 `json()` 方法用于输出。
