# myapigw.github.io

MyAPIGW 官网（GitHub Pages）—— <https://myapigw.github.io/>

纯静态站点，无构建步骤：推送到 `main` 分支即发布。

## 结构

| 路径 | 说明 |
| --- | --- |
| `index.html` | 英文落地页（默认） |
| `zh/index.html` | 中文落地页 |
| `sitemap.xml` | 站点地图（含 hreflang 双语互指） |
| `robots.txt` | 爬虫规则 + sitemap 指向 |
| `404.html` | 404 页 |
| `favicon.svg` | 站点图标 |

新增页面时记得同步更新 `sitemap.xml`（`<lastmod>` 与条目）。

产品代码与文档在 Monorepo：[`myapigw/myapigw`](https://github.com/myapigw/myapigw)。
