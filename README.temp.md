# IPTV 直播源

这是 [geschirr92/iptv-sources](https://github.com/geschirr92/iptv-sources) 的自动更新页面，所有直播源都可以直接使用。

> 页面每 2 小时自动更新一次，不需要自己下载或手动生成。

## 先用这一份（新手推荐）

**中国频道 —— 复制下面这个链接：**

📺 <https://geschirr92.github.io/iptv-sources/o_s_cn.m3u>

这是本次已经生成好的第一份订阅源，频道数量会随着上游更新而变化。如果它暂时打不开或加载太慢，可以换用页面下方表格里的其他源。

> 注意：要复制以 `.m3u` 结尾的完整链接，不要把网页地址本身 `https://geschirr92.github.io/iptv-sources/` 当成订阅源。

想先用频道少一点的源测试播放器，可以用 CCTV：

<https://geschirr92.github.io/iptv-sources/o_s_cn_cctv.m3u>

## 怎么播放

### 手机 / 电脑播放器

1. 复制上面的 `.m3u` 链接；
2. 打开支持 M3U 订阅的播放器，如 VLC、Kodi、TiviMate 等；
3. 选择“添加订阅”“M3U URL”或“打开网络串流”；
4. 粘贴链接并保存，然后刷新频道列表。

### TVBox 电视盒子（直播）

直播源地址：

<https://geschirr92.github.io/iptv-sources/tvbox/tvbox.json>

在 TVBox 的“直播设置 → 直播源/接口”里添加这个地址。不同 TVBox 版本的菜单名称可能不同。

> 这份 JSON 只提供直播（Live）源，不包含影视点播站点。

### MisaTV 手机 / 电视 App

1. 在 MisaTV 首页点“导入订阅”（或“导入源”）；
2. 选择“订阅地址”标签，粘贴下面的 M3U 链接；
3. 点“开始导入”，预览里会显示“直播源 1 条”，再点“确认导入”；
4. 回到首页，点底部“直播”，即可看到频道列表。

```text
https://geschirr92.github.io/iptv-sources/o_s_cn.m3u
```

> 不要选“粘贴 JSON”标签。那个输入框只接受 JSON 文本，把网址粘进去会提示“不是合法 JSON 对象”。

MisaTV 会把 TVBox 订阅和直播源分开保存；本项目的 `tvbox.json` 只含直播源，建议直接用上面的 `.m3u` 地址导入直播源。

### EPG 节目单

节目单地址示例，全部节目单在下方 EPG 表格里：

<https://geschirr92.github.io/iptv-sources/epg/51zmt.xml>

## 页面说明

| 列名 | 含义 |
| --- | --- |
| channel | 源名称 |
| url | 可直接复制的 M3U / TXT 订阅地址 |
| list | 每个频道的名称、来源和线路链接 |
| count | 本次生成的频道数量 |
| isRollback | `-` 表示从原始源抓取，`✅` 表示原始源失败后已改用上游备份 |

## 所有订阅源

下方表格会自动列出全部源。常用的几个：

- `o_s_cn.m3u`：中国频道（新手推荐）
- `o_s_cn_cctv.m3u`：CCTV（数量少，适合测试播放器）
- `all.m3u`：epg.pw 全部频道
- `o_all.m3u`：iptv.org 全部频道（数量很大，加载会比较慢）

## 自动更新

这个页面由仓库里的 GitHub Actions 自动生成：

- 推送到 `main` 分支时更新；
- 每 2 小时自动更新；
- 也可以在仓库的 Actions 页面手动点击 **Run workflow** 立即更新。

## 常见问题

**为什么有的频道播放不了？**

直播源来自公开网络，频道随时可能失效。页面每 2 小时会自动更新，可以换一个源或换一个频道再试。

**TVBox 里填在哪里？**

`tvbox.json` 只包含直播源，应填在“直播设置 → 直播源/直播地址/接口”等入口。TVBox 的“配置地址”通常用于影视点播 JSON，不同版本的菜单名称也不一样。

**还是不行怎么办？**

记下你使用的 App 名称、填的链接和页面提示（最好截图），再根据 App 版本调整链接格式。

## 数据来源

- <https://epg.pw/test_channel_page.html>
- [iptv.org](https://github.com/iptv-org/iptv)
- [YueChan/Live](https://github.com/YueChan/Live)
- [YanG-1989/m3u](https://github.com/YanG-1989/m3u)
- [fanmingming/live](https://github.com/fanmingming/live)
- [qwerttvv/Beijing-IPTV](https://github.com/qwerttvv/Beijing-IPTV)
- [joevess/IPTV](https://github.com/joevess/IPTV)
- [cymz6/AutoIPTV-Hotel](https://github.com/cymz6/AutoIPTV-Hotel)

EPG 来源：

- [fanmingming/live](https://github.com/fanmingming/live)
- [112114.xyz](https://diyp1.112114.xyz)
- [epg.51zmt.top:8000](http://epg.51zmt.top:8000/)

## Channel

| channel | url | list | count | isRollback |
| ------- | --- | ---- | ----- | ---------- |
<!-- channels_here -->

## EPG

| epg | url | isRollback |
| --- | --- | ---------- |
<!-- epgs_here -->

## LICENSE

GPL-3.0 &copy; Herbert He

本项目基于上游项目 [HerbertHe/iptv-sources](https://github.com/HerbertHe/iptv-sources) 开源，遵循 GPL-3.0 协议。
