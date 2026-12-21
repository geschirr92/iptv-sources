# iptv-sources

基于 [HerbertHe/iptv-sources](https://github.com/HerbertHe/iptv-sources) 自动更新并部署到 GitHub Pages。

## 在线地址

- 频道列表页面：<https://geschirr92.github.io/iptv-sources/>
- 全部频道订阅：<https://geschirr92.github.io/iptv-sources/all.m3u>

页面里列出了所有可用的 `.m3u`、`.txt` 订阅和 EPG `.xml` 节目单。

## 自动更新

工作流 `.github/workflows/deploy.yml` 会在以下情况运行：

- 推送到 `main` 分支时；
- 手动触发时（Actions → Update and deploy → Run workflow）；
- 每 2 小时定时触发一次。

工作流会执行 `yarn install`、`yarn build`、`yarn m3u`，然后把生成结果发布到 `gh-pages` 分支，由 GitHub Pages 对外提供。

## 来源与许可

数据来源与上游项目相同。本项目基于 GPL-3.0 协议开源，版权归原作者 Herbert He 及贡献者所有。
