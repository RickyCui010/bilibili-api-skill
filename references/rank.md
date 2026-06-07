# Rank 排行榜模块

> **Official Source:** `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/rank.py`
> **Docs:** https://nemo2011.github.io/bilibili-api/#/modules/rank

## 导入

```python
from bilibili_api import rank
from bilibili_api.rank import RankType, RankDayType, VIPRankType, LiveRankType, LiveEnergyRankType
```

## 视频排行榜

```python
# 全站排行
rank_data = await rank.get_rank(type_=RankType.All, day=RankDayType.THREE_DAY)
```

### RankType 类型

| 类型 | 说明 |
|------|------|
| `RankType.All` | 全站榜 |
| `RankType.Original` | 原创榜 |
| `RankType.Rookie` | 新人榜 |
| `RankType.Bangumi` | 番剧 |
| `RankType.GuochuangAnime` | 国创动画 |
| `RankType.Documentary` | 纪录片 |
| `RankType.Movie` | 电影 |
| `RankType.TV` | 电视剧 |
| `RankType.Variety` | 综艺 |
| `RankType.Douga` | 动画(分区) |
| `RankType.Music` | 音乐 |
| `RankType.Dance` | 舞蹈 |
| `RankType.Game` | 游戏 |
| `RankType.Knowledge` | 知识 |
| `RankType.Technology` | 科技 |
| `RankType.Sports` | 运动 |
| `RankType.Car` | 汽车 |
| `RankType.Life` | 生活 |
| `RankType.Food` | 美食 |
| `RankType.Animal` | 动物圈 |
| `RankType.Kichiku` | 鬼畜 |
| `RankType.Fashion` | 时尚 |
| `RankType.Ent` | 娱乐 |
| `RankType.Cinephile` | 影视(分区) |
| `RankType.Guochuang` | 国创(分区) |

### 时间类型

| 类型 | 说明 |
|------|------|
| `RankDayType.THREE_DAY` | 3日榜 |
| `RankDayType.WEEK` | 7日榜 |

## 全站音乐榜

```python
# 获取每周音乐榜列表
weekly_list = await rank.get_music_rank_list()
# 获取指定周音乐榜详情
week_detail = await rank.get_music_rank_weekly_detail(week=1)
# 获取指定周音乐榜音频列表
week_musics = await rank.get_music_rank_weekly_musics(week=1)
```

## 大会员热播榜

```python
vip_rank = await rank.get_vip_rank(type_=VIPRankType.VIP)
# VIPRankType: VIP, BANGUMI, GUOCHUANG, MOVIE, DOCUMENTARY, TV, VARIETY
```

## 漫画排行榜

```python
from bilibili_api.rank import MangeRankType

manga_rank = await rank.get_manga_rank(
    type_=MangeRankType.NEW,
    credential=credential,
)
# MangeRankType: NEW, BOY, GRIL, GUOCHUANG, JAPAN, SOUTHKOREA, OFFICAL, FINISH
```

## 直播排行榜

```python
# 首页人气榜
hot_rank = await rank.get_live_hot_rank()

# 大航海榜
sailing_rank = await rank.get_live_sailing_rank()

# 超能用户榜
energy_rank = await rank.get_live_energy_user_rank(
    date=LiveEnergyRankType.MONTH,  # or PRE_MONTH
    pn=1, ps=20,
)

# 通用直播榜
live_rank = await rank.get_live_rank(
    _type=LiveRankType.SAIL_BOAT_VALUE,
    pn=1, ps=20,
)
# LiveRankType: SAIL_BOAT_VALUE, SAIL_BOAT_TICKET, SAIL_BOAT_NUMBER, MASTER_LEVEL, USER_LEVEL

# 用户勋章榜
medal_rank = await rank.get_live_user_medal_rank(pn=1, ps=20)
```

## 短剧榜

```python
phases = await rank.get_playlet_rank_phases()
info = await rank.get_playlet_rank_info(phase_id=12345)
```
