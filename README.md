# LMStocker Front —— 量化策略选股静态站

由 `LMStocker_Analyser/front/` 生成器产出的**纯静态站点**，部署在 Cloudflare Workers。

## 部署方式（本地直接部署，最稳）

不用 GitHub 自动构建，直接在本机上传静态文件（当前已验证可用）：

```bash
cd /Users/a1-6/code/LMStocker_front
npx wrangler deploy
```

- 首次运行会提示 `wrangler login`，用浏览器授权你的 Cloudflare 账号；
- Worker 名称 / assets 目录在根目录 `wrangler.jsonc` 里配置（name + assets.directory）；
- 部署成功后访问 `https://<name>.<子域>.workers.dev`（当前实际地址：<https://tocker-front.limanduck.workers.dev>）。

> 说明：之前尝试过 Cloudflare Workers「Git 自动构建」，但多次构建拉取到旧 commit，导致页面不更新。
> 故当前以「本地 `npx wrangler deploy`」为准；等策略稳定后，再在数据机上重新生成 + 本地部署。

## 本地复盘

在本仓执行 `python -m http.server 8197 --bind 127.0.0.1`。用现代浏览器打开 <http://127.0.0.1:8197/>。页面需要 HTTP 获取 JSON 和 gzip 分片，图表库由本站提供。

- 大盘页包含指数、主板涨跌、昨日涨停股晋级、行业与板块表现。外部涨跌停池和资金流保持来源范围。
- 策略对照页比较八个主策略的基线与研究版本。策略页提供当日、历史、变化、后续走势及回测。19 个参考策略沿用原有回测结果。
- “后续走势”自信号日收盘观察。“版本回测”自下一交易日开盘观察，弱转强单独使用信号日开盘作为参照。二者不能直接对比。
- 复查结果已在研发中查看，多版本存在筛选偏差。排名、上冲、下探均为历史观察，不能据此推断交易可实现的收益。

## 维护和重建

源模板在相邻分析仓的 `front/templates/`。仅修改本仓生成文件会在下次构建时丢失。图表许可证见 `assets/vendor/`。

| 路径 | 内容 |
|---|---|
| data/site.json、market.json | 站点导航、数据日期、覆盖和市场汇总 |
| data/策略名/selection.json、history/、changes.json、tracking.json | 本次选股、历史快照、命中矩阵与后续观察 |
| data/quotes/ | 按股票共享的滚动日线 |
| data/studies/批次/ | 冻结的基准、日线分片及各策略的参数摘要、逐年信号 |
| data/策略名/backtest.json | 参考策略和保留的旧格式结果 |

在 `LMStocker_Analyser` 执行以下命令。常规日更复用已发布的研究批次，不会重跑所有参数。

```bash
python -m front.build_site --offline --history-display 35 --out ../LMStocker_front
# 仅在持有对应本地研究快照、需要重新导出时运行
python -m front.study main-r2-20261215 --out ../LMStocker_front
```

切换研究批次及数据准备步骤见分析仓 `docs/spec/scripts.md`。本地验证与提交不会自动部署。
