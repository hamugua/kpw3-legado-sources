# hamugua 的私人书源订阅（KPW3 开源阅读专用）

给 Kindle 上的「开源阅读」（kindle-legado 0.7.0）用的私人书源订阅。自己维护、自己订阅，不依赖第三方书源站的生死。

## 订阅链接

主（jsDelivr CDN，国内可读）：

```
https://cdn.jsdelivr.net/gh/hamugua/kpw3-legado-sources@main/sources.json
```

备（jsdmirror CDN，jsDelivr 抽风时用）：

```
https://cdn.jsdmirror.com/gh/hamugua/kpw3-legado-sources@main/sources.json
```

## 怎么填

阅读 App：**书源管理 → 右上角 ⋮ → 网络导入/订阅 → 粘贴链接 → 确定 → 全选**。
填一次即可，以后仓库 `main` 更新后，App 里点「订阅更新」拉到最新，设备端不用重导。

## 文件

- `sources.json` —— 33 条书源（28 条启用，5 条正版接口源已停用：企鹅浏览、百度小说、纵横中文、追书出版、掌阅小说）。
  实测可用新增：笔趣阁77（新）`https://www.xbiquge77.com`、笔趣阁123（新）`https://www.biquges123.com`，两站《三体（全集）》均 135 章。
- `.github/workflows/update-sources.yml` —— 手动触发入口（workflow_dispatch）。

## 更新约定

书源是慢变量；改完真源后直接推 `main`，订阅链接不变，设备端点「订阅更新」即可。

最近更新：2026-12-18

> 这是公开仓库，拿到链接的人都能读；里面都是公开站点的抓取规则、无隐私内容。
