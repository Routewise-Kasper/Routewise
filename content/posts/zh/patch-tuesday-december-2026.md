---
title: 微软 12 月补丁星期二：修复 1300 多个漏洞
description: 微软 12 月 8 日的例行更新修了 1300 多个漏洞，本批没有已被利用的；Exchange 那个在野利用的漏洞这次仍没有补丁。这里讲清个人用户和管理员各该做什么。
date: 2026-12-10
section: news
category: security
key: patch-tuesday-december-2026
image: /images/lib-20261209-05.jpg
sources:
  - title: "SecurityWeek — Microsoft's December Patches Fix 1,300 Flaws but Not the Exchange Zero-Day"
    url: https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/
  - title: Ivanti — December 2026 Patch Tuesday
    url: https://www.ivanti.com/blog/december-2026-patch-tuesday
faq:
  - q: 家里的 Windows 电脑需要马上更新吗？
    a: 建议尽快装。按 SecurityWeek 的报道，这批新修复的漏洞里暂时没有发现被利用的，不必慌，但 Windows 和 Office 的修复数量都很大，其中包括一个能从锁屏绕过登录限制的讲述人漏洞。在“设置 → Windows 更新”里检查并重启即可。
  - q: 我用 Outlook 收邮件，Exchange 那个漏洞跟我有关吗？
    a: 这个漏洞在 Exchange Server 订阅版的 Outlook 网页版组件里，要处理的是自己架设 Exchange 服务器的单位。个人用户不需要自己动手；如果你用的是公司邮箱，由公司 IT 负责。
  - q: 不同媒体报的漏洞数量为什么不一样？
    a: 统计口径不同。SecurityWeek 算的是微软产品专属的 1329 个 CVE，Ivanti 按微软 12 月 8 日的发布数据算是 1326 个，有的统计还会把浏览器内核等第三方组件算进去。
---

微软在 12 月 8 日发布了本月的例行安全更新，也就是常说的“补丁星期二”。SecurityWeek 统计，这次修复的漏洞超过 1300 个，其中微软产品专属的 CVE 有 1329 个：Windows 811 个，Office 220 个，SQL Server 一百多个，开发工具 78 个。上个月的更新修了 1000 多个，还包括一个已被利用的 Outlook 零日漏洞。

数量很吓人，但需要个人用户特别紧张的东西不多。SecurityWeek 的报道写明，这批新修复的漏洞里，没有一个看起来已经被利用。真正在被攻击的 Exchange 漏洞，这个月反而没有补上。

## 这次更新修了什么

安全公司 Ivanti 按微软的发布数据统计为 1326 个 CVE，其中 105 个评为“严重”，1221 个为“重要”。类型上，权限提升 563 个，远程代码执行 394 个，两类加起来占了大头。

“严重”级别里，Hyper-V 虚拟化组件占 38 个，Excel 11 个，Visio 6 个，Exchange Server 另有 4 个远程代码执行漏洞（与下面说的那个未修复漏洞不是一回事）。

有两个漏洞在补丁发布前就已公开，但都没有被标记为已被利用，微软对两者的评估都是“被利用的可能性较低”：

| 编号 | 组件 | 说明 |
| --- | --- | --- |
| CVE-2026-135312 | Windows 讲述人 | 能接触到设备的攻击者，可在锁屏界面绕过登录限制，以登录账户的身份运行代码；前提是设备开启了微软账户登录选项 |
| CVE-2026-20961 | Entra Connect | 已通过认证的攻击者可以提升权限 |

讲述人这个漏洞需要攻击者拿到你的电脑，远程打不进来。笔记本常带出门、办公室电脑别人也能碰到的话，更新还是早装为好。

## Exchange 零日漏洞仍未修复

CVE-2026-145693 是 Exchange Server 订阅版里 Outlook 网页版（OWA）组件的漏洞，Ivanti 给出的 CVSS 评分为 9.3。它已经在野外被利用，美国 CISA 在 12 月 7 日把它列入了“已知被利用漏洞”目录。到 12 月 8 日的这批更新，微软仍没有发布补丁，也没给出修复时间。

目前能做的只有临时缓解，Ivanti 的整理里列了具体做法。

- 微软重新启用了一项临时缓解措施。之前按要求在 7 月更新后移除过缓解措施的服务器，被拦下的缓解不会自动恢复，需要逐台检查。
- 无法使用自动缓解服务的服务器，可以用微软的 EOMT 脚本手动应用。
- 缓解措施有副作用，包括 OWA 日历打印失效、内嵌图片可能不显示等。
- Exchange 2016 和 2019 不会得到这个修复，微软建议把它们当作长期存在漏洞的系统来对待。

另一个在野利用的是 Azure API Management 的 CVE-2026-139934，Ivanti 给出的评分为 9.8，补丁在本月例行更新之前已经发布。SecurityWeek 提到攻击者曾用它攻击多家机构，其中包括挪威的能源企业。Ivanti 提醒，打补丁并不能撤销已经被盗的凭据，可能暴露的实例要排查入侵痕迹并更换密钥。

## 个人用户该做什么

不用自己架服务器的普通用户，按下面三步走就行。

1. 打开“设置 → Windows 更新”，点“检查更新”，装完后重启。讲述人的修复包含在常规的累积更新里。
2. Office 也有 220 个修复，其中 Excel 有 11 个“严重”。Office 一般会自动更新，可以在任意 Office 应用的“文件 → 账户 → 更新选项”里手动触发。陌生人发来的表格附件，更新前后都别随手打开。
3. 浏览器单独更新。按 Ivanti 的整理，Chrome 158 在 12 月 1 日的版本里修复了 21 个严重漏洞，Chrome 和 Edge 都可以在“关于”页面检查版本。

远程控制软件、VPN 客户端这类常驻后台、权限又高的程序，也值得顺手检查一下版本。这个月初 TeamViewer 刚修过一个评分 10.0 的漏洞，可以看我们的[TeamViewer 漏洞更新说明](/news/teamviewer-critical-flaw-tv-2026-1017/)；远程控制软件平时怎么设置更安全，见[远程控制软件安全指南](/guides/remote-access-safety/)。上个月的补丁里也有几处跟 Windows 自带 VPN 组件有关，见[11 月补丁与 VPN 漏洞](/news/patch-tuesday-vpn-nov-2026/)。

## 管理员的优先顺序

Ivanti 给企业的建议顺序大致是：先逐台确认 Exchange 订阅版的缓解措施是否生效，并单独规划 Exchange 2016/2019 的去留；再排查 Azure API Management 经典层实例；Entra Connect 同步服务器要通过 Entra Connect 安装程序或自动升级来更新，走 Windows 更新是装不上的；之后是 Hyper-V 主机、4 个 Exchange 严重漏洞、Excel 和 Visio。

SecurityWeek 还注意到，微软 12 月的发布说明提到了 Exchange 和 Azure 两个漏洞被利用的情况，但原始安全公告似乎还没同步更新。负责补丁的同事，这几天可以多盯一下公告页面的变动。
