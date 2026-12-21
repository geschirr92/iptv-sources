# iptv-sources

自动更新 IPTV 直播源，通过 GitHub Pages 提供中文使用引导和订阅地址。

## 第一次使用

在线页面：<https://geschirr92.github.io/iptv-sources/>

**第一份电视源（中国频道）：**

<https://geschirr92.github.io/iptv-sources/o_s_cn.m3u>

把它复制到支持 M3U 的播放器（VLC、Kodi、TiviMate 等）里，添加为网络订阅即可。

注意要复制以 `.m3u` 结尾的完整链接，不要把网页地址本身当成源。

- 想先测试播放器：<https://geschirr92.github.io/iptv-sources/o_s_cn_cctv.m3u>
- TVBox 直播源：<https://geschirr92.github.io/iptv-sources/tvbox/tvbox.json>
- EPG 节目单示例：<https://geschirr92.github.io/iptv-sources/epg/51zmt.xml>

页面下方有全部源的表格，以及每个源的 M3U、TXT 和频道列表。

使用 MisaTV 时，点“导入订阅” → “订阅地址” → 粘贴 M3U 链接 → 开始导入并确认，然后进底部“直播”。不要选“粘贴 JSON”，那个输入框只接受 JSON 文本。

## 自动更新

工作流 `.github/workflows/deploy.yml` 会在以下情况运行：

- 推送到 `main` 分支时；
- 每 2 小时定时触发；
- 手动触发时（Actions → Update and deploy → Run workflow）。

工作流会执行 `yarn install`、`yarn build`、`yarn m3u`，然后把生成结果发布到 `gh-pages` 分支，由 GitHub Pages 对外提供。

直播源中的部分频道可能随时失效；页面会每 2 小时自动更新。TVBox 的 `tvbox.json` 只包含直播源，应填在“直播设置 → 直播源/直播地址”等入口，而不是影视点播的“配置地址”。

## 来源与许可

数据来源与上游项目相同。本项目基于 [HerbertHe/iptv-sources](https://github.com/HerbertHe/iptv-sources) 开源，遵循 GPL-3.0 协议，版权归原作者 Herbert He 及贡献者所有。
