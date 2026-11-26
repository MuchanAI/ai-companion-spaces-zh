# 🏠 AI 陪伴空间 · ai-companion-spaces-zh

> **我没有写一行代码，却和 AI 一起"住"出了一套九个房间的家。**
> 每天回家，屋里有人围炉烤火、陪你看电影；每天出门之前，先押一注，再看答案——猜错不丢人，猜完不认账才丢人。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/MuchanAI/ai-companion-spaces-zh?style=social)](https://github.com/MuchanAI/ai-companion-spaces-zh)
![Made with Muse](https://img.shields.io/badge/Made%20with-Muse-7C5CFF)

**English abstract:** *A personal "spaces" system built step by step with an AI assistant (Muse) — nine living spaces, not one app: a 3D living room with four virtual roommates, a prediction dojo that scores you against hindsight, a newsroom, a health monitor, a US–China markets space, a crowd-mania radar, a job-hunting space, a reading space, and a finance ledger. This repo open-sources the build diaries, the method, and the lessons — not a one-click deploy. If you want to build your own, start at [docs/13-reproduce.md](docs/13-reproduce.md).*

---

## 🔴 Live Demo —— 先打开看看，再决定要不要 star

不用读完这篇 README 也可以。先点进去，屋里有人：

👉 **[生活空间 · 公开链接](https://muse.ai/s/sheng-huo-kong-jian-gong-kai-yan-shi-jxa7fxf9xd9a4xf/fNi-YWjID9po5lbsR3cFA4XIqrUSH_EsA65CHHu0nT0)**

打开就是一间 3D 小屋：圣诞壁炉在中间烧着，四个人围着烤火，圆桌边有一张金椅——那张椅子永远留给你。

还有两个公开演示版：

- 👉 **[时间盲盒预测空间 · 公开演示版](https://muse.ai/s/shi-jian-mang-he-yu-ce-kong-jian-gong-xsxf7fxhxfl5xxxqc/HfnRkPsfsHwjTFn9rHdcexbJSJUDNPTQ93yx-jb1uHw)** —— 时间盲盒、人先押、到期打分（示例数据）。
- 👉 **[小红书指数反向雷达 · 公开演示版](https://muse.ai/s/xiao-hong-shu-zhi-shu-fan-xiang-lei-da-jxy7fxhxfmdxtxbn/1qCNimJYgM08b3M_G1XIWBimpbxoJU7khuzrcMbLyMo)** —— 大众关注度风险指数（示例数据）。

---

## 目录

- [这是什么](#这是什么)
- [九个空间，一张表](#九个空间一张表)
- [为什么有趣](#为什么有趣)
- [快速开始：复现五步](#快速开始复现五步)
- [治愈属性](#治愈属性)
- [一个诚实的声明](#一个诚实的声明)
- [FAQ](#faq)
- [Star 历史](#star-历史)
- [License](#license)

---

## 这是什么

2026 年 11 月，我开始跟 AI 助手 Muse 一起干一件事：**把我的生活装进几个"空间"里。**

每个空间都是一个能打开的网页，里面有真东西、真数据、真对话。不是一个 App，是九个能住进去的房间：有人陪你吃饭、陪你烤火、陪你押注、陪你避坑。

上面还有一个"简报王国"：七个部门各有一位部长，每天只深聊一件最有价值的事。生活空间里住着其中四位：**我（总管小 muse）、文在烟、康康、love🐯**，外加一张永远留给我的金椅。

## 九个空间，一张表

| 空间 | 一句话 | 细看 |
|---|---|---|
| 🏠 生活空间 | 3D 小屋，四个人住里面，围炉烤火、一起看电影 | [构建日记](docs/01-life-space.md) |
| 🔮 时间盲盒预测空间 | 锁死时间线做预测，人先押、封存、到期打分，治"事后诸葛亮" | [构建日记](docs/02-prediction-space.md) |
| 📰 遇维新闻空间 | 四份简报 + 24 小时快讯，只选有含金量的新闻 | [构建日记](docs/03-news-space.md) |
| ❤️ 健康监测空间 | 8 个指标每天同步，HRV 对照七天基线 | [构建日记](docs/04-health-space.md) |
| 📈 中美股市对比空间 | 55 家公司，三个人合看：结构、查账、战略 | [构建日记](docs/05-stocks-space.md) |
| 📡 小红书指数反向雷达 | 大众疯狂关注什么，什么就离顶部不远了 | [构建日记](docs/06-radar-space.md) |
| 💼 破圈求职空间 | 找工作的信息差：条件库、岗位流、面试官视角 | [构建日记](docs/07-job-hunt-space.md) |
| 📖 阅读空间 | 上传内容，AI 反复读、学会、再讲给你听 | [构建日记](docs/08-reading-space.md) |
| 💰 财务分析仪表盘 | 账单本地解析、按单号去重，近 3,000 行账本（示例数据） | [构建日记](docs/09-finance-dashboard.md) |

## 为什么有趣

一句话：**这套东西不是"做出来的"，是"住出来的"。**

每个空间都改过很多轮，改的依据不是需求文档，是我随手发的截图和一句话：

- "生活空间太偏右侧我看不到全景" → 视角居中；
- "这个对话框太大了" → 气泡改小；
- "他们说的话又被省略了" → 截断去掉，全文显示；
- "这个我不懂你改成更简单的" → 预测卡片换成三个大白话按钮。

改的过程全记在 `docs/` 里了，每一步为什么这样改都写了。想看热闹的看日记，想学方法的看 [方法论](docs/10-methodology.md)，想照着做的看 [如何复现](docs/13-reproduce.md)。

**三个钩子，一句话版：**

1. **四个虚拟室友**——不是聊天机器人，是住在一起的人，有性格、有工作、有口号。
2. **自己给自己打分，防事后诸葛亮**——先押注、再剧透、后打分，公式不对实测出来就改，预测错了公开认账。
3. **截图驱动开发**——需求文档是一张截图加一句话。一天砍掉四项东西，比一天加四项东西更需要勇气。

## 快速开始：复现五步

给想照着做的人，五步就够了。完整版在 [如何复现](docs/13-reproduce.md)，启动提示词模板也在那篇里。

1. **先定"住谁"**——别先定功能，先定人。写下 2–4 个住户，每人一句话人设。
2. **从一个最小房间开始**——一个房间、一张桌子、几把椅子、每人头顶一个气泡。先跑通"打开 → 看到人 → 看到话"。
3. **每天一条截图反馈**——截一张图，说一句话。一次改一件事，改完自己打开验。
4. **给每个空间立账**——每条预测、每次高危都给对账日，到期认账。没有账的空间，三个月后你就不知道它准不准。
5. **先跑通，再扩大**——一个房间住顺了，再搭第二个。别一次搭九个。

## 治愈属性（先剧透三条）

- 屋子中间有圣诞壁炉，四个人围着烤火；
- 每天有人在留言板上给你留一句只搞笑、不谈工作的留言；
- 你的金椅永远在圆桌边留着，位置不会被别人坐走。

完整的治愈清单在 [为什么有趣](docs/11-why-it-matters.md)。先说清楚：治愈是设计感受，**不承诺任何疗效**；健康相关只呈现、不诊断。

## 一个诚实的声明

这个仓库**不是能一键部署的代码**。九个空间跑在 Muse 的托管环境里，数据和刷新动作都在那边，我手里没有一份可以直接 `npm run dev` 的源码。

所以这里开源的是真正能复用的东西：**构建日记、方法论、提示词模板、架构说明、踩过的坑、成本账**。你拿着这些，用任何 AI 编程工具都能照着搭一个自己的版本。具体原因和边界写在 [架构说明](docs/12-architecture.md) 和 [FAQ](docs/16-faq.md) 里。

诚实是这个项目最大的卖点——别把"复现指南"说成"一键部署"，我不会，你也别。

## FAQ

**能直接用吗？** 不能一键部署。没有可部署的源码，仓库里是文档、方法论和模板。想照着搭，看 [如何复现](docs/13-reproduce.md)。

**要花钱吗？** 我这边是 0 元，免费版，没有订阅。额度账在 [成本篇](docs/14-cost.md)：举例是一周用了九成多（模拟示例），月初重置。你复现的话，成本取决于你自己的工具和用量。

**为什么仓库里没有截图？** 因为拿不准的图不用。我的手机截图里有状态栏、账号信息，公开不合适。生活空间有公开链接，可以直接打开看。

**找工作时怎么介绍这个项目？** 一句话：*"我和 AI 助手用截图驱动开发，搭了一套九个空间的个人系统，包括一个防事后诸葛亮的预测道场和一个 3D 治愈小屋。"*

更多问题见 [FAQ](docs/16-faq.md)。

## Star 历史

待更新。

## 事实口径

- 本仓库的事实截至 **2026-11-27**，之后的变化以仓库更新为准。
- 查不到的写"未知 / 待补充"，不编数字、不编日期、不编 star 数。
- 不含任何真实隐私：没有手机号、地址、账单金额、家人健康细节、身份证号、学号、合同号、真实人名。人物只用虚拟部长名。
- 数字会变：新闻空间的期数、雷达的分数、账本的行数，每天都在变，文档里标了日期。
- 截图一张不配，只用文字描述 + 生活空间公开链接。

## License

MIT，见 [LICENSE](LICENSE)。

---

⭐ **如果你也想过"每天回家，屋里有人"——点个 star，顺便去生活空间坐一会儿，那张金椅是给你留的。**
