# hamugua 的私人书源订阅（KPW3 开源阅读专用）

给 Kindle 上 isword 的「开源阅读」（kindle-legado 0.7.0）用的私人书源订阅。自己维护、自己订阅，不依赖任何第三方书源站。

## 订阅链接（复制这条填进 App）

主（jsDelivr CDN，实测国内可读 200）：

```
https://cdn.jsdelivr.net/gh/hamugua/kpw3-legado-sources@main/sources.json
```

## 怎么填

阅读 App：**书源管理 → 右上角 ⋮ → 网络导入/订阅 → 粘贴上面链接 → 确定 → 全选**。

kindle-legado 0.7.0 支持书源链接导入 + 订阅更新，填一次即可。

## 文件

- `sources.json` —— 31 条实测筛选的书源
- `.github/workflows/update-sources.yml` —— 更新入口：我本地重测生成新 sources.json 后上传拿到链接，触发这个 Action 自动拉进仓库并提交，订阅链接不变

## 更新约定

书源是慢变量，不用天天动。大面积失效时我重测一版推上来，链接不变、设备端无需重装。

> 这是公开仓库，拿到链接的人都能读；里面都是公开站点的抓取规则、无隐私内容。
