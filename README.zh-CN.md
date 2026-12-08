# 大模型时间线 · LLM Timeline

> **已归档 · 2026-12-08。** 本项目停止维护：仓库转为只读归档，每周自动采集流程已关闭，数据冻结在 183 条发布记录（2023.01 → 2026.11）。线上页面保留为只读快照。

一条横向的大模型发布时间线，覆盖 2023.01 → 2026.11。上半区是开放权重的淡红色带，下半区是闭源的淡蓝色带，183 条发布记录沿着月份刻度排开，滚轮即横向滚动。

**[打开线上页面 →](https://llm-timeline-amber.vercel.app/)** · [English README](README.md)

![LLM Timeline](public/og.jpg)

## 功能

- **横向时间线**：滚轮左右平移，另支持拖拽、`←` `→` 翻页、92–260 px/月缩放。
- **两侧对抗**：轴线垂直居中，上方开放权重（淡红，79 条），下方闭源（淡蓝，104 条）。开源/闭源是全球通用的坐标，比「国内 vs 海外」更能说明行业格局。
- **月份刻度与发布日**：每个发布日打点并标注日期，同日多款模型合并计数（如 `09.22 · 3`）。
- **贪心分层**：横向会重叠的卡片自动下沉到下一层；密度过高时切换为单行紧凑卡片。三种视口、明暗两套主题下实测零重叠。
- **中英双语**：右上角一键切换，界面文案、厂商名与中文模型名（文心一言 → ERNIE Bot、混元 Hy4 → Hunyuan Hy4）随之本地化，选择持久化。
- **红蓝对抗场**：自写的 WebGL 片元着色器（域扭曲 fBm，不引 three.js）沿轴线铺一条 420px 的流动带——红色向上窜成火舌、蓝色缓慢涌动，交界处互相吞噬。无 WebGL 时回落到纯色带，`prefers-reduced-motion` 下只渲染一帧静态图。
- **明暗主题**：月亮 / 太阳按钮切换，首屏按系统偏好预判，无闪白。
- **悬停详情**：左下角显示日期、厂商、标签与一句话备注。
- **缩略导航**：底部概览条点击定位，年份按钮与「最新」快速跳转。

## 技术栈

React 19 · TypeScript · Vite · Tailwind CSS v4 · shadcn/ui（Base UI 原语）· lucide-react

## 运行

```bash
npm install
npm run dev      # 本地开发
npm run build    # 产物 dist/index.html，JS 与 CSS 已内联
npm run preview  # 预览构建产物
```

## 部署

仓库已关联 Vercel。在其他平台导入时：框架选 **Vite**，构建命令 `npm run build`，输出目录 `dist`。

## 自动化

两条 GitHub Actions，让数据更新不需要人守着：

- **`collect.yml`**：每周一 09:30（Asia/Shanghai）拉取 OpenRouter + Hugging Face，按 `scripts/apply-candidates.mjs` 里的硬规则落地，构建通过后自动开 PR 并在 `build` 检查变绿时自动合并。判定不了的一律不进正史，落到 `data/review.json` 并汇总到 `collect-review` issue：量化/ONNX 派生版、疑似重新上架的老模型、以及在 OpenRouter 上出现的开放权重模型。
- **Vercel Git 集成**：`master` 每次 push 自动重新部署生产。

## 数据

`src/data/models.ts` 共 183 条（开放权重 79 / 闭源 104），单条结构为：

```ts
{ date: '2025-04-05', name: 'Llama 4 Maverick', org: 'Meta', openness: 'open', tag: '旗舰', note?: string }
```

`openness` **按每条记录判定，不按厂商判定**：Qwen3 放权重、Qwen3-Max 不放；GLM-4.5 开源、GLM-5 闭源。这里的「开源」指**开放权重**——权重可公开下载，不等于 OSI 意义上的开源（训练数据与代码未必开放）。同样开放权重，许可也不一样：Apache-2.0、Llama 社区许可、Gemma 使用限制都有。

同一家族带日期的 checkpoint（如 `DeepSeek-V4.1-Flash-1017`、`DeepSeek-V3-0324`）单独收录；只折叠尺寸、量化与 GGUF 变体。

日期取公开发布或上线日期，是人工整理的**代表性样本**，并非全量清单。Claude 全系（2 → 5.5）、Gemini 全系（1.0 → 4 Hydrogen）、Llama 3 / 4 各版本均按厂商官方时间线收录。

改数据就是全部贡献：追加一条记录，布局会自动重排。

## 代码结构

```
src/
├── data/models.ts        # 发布数据，每条带 open / closed 判定
├── lib/timeline.ts       # 月份换算、像素坐标、贪心分层布局
├── lib/i18n.ts           # 中英字典、厂商与模型名本地化
├── components/ui/        # shadcn/ui 组件（Base UI 版）
└── App.tsx               # 画布、刻度带、卡片、顶栏与底栏
```

## 参与贡献

先读 [CONTRIBUTING.md](CONTRIBUTING.md) 与 [CLA.md](CLA.md)。提交必须带 `Signed-off-by` 签署行（`git commit -s`）。

## 许可

[MIT](LICENSE) © 2026 catnuko
