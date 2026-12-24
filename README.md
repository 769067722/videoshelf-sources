# videoshelf-sources

片源库（VideoShelf）用的**源清单**。只放数据，不放任何视频内容。

## 怎么用

打开片源库 App → 我的 → 在线搜索源 → **导入源清单（贴一次加一批）** → 贴下面任意一个链接 → 点导入。

**国内可用（推荐，走 jsDelivr 镜像）**

```
https://cdn.jsdelivr.net/gh/769067722/videoshelf-sources@main/sources.json
```

**备用（raw 代理）**

```
https://gh-proxy.com/https://raw.githubusercontent.com/769067722/videoshelf-sources/main/sources.json
```

⚠️ 不要用 `raw.githubusercontent.com` 的直链——国内实测直接超时。

## 会发生什么

- 清单里的源，**已经在库里**的按地址归一化自动跳过（`http`/`https`、尾斜杠、大小写都算同一个），不会重复。
- 你改过的源名字**不会被清单覆盖**。
- 每次导入在源管理页底部留一行「导入过的清单 · 时间 · N 个源」，加错了点「删这批」可以整批撤掉。
- 一次最多收 300 条；不是 `/provide/vod` 采集接口的、成人站的会被跳过。

## 文件格式

`sources.json`：

```json
{
  "version": 1,
  "updated": "2026-12-24",
  "sources": [
    { "name": "zuidapi", "url": "https://api.zuidapi.com/api.php/provide/vod/" }
  ]
}
```

`version` 和 `updated` 只给人看，App 不做版本比对——它按地址去重，所以重复导入同一份是安全的。

也可以不用 JSON，直接在 App 里贴纯文本，一行一条：

```
zuidapi https://api.zuidapi.com/api.php/provide/vod/
lovedan https://www.lovedan.net/api.php/provide/vod/
```

## 说明

- 这些源都是第三方的公开采集接口，随时会挂、会换域名。App 每 24 小时会自己体检一遍，连不上的沉底并标红。
- 源站内容与合法性由源站负责；本仓库只存域名清单。
