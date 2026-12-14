---
title: 'MiniMax 的 M Plan 新增 DeepSeek Flash，搭配 M4 怎么省下 72% 的 Token 成本？'
publishDate: 2026-12-14T08:10:00+08:00
excerpt: MiniMax 把自部署的 DeepSeek Flash 开放给 M Plan 全部订阅档位。按其测试，M4 定方案、Flash 执行，部分研发任务能省下约七成 Token 成本。哪些工作适合这样拆？
image: /images/blog/blog-ai-02.jpg
category: AI资讯
tags: [MiniMax, DeepSeek, AI编程, 智能体]
author: AI 学习实验室
---

12 月 13 日，MiniMax 宣布，M Plan 各档订阅用户都可以调用由 MiniMax 自行部署的 DeepSeek-V4.1-Flash。在 MiniMax Code 里，用户可以单独选择 Flash，也可以让它与 MiniMax M4 协作。使用其他兼容的智能体工具时，也能通过 M Plan 订阅密钥调用。[IT 之家报道](https://www.ithome.com/1/041/188.htm) · [接入方式说明](https://news.cocoloop.cn/2026/12/minimax-m-plan-deepseek-flash/)

这次更新回应了部分用户对 M4 消耗订阅额度过快的反馈。MiniMax 称，在常见的基础研发任务中，让 M4 负责规划和验收，把频繁的代码检索、编码和测试交给 Flash，整体效果接近 M4 独立完成，**Token 成本降低了 72%**。[MiniMax 公布的测试结果](https://www.ithome.com/1/041/188.htm)

## 改一个日期格式，两个模型怎么分工？

假设产品要求订单列表和导出的表格都把日期显示为“2026 年 12 月 14 日”。看起来只要改一行代码，但有个问题得先定下来：如果财务系统每天都会读取这份表格，它还能识别改过的日期吗？

按 MiniMax 推荐的分工，可以让 M4 先确认哪些日期给人看、哪些字段还要供程序读取，并写出验收条件。Flash 据此找出涉及的页面和导出逻辑，修改代码、补齐测试。最后由 M4 对照需求检查页面效果和导出样本，确认财务系统依赖的字段仍能正常读取。

这种任务适合拆开，因为做完后能用样本核对结果。反过来，如果排查一个故障时，每一步都得结合前面所有的日志和判断才能决定下一步，反复交接就得反复解释背景。对于这类需要持续掌握全局信息的复杂任务，MiniMax 仍建议由 M4 独立处理。[两种用法的适用场景](https://news.cocoloop.cn/2026/12/minimax-m-plan-deepseek-flash/)

## 72% 算的是哪笔账？

把全程使用 M4 的 Token 成本记作 100，按 MiniMax 的测试，协作方案完成同类任务约花 28。这个数字衡量的是完成任务所花的费用，推不出模型少读写了多少 Token，也不能据此给订阅月费打折。

要看自己的额度能多做多少事，可以拿一批已经验收过的小改动做对照。两种方案从同一版代码出发，用同一组测试验收，把失败重试、返工和最后复核的消耗都算进去，再比较**每完成一项合格改动花掉的额度**。
