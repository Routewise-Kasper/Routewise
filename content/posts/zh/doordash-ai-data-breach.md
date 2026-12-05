---
title: DoorDash 确认遭 AI 工具入侵：用户联系信息外泄
description: DoorDash 披露攻击者借助自动化 AI 工具进入系统，姓名、邮箱、电话和送餐地址被访问，影响美国、加拿大、澳大利亚和新西兰用户。哪些数据没泄露、该防哪类诈骗，这里讲清楚。
date: 2026-12-06
section: news
category: security
key: doordash-ai-data-breach
image: /images/lib-20261204-03.jpg
sources:
  - title: Help Net Security — DoorDash breached by attackers using AI, user data accessed
    url: https://www.helpnetsecurity.com/2026/12/04/doordash-data-breach-ai-tools/
  - title: SecurityWeek — DoorDash User Information Compromised in AI-Assisted Attack
    url: https://www.securityweek.com/doordash-user-information-compromised-in-ai-assisted-attack/
faq:
  - q: 我用过 DoorDash，银行卡会被盗刷吗？
    a: 按 DoorDash 的说法，这次没有访问完整的银行账户信息、支付卡信息和密码。外泄的主要是姓名、邮箱、电话和送餐地址，风险更多在后续的钓鱼短信和诈骗电话上。不放心的话，可以留意银行卡账单有没有陌生交易。
  - q: 在国内用 Wolt、Deliveroo 或者其他外卖平台受影响吗？
    a: 报道称 Deliveroo 和 Wolt 没有受影响，受影响的是 DoorDash 在美国、澳大利亚、加拿大和新西兰的用户。其他平台和这次事件无关。
  - q: “AI 工具入侵”具体是怎么做到的？
    a: 目前不清楚。DoorDash 只说攻击者使用了自动化 AI 工具，没有公开具体手法，也没有说明是谁干的、出于什么动机。
---

美国外卖平台 DoorDash 在帮助中心发布通知，承认有人用 AI 工具进入了它的系统，访问了用户信息。原话是：“In November, we discovered that unauthorized actors used AI tools to gain access to information about our users.”（11 月，我们发现未经授权的人员使用 AI 工具获取了用户信息。）

Help Net Security 和 SecurityWeek 都在 12 月 4 日报道了此事。SecurityWeek 给出的时间线是：攻击者的访问从 10 月 22 日持续到 11 月 25 日，DoorDash 在 11 月发现。

## 哪些信息被访问了

大部分受影响用户被访问的是联系信息：

| 类别 | 内容 |
| --- | --- |
| 普通用户 | 姓名、邮箱、电话号码、送餐地址或取餐点 |
| 一小部分骑手（Dasher） | 以上信息，外加完成或被分配的配送单数、首次配送日期、部分推荐奖励金额 |

DoorDash 同时列出了**没有被访问**的内容：完整的银行账户信息、支付卡信息、密码，以及骑手的政府签发证件号码和驾照信息。

受影响的用户分布在美国、澳大利亚、加拿大和新西兰。DoorDash 旗下还有 Wolt 和 Deliveroo，在 40 多个国家运营，SecurityWeek 报道说这两个平台没有受影响。

DoorDash 没有公布受影响人数，只说已直接通知受影响用户。攻击者是谁、动机是什么、AI 工具具体用在了哪个环节，它也都没有说。Help Net Security 写得很直接，报道里除了“使用了自动化 AI 工具”之外，没有更多技术细节。

## DoorDash 做了什么

按两篇报道的转述，DoorDash 切断了这次未授权访问、启动调查，并修补了受影响的系统，目前仍在监控。它已经通知执法部门，也请了独立网络安全公司协助处理。

DoorDash 还表示，接下来会更多地用 AI 做防御：“We were already using AI to find and fix vulnerabilities.”（我们本来就在用 AI 查找和修复漏洞。）SecurityWeek 的说法是它正在加强对 AI 驱动攻击的防护。

公司称目前没有证据表明这些数据被用来造成伤害。

## 为什么这件事值得关注

联系信息外泄在数据泄露里很常见。这条新闻引人注意的地方，在于 DoorDash 在官方通知里直接把入侵手段写成了“AI 工具”。

它也不是孤立事件。Help Net Security 在同一篇报道里列了近期另外几起：

- 欧盟委员会 11 月 19 日承认，在遭遇它所说的“AI 生成的网络攻击活动”后，下线了几个应用；
- 几天后，意大利 CSIRT Italia 和瑞士国家网络安全中心（NCSC）发出警告，提到有自主 AI 代理被用来入侵机构，其中包括关键基础设施运营方；
- 加拿大政府报告了它认为与 AI 工具有关的未授权活动，其中包括出口管制在线系统 NEXCOL 被入侵。

这些事件各自的手法和责任方都没有公开定论，报道也没有说它们彼此有关联。能确定的只有一点：越来越多机构在官方通报里直接点出“AI”。

## 用户现在能做什么

这几项信息凑在一起，首先要防的是钓鱼。骗子可以准确叫出你的名字、报出你常用的收货地址，让一条“订单异常”“退款处理”的短信看起来很真。DoorDash 自己的提醒是：对意料之外的邮件、短信和电话保持警惕，不点里面的链接，也不要把密码或登录验证码告诉任何人。

- 收到“DoorDash 客服”的联系，不要从消息里的链接或号码回拨。需要处理订单问题，自己打开 App 进入帮助页面。
- **验证码只在你自己发起登录时才有意义。** 有人打电话说“系统要核对一下，把收到的验证码念给我”，那就是在盗号。
- 密码没泄露，但同一密码用在多个网站上的，趁这次改掉。别的网站一旦出事，攻击者会拿同一组邮箱密码挨个试。
- 骑手留意和收入、奖励有关的诈骗。这次部分骑手的配送单数和推荐奖励金额被访问，骗子可能借“奖励发放”“账户结算”的名义联系。
- 在国外生活或留学、用过 DoorDash 的中文用户，对中文来电也要同样警惕，泄露的电话号码不分语言。

另外说明一下：这类泄露发生在平台的服务器上，和你自己上网时有没有开 VPN 没有关系，VPN 保护的是你设备到网络之间的那一段（具体能防什么、不能防什么，可以看[VPN 能看到我的浏览记录吗](/guides/what-can-vpn-see/)）。前几天富士康的事件也是同样的道理，见[富士康确认服务器遭入侵](/news/foxconn-data-breach-whitearmor/)。

:::note
截至报道时，DoorDash 没有公布受影响人数和攻击者身份，调查仍在进行。后续如有新的官方信息，以 DoorDash 帮助中心的通知为准。
:::
