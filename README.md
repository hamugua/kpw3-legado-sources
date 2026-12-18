# hamugua 的私人书源订阅（KPW3 开源阅读专用）

给 Kindle 上的「开源阅读」（kindle-legado 0.7.0）用的私人书源订阅。自己维护、自己订阅，不依赖第三方书源站的生死。

## 订阅链接

主（jsDelivr CDN，国内可读）：

```
https://cdn.jsdelivr.net/gh/hamugua/kpw3-legado-sources@main/sources-v2.json
```

备（jsdmirror CDN，jsDelivr 抽风时用）：

```
https://fastly.jsdelivr.net/gh/hamugua/kpw3-legado-sources@main/sources-v2.json
备2：`https://cdn.jsdmirror.com/gh/hamugua/kpw3-legado-sources@main/sources-v2.json`
```

## 怎么填

阅读 App：**书源管理 → 右上角 ⋮ → 网络导入/订阅 → 粘贴链接 → 确定 → 全选**。
填一次即可，以后仓库 `main` 更新后，App 里点「订阅更新」拉到最新，设备端不用重导。

## 文件

- `sources.json` / `sources-v2.json` —— **16 条书源**（内容相同；老路径部分 CDN 边缘仍缓存旧 33 条，设备端统一用 v2）（全部启用，无停用条目）。
  2026-12-18 换血：从 5 个当天更新的公开池（wangjunnihao/legado-sources 有效版、tickmao/Novel、shidahuilang、josephgg、XIU2）合并 2689 条 → 去重、去掉规则依赖 JS/XPath 的源，得 837 个候选 → PC 实测「搜索→目录→正文」三关（《三体》《诡秘之主》《凡人修仙传》），只留三本书全通的 16 条。
  旧版 33 条里搜不出来的（篱笆文学、话本小说、阅友小说、三七小说、次元姬子、晋江文学、快书网、英文小说、双语小说）、正版但读不了的（红薯、轻菠萝包等）以及重复站群已全部删除。
- `.github/workflows/update-sources.yml` —— 旧的手动触发入口（workflow_dispatch），保留无害。

## 更新约定

书源是慢变量；改完真源后直接推 `main`，订阅链接不变，设备端点「订阅更新」即可。
推送后记得 purge jsDelivr 缓存：

```
curl "https://purge.jsdelivr.net/gh/hamugua/kpw3-legado-sources@main/sources.json"
```

最近更新：2026-12-18

> 这是公开仓库，拿到链接的人都能读；里面都是公开站点的抓取规则、无隐私内容。
