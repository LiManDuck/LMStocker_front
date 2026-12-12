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

## 页面结构

- 左侧栏：各策略列表（点击切换）
- 右侧：
  - **选股**：该策略选出的股票（代码/名称/现价/评分/说明），每只可看日K线；进攻型分时额外提供每日分时图
  - **历史回测**：统计卡片 + 逐笔明细，每笔可看K线

## 目录

```
index.html / assets/app.js / assets/style.css
assets/charts/<strategy>/...        # 选股K线
assets/backtest_charts/<strategy>/   # 回测K线
assets/intraday/offensive_intraday/  # 分时图
data/site.json / data/<strategy>/*.json
```

## 重新生成（在 LMStocker_Analyser 仓）

```bash
python -m front.build_site --strategies all --universe main_board --out /Users/a1-6/code/LMStocker_front
# 只刷新单个策略：
python -m front.build_site --strategies tiger_capture --universe main_board --out /Users/a1-6/code/LMStocker_front
```

生成后提交本仓并 `npx wrangler deploy`。
