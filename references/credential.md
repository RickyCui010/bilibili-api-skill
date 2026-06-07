# Credential 凭证详细参考

> **Official Source:** `https://raw.githubusercontent.com/nemo2011/bilibili-api/dev/bilibili_api/session.py`
> **Docs:** https://nemo2011.github.io/bilibili-api/#/

## Credential 类

```python
from bilibili_api import Credential

credential = Credential(
    sessdata="SESSDATA_VALUE",       # 必填，登录后操作
    bili_jct="BILI_JCT_VALUE",       # 必填，写操作（上传/点赞/评论等）
    buvid3="BUVID3_VALUE",           # 推荐，设备标识
    dedeuserid="USER_UID",           # 可选，用户 UID（自动检测）
    ac_time_value="AC_TIME_VALUE",   # 可选，用于 cookie 刷新
)
```

## Cookie 获取方法

### 方法 1：浏览器手动获取（推荐）

1. 打开浏览器，登录 bilibili.com
2. 按 F12 -> Application -> Cookies -> bilibili.com
3. 查找并复制以下值：

| Cookie 名称 | 说明 |
|-------------|------|
| SESSDATA | 登录凭证（最重要，相当于密码） |
| bili_jct | CSRF token |
| buvid3 | 设备 ID |

### 方法 2：浏览器插件导出

使用 EditThisCookie 或类似插件导出 cookies.json，然后解析。

## 只读 vs 写操作

| 操作类型 | 需要 Credential | 需要哪些参数 |
|----------|----------------|-------------|
| 获取视频信息 | 否 | - |
| 搜索 | 否 | - |
| 获取用户信息 | 否（公开信息） | - |
| 点赞/投币/收藏 | 是 | sessdata + bili_jct |
| 上传视频 | 是 | sessdata + bili_jct + buvid3 |
| 发送评论 | 是 | sessdata + bili_jct |
| 获取私人数据 | 是 | sessdata |

## Cookie 刷新

SESSDATA 有时效性（通常几个月）。刷新需要：
- `ac_time_value`: 从 cookie 或登录响应中获取
- 调用 `credential.check_refresh()` 检查是否需要刷新
- 调用 `credential.refresh()` 执行刷新

## 安全注意事项

1. **绝不泄露 SESSDATA**：它有账号完全控制权
2. 使用环境变量存储：`os.environ.get("SESSDATA")`
3. 不要提交到 Git，添加到 `.gitignore`
