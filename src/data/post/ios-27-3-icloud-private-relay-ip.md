---
title: 'Mysk 称 iOS 27.3 重现隐私漏洞：开着 iCloud 私人中继，网站仍可能看到真实 IP'
publishDate: 2026-12-16T10:20:00+08:00
excerpt: 同一个网页发起的两条连接，可能向服务器显示两个不同的 IP 地址。Mysk 发现，苹果此前修复过的 WebTransport 问题在 iOS 27.3 再次出现。
image: /images/blog/blog-ai-12.jpg
category: 科技资讯
tags: [苹果, iOS, iCloud, 隐私保护]
author: AI 学习实验室
---

在 Safari 里打开网页，网站看到的是 iCloud 私人中继提供的临时 IP 地址。可如果同一页面又建立了一条实时连接，服务器就有可能看到用户上网时的真实公网 IP。安全研究团队 Mysk 在 iOS 27.3 上观察到了这种情况。[9to5Mac 报道](https://9to5mac.com/2026/12/15/icloud-private-relay-privacy-failure-is-back-in-ios-27-3/)

## 为什么同一个网页会显示两个地址？

网页加载完成后，还可以继续与服务器交换数据。比如在线协作应用要实时同步其他人的操作，就可能用到一种名为 WebTransport 的通信技术。

按 Mysk 的测试，问题出在这条额外的连接上。常规页面请求可以正常经过私人中继，WebTransport 却可能绕开中继，直接连到目标服务器。这样一来，**即使页面显示的是中继地址，接收实时连接的服务器仍可能记录到真实 IP**。只看页面上显示的地址，很容易漏掉这个差别。[Privacy Guides 对测试结果的整理](https://www.privacyguides.org/news/2026/12/15/private-relay-flaw-returns-in-ios-27-3/)

## 修过的问题怎么又回来了？

据 Mysk 介绍，苹果在 iOS 26.6.1 修复了这处泄露，直到 iOS 27.2.1，修复都仍然有效。到了 iOS 27.3，苹果调整了 WebTransport 处理代理设置的方式。如果用户指定的代理无法支持这类连接，连接就应当失败，以免流量绕过代理直达服务器。

研究人员发现，新版对手动配置的代理执行了这项规则，但在私人中继场景下又出现了直连。Mysk 推测，开发团队修改代理逻辑时，所用代码分支可能漏掉了此前修复私人中继的部分改动。这个解释仍是研究团队的推测，苹果尚未确认具体原因。[AppleInsider 报道](https://appleinsider.com/articles/26/12/15/icloud-private-relay-is-leaky-again-in-ios-273)
