---
name: bilibili-api
description: |
  This skill should be used when the user needs to interact with Bilibili (bilibili.com) via the bilibili-api-python library. Covers video info/download, video uploading, user profiles, live streaming with real-time danmaku, dynamic feeds, comments, search, articles, bangumi, rankings, and credential management. Trigger when the user mentions B站, bilibili, 上传视频, 获取视频/用户/直播信息, 弹幕, 动态, 搜索, 排行榜.
---

# Bilibili API Skill

## Official Documentation

If anything in this skill is unclear, incomplete, or returns an unexpected error, **always** fall back to the official sources:

| Source | URL | When to Use |
|--------|-----|-------------|
| **Official Docs Site** | https://nemo2011.github.io/bilibili-api/#/ | Full API reference (JS-rendered, open in browser) |
| **GitHub Repository** | https://github.com/nemo2011/bilibili-api | README, source code, issues |
| **Source Code (dev branch)** | https://github.com/nemo2011/bilibili-api/tree/dev/bilibili_api | Raw `.py` source for each module |
| **Raw Source Files** | `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/{module}.py` | Direct access to module source |

> **When hitting errors or uncertainty**: Use `WebFetch` to read the raw source file directly. Example: `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/video.py` for the video module.

## Overview

Python library for programmatic Bilibili operations. Fully async (asyncio-based), supports aiohttp/httpx/curl_cffi backends. Requires Python 3.9+.

## Installation

```bash
pip install bilibili-api-python
pip install aiohttp        # REQUIRED: one HTTP backend (or httpx/curl_cffi)
pip install Pillow         # Optional, for cover image generation
```

## Credential

Most write operations need a `Credential` object with three cookies from the user's browser:

```python
from bilibili_api import Credential

credential = Credential(
    sessdata="SESSDATA",    # From bilibili.com cookies (F12 -> Application -> Cookies)
    bili_jct="bili_jct",    # CSRF token
    buvid3="buvid3",        # Device ID
)
```

See `references/credential.md` for full details.

## Module Reference

Each module has a dedicated reference with complete API signatures:

| Module | File | Purpose |
|--------|------|---------|
| Credential | `references/credential.md` | Cookie setup, security |
| Video | `references/video.md` | Info, download, danmaku, subtitles, actions |
| Video Uploader | `references/uploader.md` | Upload videos with pitfalls |
| User | `references/user.md` | Profile, videos, followers, subscriptions |
| Live | `references/live.md` | Rooms, WebSocket danmaku, gifts, events |
| Dynamic | `references/dynamic.md` | User dynamics, send/build dynamics |
| Comment | `references/comment.md` | Get/send/like/report comments |
| Search | `references/search.md` | Search videos, users, articles, etc. |
| Article | `references/article.md` | Column articles, parsing, markdown |
| Bangumi | `references/bangumi.md` | Anime/drama info, episodes, filters |
| Rank | `references/rank.md` | All ranking types |
| Extended | `references/extended.md` | Audio, favorites, login, creative center, etc. |

Load the relevant reference file when implementing a specific task. Use the module's async API patterns consistently (all operations are awaited inside `asyncio.run(main())`).

## Quick Start

```python
import asyncio
from bilibili_api import video, Credential

async def main():
    v = video.Video(bvid="BV1uv411q7Mv")
    info = await v.get_info()
    print(info["title"])

asyncio.run(main())
```
