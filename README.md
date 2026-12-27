# 双骰 · Two Dice

一个只做一件事的小网页：每次掷两颗骰子，显示各自点数和合计。

**在线试玩：<https://wubarlynn.github.io/two-dice/>**

## 玩法

- 点击「掷骰子」、点击骰子、按空格键或 `R` 键，每次同时掷两颗骰子。
- 两颗骰子点数独立随机，用 `crypto.getRandomValues` 加拒绝采样，1–6 等概率。
- 掷出对子会盖一枚「对子」朱砂印；合计 11 点及以上为「大」，否则为「小」。
- 右下角保留最近 8 把记录，统计总把数和对子次数，「清零」可重置。
- 右上角可开关掷骰音效（WebAudio 合成，无外部音频文件）。

## 特点

- 纯静态单文件 `index.html`，零依赖、零构建、无外部请求，可离线打开。
- 移动端与桌面端自适应；尊重 `prefers-reduced-motion`；键盘可操作。
- 战绩只保存在本机浏览器 `localStorage`，不上传任何数据。

## 本地运行

直接双击打开 `index.html`，或者：

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

## 部署

仓库 `main` 分支根目录即站点源码，通过 GitHub Pages 发布。
