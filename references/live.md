# Live 直播模块

> **Official Source:** `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/live.py`
> **Docs:** https://nemo2011.github.io/bilibili-api/#/modules/live

## 导入

```python
from bilibili_api import live, Credential
```

## LiveRoom 类

```python
room = live.LiveRoom(room_display_id=6, credential=credential)  # credential 可选
```

### 房间信息

| 方法 | 说明 |
|------|------|
| `await room.get_room_info()` | 直播间信息（标题、简介等） |
| `await room.get_room_play_info()` | 房间信息（真实房间号、封禁状态） |
| `await room.get_room_id()` | 真实房间 ID |
| `await room.get_ruid()` | UP主 UID |
| `await room.get_room_play_url(screen_resolution=ScreenResolution.ORIGINAL)` | 直播流 URL |
| `await room.get_room_play_info_v2(...)` | 新版房间信息和清晰度 |

### 弹幕

```python
danmu_info = await room.get_danmu_info()                        # WebSocket 配置
emoticons = await room.get_emoticons()                          # 可用表情包
await room.send_danmaku(danmaku, room_id=None, reply_mid=None)  # 发送弹幕
await room.send_emoticon(emoticon, room_id=None)                 # 发送表情
```

### 用户在房间的信息

```python
user_info = await room.get_user_info_in_room()    # 勋章、等级等
fan_model = await room.get_fan_model()            # 粉丝勋章
```

### 排行榜

```python
dahanghai = await room.get_dahanghai(page=1)      # 大航海列表
gaoneng = await room.get_gaonengbang(page=1)      # 高能榜
seven = await room.get_seven_rank()               # 七日榜
medal_rank = await room.get_fans_medal_rank()     # 粉丝勋章排行
```

### 直播控制（需 credential）

```python
await room.start(area_id=分区ID)     # 开播
await room.stop()                     # 下播
```

### 用户管理

```python
await room.ban_user(uid=123456, hour=1)     # 封禁（-1=永久）
await room.unban_user(uid=123456)           # 解封
await room.get_black_list(page=1)           # 黑名单
```

### 礼物

```python
common_gifts = await room.get_gift_common()
await room.send_gift_gold(uid, gift_id, gift_num, price)
await room.send_gift_silver(uid, gift_id, gift_num, price)
await room.send_gift_from_bag(uid, bag_id, gift_id, gift_num)
```

### 人气票

```python
tickets = await room.get_popular_ticket_num()
await room.send_popular_ticket()
```

### 大航海

```python
await room.sign_up_dahanghai(task_id=1447)
await room.receive_reward(receive_type=2)
info = await room.get_general_info(act_id=100061)
```

### 公告

```python
await room.update_news(content="新公告内容")
```

## LiveDanmaku WebSocket 弹幕

实时接收直播弹幕、礼物、通知等事件。

```python
danmaku = live.LiveDanmaku(
    room_display_id=12345,        # 房间 ID
    debug=False,                  # 是否开启 debug 日志
    credential=credential,        # 可选
    max_retry=5,                  # 最大重试次数
    retry_after=1,                # 重试间隔(秒)
)

# 注册事件
@danmaku.on("DANMU_MSG")
async def on_danmu(event):
    info = event["data"]["info"]
    username = info[2][1]
    text = info[1]
    print(f"[弹幕] {username}: {text}")

@danmaku.on("SEND_GIFT")
async def on_gift(event):
    data = event["data"]["data"]
    print(f"[礼物] {data['uname']} 送出 {data['giftName']} x{data['num']}")

@danmaku.on("SUPER_CHAT_MESSAGE")
async def on_sc(event):
    data = event["data"]["data"]
    print(f"[SC] {data['user_info']['uname']}: {data['message']} ￥{data['price']}")

@danmaku.on("INTERACT_WORD_V2")
async def on_enter(event):
    data = event["data"]["data"]
    print(f"[进场] {data['uname']}")

@danmaku.on("LIVE")
async def on_live_start(event):
    print("[直播] 开播了!")

@danmaku.on("PREPARING")
async def on_preparing(event):
    print("[直播] 下播/准备中")

# 连接
await danmaku.connect()
# 断开
await danmaku.disconnect()
```

### 常用事件列表

**弹幕消息**: `DANMU_MSG`, `DM_INTERACTION`, `RECALL_DANMU_MSG`, `COMMON_NOTICE_DANMAKU`

**礼物**: `SEND_GIFT`, `COMBO_SEND`, `SPECIAL_GIFT`, `GIFT_STAR_PROCESS`

**醒目留言**: `SUPER_CHAT_MESSAGE`, `SUPER_CHAT_MESSAGE_JPN`, `SUPER_CHAT_MESSAGE_DELETE`

**进场**: `INTERACT_WORD_V2`, `ENTRY_EFFECT`, `WELCOME`, `WELCOME_GUARD`

**直播状态**: `LIVE`, `PREPARING`, `STOP_LIVE_ROOM_LIST`

**房间信息**: `ROOM_REAL_TIME_MESSAGE_UPDATE`, `ROOM_CHANGE`, `CHANGE_ROOM_INFO`

**排行榜**: `ONLINE_RANK_V3`, `ONLINE_RANK_TOP3`, `HOT_RANK_CHANGED`, `AREA_RANK_CHANGED`

**大航海**: `GUARD_BUY`

**点赞**: `LIKE_INFO_V3_CLICK`, `LIKE_INFO_V3_UPDATE`

**红包**: `POPULARITY_RED_POCKET_START`, `POPULARITY_RED_POCKET_NEW`, `POPULARITY_RED_POCKET_WINNER_LIST`

**禁言**: `ROOM_BLOCK_MSG`, `ROOM_SILENT_ON`, `ROOM_SILENT_OFF`

**天选时刻**: `ANCHOR_LOT_START`, `ANCHOR_LOT_END`, `ANCHOR_LOT_AWARD`

**连线**: `VOICE_JOIN_SWITCH`, `VIDEO_CONNECTION_JOIN_START`, `VIDEO_CONNECTION_MSG`

**系统**: `NOTICE_MSG`, `ROOM_CONTENT_AUDIT_REPORT`, `WIDGET_BANNER`, `WARNING`, `CUT_OFF`

**特殊**: `ALL`(所有事件), `DISCONNECT`, `TIMEOUT`, `VERIFICATION_SUCCESSFUL`

## 清晰度枚举

```python
from bilibili_api.live import ScreenResolution, LiveProtocol, LiveFormat, LiveCodec

# ScreenResolution: FOUR_K=20000, ORIGINAL=10000, BLU_RAY_DOLBY=401, BLU_RAY=400, ULTRA_HD=250, HD=150, FLUENCY=80
# LiveProtocol: FLV=0, HLS=1, DEFAULT="0,1"
# LiveFormat: FLV=0, TS=1, FMP4=2
# LiveCodec: AVC=0, HEVC=1, DEFAULT="0,1"
```

## 模块级函数

```python
# 获取自己的直播信息
self_info = await live.get_self_info(credential)
self_live_info = await live.get_self_live_info(credential)

# 大航海
dahanghai = await live.get_self_dahanghai_info(page=1, credential=credential)

# 礼物包裹
bag = await live.get_self_bag(credential)
gift_config = await live.get_gift_config(room_id=12345)

# 分区信息
areas = await live.get_area_info()

# 关注列表中的直播间
live_following = await live.get_live_followers_info(credential=credential)
unlive_following = await live.get_unlive_followers_info(page=1, credential=credential)

# 创建直播预约
await live.create_live_reserve(title="预约标题", start_time=1700000000, credential=credential)

# 观看历史
history = await live.get_self_live_watching_history(credential)
```
