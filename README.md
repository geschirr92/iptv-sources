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
| fanmingming/live ipv6 | [fmml_ipv6.m3u](https://geschirr92.github.io/iptv-sources/fmml_ipv6.m3u) <br> [fmml_ipv6.txt](https://geschirr92.github.io/iptv-sources/txt/fmml_ipv6.txt) | [List for fanmingming/live ipv6](https://geschirr92.github.io/iptv-sources/list/fmml_ipv6.list) | 82 | - |
| fanmingming/live itv | [fmml_itv.m3u](https://geschirr92.github.io/iptv-sources/fmml_itv.m3u) <br> [fmml_itv.txt](https://geschirr92.github.io/iptv-sources/txt/fmml_itv.txt) | [List for fanmingming/live itv](https://geschirr92.github.io/iptv-sources/list/fmml_itv.list) | 189 | - |
| fanmingming/live index | [fmml_index.m3u](https://geschirr92.github.io/iptv-sources/fmml_index.m3u) <br> [fmml_index.txt](https://geschirr92.github.io/iptv-sources/txt/fmml_index.txt) | [List for fanmingming/live index](https://geschirr92.github.io/iptv-sources/list/fmml_index.list) | 94 | - |
| YueChan-Live IPTV | [ycl_iptv.m3u](https://geschirr92.github.io/iptv-sources/ycl_iptv.m3u) <br> [ycl_iptv.txt](https://geschirr92.github.io/iptv-sources/txt/ycl_iptv.txt) | [List for YueChan-Live IPTV](https://geschirr92.github.io/iptv-sources/list/ycl_iptv.list) | 96 | - |
| cymz6/AutoIPTV-Hotel lives | [cymz6_lives.m3u](https://geschirr92.github.io/iptv-sources/cymz6_lives.m3u) <br> [cymz6_lives.txt](https://geschirr92.github.io/iptv-sources/txt/cymz6_lives.txt) | [List for cymz6/AutoIPTV-Hotel lives](https://geschirr92.github.io/iptv-sources/list/cymz6_lives.list) | update failed | ✅ |
| YanG-1989 Gather | [y_g.m3u](https://geschirr92.github.io/iptv-sources/y_g.m3u) <br> [y_g.txt](https://geschirr92.github.io/iptv-sources/txt/y_g.txt) | [List for YanG-1989 Gather](https://geschirr92.github.io/iptv-sources/list/y_g.list) | 123 | - |
| joevess/IPTV home | [j_home.m3u](https://geschirr92.github.io/iptv-sources/j_home.m3u) <br> [j_home.txt](https://geschirr92.github.io/iptv-sources/txt/j_home.txt) | [List for joevess/IPTV home](https://geschirr92.github.io/iptv-sources/list/j_home.list) | 0 | - |
| joevess/IPTV iptv | [j_iptv.m3u](https://geschirr92.github.io/iptv-sources/j_iptv.m3u) <br> [j_iptv.txt](https://geschirr92.github.io/iptv-sources/txt/j_iptv.txt) | [List for joevess/IPTV iptv](https://geschirr92.github.io/iptv-sources/list/j_iptv.list) | 0 | - |
| iptv.org All | [o_all.m3u](https://geschirr92.github.io/iptv-sources/o_all.m3u) <br> [o_all.txt](https://geschirr92.github.io/iptv-sources/txt/o_all.txt) | [List for iptv.org All](https://geschirr92.github.io/iptv-sources/list/o_all.list) | 10142 | - |
| iptv.org China | [o_cn.m3u](https://geschirr92.github.io/iptv-sources/o_cn.m3u) <br> [o_cn.txt](https://geschirr92.github.io/iptv-sources/txt/o_cn.txt) | [List for iptv.org China](https://geschirr92.github.io/iptv-sources/list/o_cn.list) | 166 | - |
| iptv.org stream China | [o_s_cn.m3u](https://geschirr92.github.io/iptv-sources/o_s_cn.m3u) <br> [o_s_cn.txt](https://geschirr92.github.io/iptv-sources/txt/o_s_cn.txt) | [List for iptv.org stream China](https://geschirr92.github.io/iptv-sources/list/o_s_cn.list) | 362 | - |
| iptv.org stream China 112114 | [o_s_cn_112114.m3u](https://geschirr92.github.io/iptv-sources/o_s_cn_112114.m3u) <br> [o_s_cn_112114.txt](https://geschirr92.github.io/iptv-sources/txt/o_s_cn_112114.txt) | [List for iptv.org stream China 112114](https://geschirr92.github.io/iptv-sources/list/o_s_cn_112114.list) | 16 | - |
| iptv.org stream China CCTV | [o_s_cn_cctv.m3u](https://geschirr92.github.io/iptv-sources/o_s_cn_cctv.m3u) <br> [o_s_cn_cctv.txt](https://geschirr92.github.io/iptv-sources/txt/o_s_cn_cctv.txt) | [List for iptv.org stream China CCTV](https://geschirr92.github.io/iptv-sources/list/o_s_cn_cctv.list) | 14 | - |
| iptv.org stream China CGTN | [o_s_cn_cgtn.m3u](https://geschirr92.github.io/iptv-sources/o_s_cn_cgtn.m3u) <br> [o_s_cn_cgtn.txt](https://geschirr92.github.io/iptv-sources/txt/o_s_cn_cgtn.txt) | [List for iptv.org stream China CGTN](https://geschirr92.github.io/iptv-sources/list/o_s_cn_cgtn.list) | 12 | - |
| epg.pw China | [cn.m3u](https://geschirr92.github.io/iptv-sources/cn.m3u) <br> [cn.txt](https://geschirr92.github.io/iptv-sources/txt/cn.txt) | [List for epg.pw China](https://geschirr92.github.io/iptv-sources/list/cn.list) | 120 | - |
| epg.pw China National | [cn_n.m3u](https://geschirr92.github.io/iptv-sources/cn_n.m3u) <br> [cn_n.txt](https://geschirr92.github.io/iptv-sources/txt/cn_n.txt) | [List for epg.pw China National](https://geschirr92.github.io/iptv-sources/list/cn_n.list) | 8 | - |
| epg.pw China Country | [cn_c.m3u](https://geschirr92.github.io/iptv-sources/cn_c.m3u) <br> [cn_c.txt](https://geschirr92.github.io/iptv-sources/txt/cn_c.txt) | [List for epg.pw China Country](https://geschirr92.github.io/iptv-sources/list/cn_c.list) | 104 | - |
| epg.pw China Province | [cn_p.m3u](https://geschirr92.github.io/iptv-sources/cn_p.m3u) <br> [cn_p.txt](https://geschirr92.github.io/iptv-sources/txt/cn_p.txt) | [List for epg.pw China Province](https://geschirr92.github.io/iptv-sources/list/cn_p.list) | 34 | - |
| epg.pw All | [all.m3u](https://geschirr92.github.io/iptv-sources/all.m3u) <br> [all.txt](https://geschirr92.github.io/iptv-sources/txt/all.txt) | [List for epg.pw All](https://geschirr92.github.io/iptv-sources/list/all.list) | 508 | - |
| qwerttvv/Beijing-IPTV IPTV Unicom | [q_bj_iptv_unicom.m3u](https://geschirr92.github.io/iptv-sources/q_bj_iptv_unicom.m3u) <br> [q_bj_iptv_unicom.txt](https://geschirr92.github.io/iptv-sources/txt/q_bj_iptv_unicom.txt) | [List for qwerttvv/Beijing-IPTV IPTV Unicom](https://geschirr92.github.io/iptv-sources/list/q_bj_iptv_unicom.list) | 135 | - |
| qwerttvv/Beijing-IPTV IPTV Unicom Multicast | [q_bj_iptv_unicom_m.m3u](https://geschirr92.github.io/iptv-sources/q_bj_iptv_unicom_m.m3u) <br> [q_bj_iptv_unicom_m.txt](https://geschirr92.github.io/iptv-sources/txt/q_bj_iptv_unicom_m.txt) | [List for qwerttvv/Beijing-IPTV IPTV Unicom Multicast](https://geschirr92.github.io/iptv-sources/list/q_bj_iptv_unicom_m.list) | 135 | - |
| qwerttvv/Beijing-IPTV IPTV Mobile | [q_bj_iptv_mobile.m3u](https://geschirr92.github.io/iptv-sources/q_bj_iptv_mobile.m3u) <br> [q_bj_iptv_mobile.txt](https://geschirr92.github.io/iptv-sources/txt/q_bj_iptv_mobile.txt) | [List for qwerttvv/Beijing-IPTV IPTV Mobile](https://geschirr92.github.io/iptv-sources/list/q_bj_iptv_mobile.list) | 135 | - |
| qwerttvv/Beijing-IPTV IPTV Mobile Multicast | [q_bj_iptv_mobile_m.m3u](https://geschirr92.github.io/iptv-sources/q_bj_iptv_mobile_m.m3u) <br> [q_bj_iptv_mobile_m.txt](https://geschirr92.github.io/iptv-sources/txt/q_bj_iptv_mobile_m.txt) | [List for qwerttvv/Beijing-IPTV IPTV Mobile Multicast](https://geschirr92.github.io/iptv-sources/list/q_bj_iptv_mobile_m.list) | 135 | - |

## EPG

| epg | url | isRollback |
| --- | --- | ---------- |
| 112114.xyz | [112114_xyz.xml](https://geschirr92.github.io/iptv-sources/epg/112114_xyz.xml) | - |
| fanmingming/live | [fmml.xml](https://geschirr92.github.io/iptv-sources/epg/fmml.xml) | - |
| 51zmt.top | [51zmt.xml](https://geschirr92.github.io/iptv-sources/epg/51zmt.xml) | ✅ |
| 51zmt.top cc | [51zmt_cc.xml](https://geschirr92.github.io/iptv-sources/epg/51zmt_cc.xml) | ✅ |
| 51zmt.top difang | [51zmt_df.xml](https://geschirr92.github.io/iptv-sources/epg/51zmt_df.xml) | ✅ |

Updated at **Wed Dec 30 2026 13:41:21 GMT+0000 (Coordinated Universal Time)**

## LICENSE

GPL-3.0 &copy; Herbert He

本项目基于上游项目 [HerbertHe/iptv-sources](https://github.com/HerbertHe/iptv-sources) 开源，遵循 GPL-3.0 协议。
