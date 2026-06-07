# Video Uploader 上传模块参考

> **Official Source:** `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/video_uploader.py`
> **Docs:** https://nemo2011.github.io/bilibili-api/#/modules/video_uploader

> **This is the most complex module. Read carefully to avoid pitfalls.**

## 导入

```python
from bilibili_api import video_uploader, Credential
```

## 完整上传流程

### 步骤 1：准备凭证

```python
credential = Credential(
    sessdata="your_sessdata",
    bili_jct="your_bili_jct",
    buvid3="your_buvid3",
)
```

### 步骤 2：创建 VideoUploaderPage（分P）

```python
page = video_uploader.VideoUploaderPage(
    path="/path/to/video.mp4",  # 视频文件绝对路径
    title="分P标题",             # 该分P的标题
    description="分P描述",       # 该分P的描述
)

# 多 P 上传
pages = [
    video_uploader.VideoUploaderPage(path="video1.mp4", title="Part 1"),
    video_uploader.VideoUploaderPage(path="video2.mp4", title="Part 2"),
]
```

### 步骤 3：创建 VideoMeta（视频元数据）

**IMPORTANT: `cover` 是必填参数，不能传空字符串 `""`！**

```python
meta = video_uploader.VideoMeta(
    tid=160,                    # 必填: 分区 ID
    title="视频标题",           # 必填: 最多 80 字
    desc="视频简介",            # 必填: 最多 2000 字
    cover="/path/to/cover.png", # 必填: 封面图片路径，不能为空
    tags=["标签1", "标签2"],    # 必填: 1-10 个标签
    original=True,              # 是否原创，默认 True
    source="https://...",       # 转载来源 URL（转载时必填）
    recreate=False,             # 是否允许重新创建（推荐 False）
    no_reprint=True,            # 禁止转载（推荐 True）
    # 以下为可选参数:
    dynamic="发布动态文案",      # 发布时同步动态
    delay_time=None,            # 定时发布时间（datetime 对象或时间戳）
    up_selection_reply=False,   # UP主精选评论
    up_close_danmu=False,       # 关闭弹幕
    up_close_reply=False,       # 关闭评论
    lossless_music=False,       # 无损音质
    dolby=False,                # 杜比音效
    subtitle=None,              # 字幕信息 dict
    open_elec=False,            # 开启充电
    neutral_mark=None,          # 中立声明
)
```

#### 如果不想准备封面图，用 Pillow 生成

```python
from PIL import Image
img = Image.new("RGB", (1920, 1080), color=(200, 100, 80))
img.save("temp_cover.png")
```

### 步骤 4：创建 Uploader 并启动

```python
uploader = video_uploader.VideoUploader(
    pages=[page],
    meta=meta,
    credential=credential,
    cover=None,         # 如果 meta 已包含 cover 则不需要
    line=None,          # 上传线路，None=自动选择
)

result = await uploader.start()
print(result)  # {"bvid": "BVxxxxxx", "aid": 123456789}
```

## 上传线路

```python
from bilibili_api.video_uploader import Lines

# 可用线路:
# Lines.BDA2    - 百度
# Lines.QN      - 七牛
# Lines.WS      - 网宿
# Lines.BLDSA   - BLDSA

uploader = video_uploader.VideoUploader(
    ...,
    line=Lines.BDA2,  # 手动指定线路
)
```

如果不指定，库会自动测速选择最快线路。

## 事件监听

```python
from bilibili_api.video_uploader import VideoUploaderEvents

@uploader.on(VideoUploaderEvents.PREUPLOAD.value)
async def on_preupload(data):
    print("开始预上传...")

@uploader.on(VideoUploaderEvents.PRE_CHUNK.value)
async def on_chunk(data):
    print(f"分块 {data['chunk_number']}/{data['total_chunk_count']}")

@uploader.on(VideoUploaderEvents.AFTER_PAGE_SUBMIT.value)
async def on_page_done(data):
    print(f"分P上传完成")

@uploader.on(VideoUploaderEvents.PRE_SUBMIT.value)
async def on_submit(data):
    print("正在提交视频...")

@uploader.on(VideoUploaderEvents.COMPLETED.value)
async def on_complete(data):
    print(f"上传完成! BV={data['bvid']}, AV={data['aid']}")

@uploader.on(VideoUploaderEvents.FAILED.value)
async def on_failed(data):
    print(f"上传失败: {data}")
```

## 完整事件列表

| 事件 | 触发时机 |
|------|---------|
| PRE_PAGE | 开始处理分P |
| PREUPLOAD | 预上传（获取上传信息） |
| PREUPLOAD_FAILED | 预上传失败 |
| PRE_CHUNK | 开始上传分块 |
| AFTER_CHUNK | 分块上传完成 |
| CHUNK_FAILED | 分块上传失败 |
| PRE_PAGE_SUBMIT | 提交分P前 |
| PAGE_SUBMIT_FAILED | 提交分P失败 |
| AFTER_PAGE_SUBMIT | 提交分P后 |
| AFTER_PAGE | 分P处理完毕 |
| PRE_COVER | 上传封面前 |
| AFTER_COVER | 上传封面后 |
| COVER_FAILED | 上传封面失败 |
| PRE_SUBMIT | 提交视频前 |
| SUBMIT_FAILED | 提交视频失败 |
| AFTER_SUBMIT | 提交视频后 |
| COMPLETED | 上传完成 |
| ABORTED | 用户中止 |
| FAILED | 上传失败 |

## 踩坑记录 (ISSUES)

### Issue 1: cover 不能为空字符串

```python
# WRONG - throws FileNotFoundError
meta = video_uploader.VideoMeta(..., cover="")

# RIGHT - pass a valid file path
meta = video_uploader.VideoMeta(..., cover="/path/to/cover.png")
```

### Issue 2: 缺少 HTTP 请求库

```python
# Error: ArgsException: 您未安装请求库
# Fix:
pip install aiohttp  # or httpx or curl_cffi
```

### Issue 3: 提交时 21150 错误

错误信息: "投递稿件正在处理中，请稍后编辑提交"

可能原因和解决方案:
- 添加 `source="https://www.bilibili.com"`
- 添加 `recreate=False`
- 添加 `no_reprint=True`
- 尝试不同分区 tid
- 标签数量加到 3-4 个
- 如果仍有问题，检查标题是否超过 80 字

### Issue 4: 上传后视频显示"不见了"

正常现象。B站新上传视频需要审核（通常几分钟到几小时），审核通过后才会公开显示。可在创作中心查看进度。

### Issue 5: SESSDATA 格式

Cookie 中的 SESSDATA 可能包含 URL 编码字符（如 `%2C`, `%2A`），直接复制即可，库会自动处理。不需要手动 decode。

## 编辑已上传视频

```python
from bilibili_api.video_uploader import VideoEditor, VideoEditorEvents

editor = VideoEditor(
    bvid="BVxxxxxx",
    credential=credential,
)

# 修改信息
await editor.edit(
    tid=160,
    title="新标题",
    desc="新简介",
    tags=["新标签"],
    cover="/new/cover.png",
)
```
