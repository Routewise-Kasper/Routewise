---
title: TeamViewer 高危漏洞：哪些版本要马上更新
description: TeamViewer 12 月 7 日修复一个 CVSS 10.0 的漏洞链，攻击者可经网络在设备上执行代码。这里列出各平台修复版本，以及查版本和暂时无法更新时的处理办法。
date: 2026-12-08
section: news
category: security
key: teamviewer-critical-flaw-tv-2026-1017
image: /images/lib-20261204-02.jpg
sources:
  - title: TeamViewer — Security Bulletin TV-2026-1017
    url: https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/
  - title: "The CyberSec Guru — TeamViewer CVSS 10.0 Zero-Click RCE: Patch CVE-2026-125690 Now"
    url: https://thecybersecguru.com/news/teamviewer-cve-2026-125690-cvss-10-rce-patch
faq:
  - q: 我只是偶尔用 TeamViewer 帮家人看电脑，也要更新吗？
    a: 要。TeamViewer 的公告点名受影响的包括完整客户端、Host、QuickSupport 和便携版，普通个人用户常装的就是这几种。更新到公告里的修复版本或更高版本即可；如果早就不用了，直接卸载更省事。
  - q: 这个漏洞已经被黑客利用了吗？
    a: 按 TeamViewer 12 月 7 日的公告，目前没有迹象表明漏洞被利用过，公告发布前也没有被公开过。技术细节暂未公布，TeamViewer 说会在之后更新公告时补上。
  - q: TeamViewer 在服务器端已经做了防护，还需要自己更新吗？
    a: 需要。公告写明，服务器端的措施只是让未更新的设备暂时只接受以前连过的伙伴发起的连接，不能代替安全更新。
---

远程控制软件 TeamViewer 在 12 月 7 日发布安全公告 TV-2026-1017，修复了一个漏洞链，编号 CVE-2026-125690，CVSS 3.1 评分 10.0，是这套评分里的最高分。公告的说法是，攻击者可以经过网络在受影响的设备上执行代码。TeamViewer 在公告里写道：“We strongly urge all users to update immediately.”（我们强烈建议所有用户立即更新。）

漏洞是通过 TeamViewer 的漏洞赏金计划报告的。The CyberSec Guru 的报道称报告时间是 12 月 4 日，报告人没有公开身份。

## 漏洞有多严重

评分向量是 `AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H`。拆开来读，意思是：

- 攻击经由网络发起，不需要碰到你的电脑；
- 攻击者不需要任何账号权限，也不需要你点什么、确认什么；
- 一旦成功，对数据的保密性、完整性和设备可用性的影响都评为“高”。

远程控制软件本来就有操作整台电脑的权限，这类软件出这种级别的问题，后果会比普通应用更重。

目前的好消息是，公告称没有迹象表明漏洞被利用过，发布前它也不为外界所知。The CyberSec Guru 补充说，截至 12 月 7 日，它还没有进入美国 CISA 的“已知被利用漏洞”目录。具体是哪几个缺陷串成的漏洞链，TeamViewer 暂时没有公布，说会等用户有时间更新后再补充技术细节。

## 哪些产品受影响，修复版本是多少

公告列出的受影响产品是 TeamViewer Remote、TeamViewer Tensor 和 TeamViewer ONE；TeamViewer DEX、Frontline 和 Engage 不受影响。个人用户常用的几个客户端对应的修复版本如下：

| 平台 / 客户端 | 修复版本 |
| --- | --- |
| Windows、macOS、Linux：完整客户端、Host、QuickSupport、便携版 | 15.84.7 |
| Windows ARM 客户端 | 15.84.7 |
| Android QuickSupport | 15.84.325 |
| Android Host | 15.84.326 |
| iOS QuickSupport | 15.84.419 |
| Windows 7 / 8 专用的 15.64 版 | 15.64.12 |
| 旧版 14.7 | 14.7.48883 |

13.2 旧版按平台各有修复版本，Assist AR 等企业客户端也有单独的版本号，用到的话以公告原文为准。开发者在 App 里集成了 TeamViewer Android SDK 的，需要升级到 15.84.316 并重新发布应用。

## 服务器端先做了一层防护

在用户更新之前，TeamViewer 先在服务器上加了限制：没更新的设备只接受以前连过它的伙伴发起的连接，陌生设备要等它更新后才能连进来。

这层限制挡住的是陌生人，挡不住以前连过的账号。公告也明说，这不能代替安全更新。

## 现在该做什么

**先查版本。** 打开 TeamViewer，桌面版一般在“帮助”菜单的“关于”里能看到版本号，和上面的表对照。手机上可以在应用商店里看是否有更新。

更新，并打开自动更新。 这是公告给出的建议。安装包只从 TeamViewer 官网或正规应用商店下载，搜索结果和聊天群里转发的“补丁”不要装。

**暂时没法更新，就先停掉。** 公告的建议是：在更新之前，停止受影响设备上的 TeamViewer 程序和后台服务。很多人装 TeamViewer 是为了某次远程协助，用完就忘了，Host 版还会开机自启。早就不用的话，卸载更干脆。

别给陌生人远程权限。 这次漏洞和诈骗没有直接关系，但远程控制软件常被冒充客服的骗子利用。对方主动来电、要你装软件并报出 ID 和密码，基本可以直接挂断。前几天 [DoorDash 用户数据外泄](/news/doordash-ai-data-breach/)那篇里讲过，泄露的联系方式正是这类电话的来源。

家里有长辈的，帮他们也查一下。 远程帮父母看电脑的人不少，这类设备平时没人管，更容易停在旧版本上。

顺带一提：VPN 加密的是你和网络之间的流量，修补不了本地软件里的漏洞，打不打补丁和开不开 VPN 是两回事。上个月微软的 [Windows VPN 相关漏洞补丁](/news/patch-tuesday-vpn-nov-2026/)也是同样的道理，系统和常用软件及时更新，这一步省不了。

:::note
截至公告发布时，TeamViewer 尚未公开漏洞的技术细节，也没有发现被利用的迹象。后续如有更新，以 TeamViewer 安全公告页为准。
:::
