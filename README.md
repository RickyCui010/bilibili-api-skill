# bilibili-api-skill

基于 [bilibili-api-python](https://github.com/nemo2011/bilibili-api) 的 WorkBuddy 技能包，让 AI 助手能够帮你完成 B站的各种操作。

## 这是什么

这是一个 WorkBuddy 技能（Skill），安装后 AI 助手就能自动调用 bilibili-api-python 库完成以下任务：

- 获取视频/用户/直播信息
- 上传视频到 B站
- 爬取弹幕、字幕、评论
- 搜索视频、用户、专栏
- 查看排行榜、番剧、动态
- 连接直播间 WebSocket 实时弹幕
- 等等...

## 安装方式

### 在 WorkBuddy 中导入

1. 打开 WorkBuddy → 技能管理 → 导入技能
2. 选择本仓库的 `SKILL.md` 文件或整个目录
3. 安装后，在对话中提到 B站相关操作即可自动触发

### 手动安装

将整个文件夹复制到 `~/.workbuddy/skills/bilibili-api/`。

## 技能结构

```
bilibili-api-skill/
├── SKILL.md                     # 核心定义（安装、凭证、快速开始）
└── references/                  # 详细 API 参考
    ├── credential.md            # 凭证获取与配置
    ├── video.md                 # 视频信息、下载、弹幕、字幕、互动
    ├── uploader.md              # 视频上传（含踩坑记录）
    ├── user.md                  # 用户信息、粉丝、投稿
    ├── live.md                  # 直播间 + WebSocket 弹幕（50+ 事件）
    ├── dynamic.md               # 动态获取与发布
    ├── comment.md               # 评论操作
    ├── search.md                # 搜索（8种类型）
    ├── article.md               # 专栏解析
    ├── bangumi.md               # 番剧/影视
    ├── rank.md                  # 排行榜
    └── extended.md              # 音频、登录、收藏夹、创作中心等
```

## 覆盖模块

| 模块 | 文件 | 功能 |
|------|------|------|
| 凭证 | `credential.md` | Cookie 获取、Credential 配置、安全提醒 |
| 视频 | `video.md` | 获取信息、下载链接、弹幕、字幕、点赞投币收藏 |
| 视频上传 | `uploader.md` | 完整上传流程、事件监听、踩坑记录 |
| 用户 | `user.md` | 用户资料、粉丝、关注、投稿、动态、直播间 |
| 直播 | `live.md` | 房间信息、WebSocket 弹幕、礼物、大航海 |
| 动态 | `dynamic.md` | 获取动态、构建并发送动态（含图文） |
| 评论 | `comment.md` | 获取、发送、点赞、置顶、举报 |
| 搜索 | `search.md` | 视频/用户/专栏/直播等 8 种搜索 |
| 专栏 | `article.md` | 专栏信息、内容解析、节点树 |
| 番剧 | `bangumi.md` | 番剧信息、剧集、索引筛选 |
| 排行榜 | `rank.md` | 视频/音乐/直播/漫画/短剧榜 |
| 扩展 | `extended.md` | 音频上传、登录、收藏夹、创作中心、互动视频等 |

## 使用前提

1. Python 3.9+
2. 安装库：`pip install bilibili-api-python aiohttp`
3. B站 Cookie（从浏览器 F12 → Application → Cookies 获取 `SESSDATA`, `bili_jct`, `buvid3`）

## 官方文档

本技能基于 [bilibili-api-python](https://github.com/nemo2011/bilibili-api) 官方文档编写。

- 文档站：[https://nemo2011.github.io/bilibili-api/](https://nemo2011.github.io/bilibili-api/)
- GitHub：[https://github.com/nemo2011/bilibili-api](https://github.com/nemo2011/bilibili-api)
- 源码：[https://github.com/nemo2011/bilibili-api/tree/dev/bilibili_api](https://github.com/nemo2011/bilibili-api/tree/dev/bilibili_api)

## License

MIT
