---
title: 'RSA 风波是又一场「假 AI 恐慌」？一篇评论追问 Anthropic 为何沉默'
publishDate: 2026-12-08T00:00:00+08:00
excerpt: 从一则「即将发布声明」的预告，到地方电视台讨论互联网安全，RSA 已被破解的传闻跑在了证据前面。《纽约时报》评论作者泽伊内普·图费克奇追问，实验室在论文公开前就能告诉公众什么？
image: /images/blog/blog-ai-12.jpg
category: AI安全
tags: [Anthropic, RSA, 密码学, 科技监管]
author: AI 学习实验室
---

周一早上，泽伊内普·图费克奇坐在医院候诊室里。地方电视台刚刚还在播感恩节游行和天气，转眼就开始讨论 Anthropic 是否已经让互联网永久失去安全保障。她在 12 月 5 日的《纽约时报》评论中写下这一幕。此时，引发议论的数学研究尚未公开，公众看到的只是一个不断转述的猜测：AI 可能已经破解了 RSA。[图费克奇的评论原文](https://www.nytimes.com/2026/12/05/opinion/anthropic-ai-panic-research.html)

## 一句预告怎样变成了安全警报

RSA 是一种公钥密码算法，用在数字签名、身份验证等环节。如果常用的 RSA 密钥真的可以被轻易破解，银行、医院和通信服务都有理由排查受影响的系统。周日凌晨，Anthropic 的一名安全工程师分享了一个密码学事件评审小组的网站。网页只预告即将发布声明，既没提 RSA，也没说哪些系统需要采取行动。政府部门陆续表态，网上甚至有人建议储水、打印重要文件。[事件经过](https://www.techflowpost.com/en-US/article/35993/ixrh2)

等论文公开，读者才看到两者之间的距离。研究讨论的是在假设具备极大规模量子计算资源的条件下，某些格密码问题可能面临的理论风险。论文没有演示如何破解现实系统使用的 RSA-2048。图费克奇把这轮恐慌称为虚惊，针对的正是从一项待发表的研究跳到“今天的网络通信已经失守”的推断。[密码学研究发布后的报道](https://www.bleepingcomputer.com/news/security/anthropic-cryptography-disclosure-draws-backlash-after-rsa-panic/)

## 论文可以晚些公开，风险范围能否早些说清？

图费克奇批评 Anthropic 在传闻最盛时保持沉默。研究人员可以等到评审结束再公开技术细节，但医院里听新闻的人首先想知道的是，眼前使用的系统是否受影响。只要实验室已经核实论文研究的对象，就可以先说明它与网传说法的关系，告诉公众哪些结论仍待确认。

这也是她对监管者的提醒。一次传闻能让风险登上头条，却很难告诉立法者，哪条规则能保护公众。她主张让独立研究人员有机会核验实验室的说法，要求企业披露风险，并明确产品出了问题由谁负责。文章发布后，Yann LeCun 转发了评论，Steven Pinker 也分享了文章。另一种意见则强调，政府和实验室需要提前向受影响的机构示警。争论落在一个具体问题上：专业机构需要时间核实时，公众最早能得到怎样一份准确说明？[图费克奇的评论](https://www.nytimes.com/2026/12/05/opinion/anthropic-ai-panic-research.html) · [Michael Parekh 的不同看法](https://michaelparekh.substack.com/p/ai-the-ai-fear-arbitrage-and-who)
