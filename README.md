# LMStocker Front —— 量化策略选股静态站

由 `LMStocker_Analyser/front/` 生成器产出的**纯静态站点**，部署在 Cloudflare Workers。

## 部署方式（本地直接部署，最稳）

不用 GitHub 自动构建，直接在本机上传静态文件（当前已验证可用）：

```bash
cd /Users/a1-6/code/LMStocker_front
npx --prefer-offline wrangler@4.173.1 deploy
```

- 首次运行会提示 `wrangler login`，用浏览器授权你的 Cloudflare 账号；
- Worker 名称 / assets 目录在根目录 `wrangler.jsonc` 里配置（name + assets.directory）；
- 部署成功后访问 `https://<name>.<子域>.workers.dev`（当前实际地址：<https://tocker-front.limanduck.workers.dev>）。

> 说明：之前尝试过 Cloudflare Workers「Git 自动构建」，但多次构建拉取到旧 commit，导致页面不更新。
> 故当前以「本地 `npx --prefer-offline wrangler@4.173.1 deploy`」为准；等策略稳定后，再在数据机上重新生成 + 本地部署。

## 正式站复盘

[策略对照](https://tocker-front.limanduck.workers.dev/#/lab) 显示十个主策略入口，两个 Tiger 变体归在同一分类。[进攻型分时](https://tocker-front.limanduck.workers.dev/#/offensive_intraday)按 W1 当天和 W3 三日分榜，展开查看有效波、分钟量、回撤和拒绝原因。回测按小流通盘展示三日触板、封板和可卖结果，止跌后进攻区分近期指数和历史 ETF 代理。选股标明实际版本，回测支持逐版展开参数。参考树按 Sequoia-X、KHunter 和 Astra 折叠，仅展示手工归档和冻结研究。可查看榜首、前三、评分各档胜率与区间。主版本和研究候选独立展示。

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
python -m front.build_site --strategies daily --offline --history-display 35 --out ../LMStocker_front
# 仅在持有对应本地研究快照、需要重新导出时运行
python -m front.study rank-p5-20261216 --price-run main-r2-20261215 --out ../LMStocker_front
```

切换研究批次及数据准备步骤见分析仓 `docs/spec/scripts.md`。本地验证与提交不会自动部署。

## 轮动、分期回测与信号图

[大盘轮动](https://tocker-front.limanduck.workers.dev/#/market) 支持行业、概念、日度、月度与名次变化。[各策略回测](https://tocker-front.limanduck.workers.dev/#/lab) 进入各版本按期明细，点股票查看策略信号图。历史选股保留原始记录与独立回放，后续走势按信号收盘观察，普通回测次日开盘。竞价两者均按信号当天开盘。可按信号月和自然周筛选。

`assets/review.js` 管理轮动、回放和分期表，`assets/patterns.js` 管理各策略的形态窗口和分钟事件。日更只刷新已归档参考信号的价格。请保留 `data/*/replay.bin`、`data/minute_paths/` 及研究分片。冻结价格文件按六位代码单独加载，切换新版时请刷新旧页面。

## Tiger 策略

[总回测](https://tocker-front.limanduck.workers.dev/#/tiger) 展示底部双涨停 J3 和底部震荡向上 E2。默认用 60 个交易日最高价除以次日开盘价，点击对应档位查看全部个股，可换首板基准或仅可卖区间。合并时同日同股优先 J3，保留旧版研究和独立价格分片。

## 看盘与跟踪

[短线看盘](https://tocker-front.limanduck.workers.dev/#/sentiment) 汇总每天涨停、月度概念与历史妖股。[日线主升浪](https://tocker-front.limanduck.workers.dev/#/trend) 汇总量化火车轨。底部放量异动与爆量首板在同一组。进攻分时按当天、近三日分别排名，允许筛前五日、十日封板。由相邻分析仓的 `python -m scripts.daily.refresh_tracking` 更新近一个月的后续走势。数据说明见分析仓 `docs/spec/panorama.md`。

[超买超卖](https://tocker-front.limanduck.workers.dev/#/rsi) 在大盘下方单列，按行业和概念指数分别计算。涨停、月度曲线、历史选股和大盘板块排行默认按项目上位概念聚合，可切换细分概念和行业。搜“特高压”可查“电力电网”的命中股票。题材归类在分析仓 `config/concepts.json` 维护。

[三态条件强度](https://tocker-front.limanduck.workers.dev/#/conditional_strength) 日更使用 V1。选股列和 K 线展示 60 / 120 日箱宽、日振幅中位数和强涨次数。回测支持切换严格版 C1、活跃版 V1 及原 R2a。日更活跃标准与研究收益优先的选择分开。

[每日热门概念](https://tocker-front.limanduck.workers.dev/#/market) 按同花顺概念资金流表的涨幅排列，列出有快照的交易日、采集日期差异和可比指数核对结果。个股题材来自东财，主板上位概念依照项目字典合并。详见分析仓 `docs/reviews/2026-12-21/concepts.md`。
