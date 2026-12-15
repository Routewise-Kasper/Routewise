---
title: 苹果 12 月安全更新：iOS 27.3 修复数百个漏洞
description: 苹果发布 iOS 27.3、macOS Golden Gate 27.3 等 10 份安全公告，修了 300 多个漏洞，其中一个曾在 Chrome 上被利用。这里说明修了什么、哪些设备要装、怎么检查更新。
date: 2026-12-16
section: news
category: security
key: apple-security-updates-december-2026
image: /images/lib-20261209-01.jpg
sources:
  - title: SecurityWeek — Vulnerability Exploited in Chrome Among 347 Fixed by Apple
    url: https://www.securityweek.com/vulnerability-exploited-in-chrome-among-347-fixed-by-apple/
  - title: SANS Internet Storm Center — Apple Patches December 2026
    url: https://isc.sans.edu/diary/rss/33626
faq:
  - q: 这次有没有漏洞已经被用来攻击 iPhone？
    a: 目前没有这方面的报道。苹果的公告没有把任何一个漏洞标为“已被利用”。被利用过的 libxslt 漏洞（CVE-2026-125350）是在 Chrome 上被发现的，SecurityWeek 没有找到它被用来攻击苹果用户的证据。
  - q: 为什么有的报道说 347 个，有的说 331 个？
    a: 统计口径不同。SecurityWeek 按 10 份公告去重后算出 347 个不同的漏洞，SANS 的统计是 331 个。同一个漏洞常常同时出现在 iOS、macOS、Safari 等多份公告里，去重方式一变，总数就会变。
  - q: 我的 Mac 还在用 Sequoia 或 Tahoe，装了更新就够了吗？
    a: 按 SecurityWeek 的报道，CUPS 打印系统的远程代码执行漏洞三个版本都修了，OpenSSH 那个只在 macOS Golden Gate 上修复。旧版本先装上 Sequoia 15.8.4 或 Tahoe 26.7.4；用不到远程登录的话，在“系统设置 → 通用 → 共享”里保持关闭。
---

苹果在美国时间 12 月 14 日一次发布了 10 份安全公告，覆盖 iPhone、iPad、Mac、Apple Watch、Apple TV、Vision Pro，以及 Safari 和 Xcode。SecurityWeek 统计，这批更新修复了 347 个不同的漏洞，其中一个此前已经在 Chrome 上被用于攻击。

苹果自己的公告没有把任何一个漏洞标为“已被利用”。对普通用户来说，这是一次该尽快装、但用不着慌的例行更新。

## 这次发布了哪些版本

SANS 互联网风暴中心（Internet Storm Center）列出了这批更新的版本号：

| 平台 | 版本 |
| --- | --- |
| iPhone / iPad | iOS 27.3、iPadOS 27.3；另有 iOS 26.7.4、iPadOS 26.7.4 |
| Mac | macOS Golden Gate 27.3、macOS Tahoe 26.7.4、macOS Sequoia 15.8.4 |
| 其他设备 | watchOS 27.3、tvOS 27.3、visionOS 27.3 |
| 应用 | Safari 27.3、Xcode 27.3 |

漏洞总数各家说法不一样。SANS 的 Johannes Ullrich 统计为 331 个，SecurityWeek 的 Eduard Kovacs 按去重后的 CVE 算出 347 个。原因是同一个漏洞往往同时出现在好几份公告里，比如一个 WebKit 漏洞会同时列在 iOS、macOS 和 Safari 名下。

## 被 Chrome 用户遇到过的那个漏洞

这批里唯一有在野利用记录的是 CVE-2026-125350，它出在 libxslt 里。libxslt 是 GNOME 项目的一个开源库，用来转换 XML 文档，浏览器和很多系统组件都会用到。

谷歌在 11 月 9 日给 Chrome 修了这个漏洞，当时就说已经知道它在外面被利用。苹果这次在 iOS、iPadOS、macOS Golden Gate、visionOS 和 Safari 27.3 里补上了同一个库的问题。SecurityWeek 写明，没有找到它被用来攻击苹果用户的证据。

一个开源库的漏洞，会同时出现在 Chrome 和苹果系统里，因为两边用的是同一份底层代码。浏览器厂商修了，不代表系统里的那一份也修了，各家要分别发布更新。

## Mac 用户值得留意的几处

按 SecurityWeek 的统计，macOS Golden Gate、Sequoia 和 Tahoe 三个版本加起来修了 323 个 CVE。其中两个比较严重的问题可能导致远程代码执行：

- OpenSSH 的漏洞，只在 macOS Golden Gate 上修复；
- CUPS 打印系统的漏洞，三个 macOS 版本都已修复。

其余大部分漏洞需要先在电脑上运行恶意应用才能利用。这里面有 20 个可能让攻击者拿到 root 权限，有 9 个可能让恶意内容绕过 Gatekeeper。Gatekeeper 是 macOS 检查下载应用来源的机制，被绕过的话，系统对来路不明的程序就少了一道提醒。

Xcode 修了 3 个漏洞。其中一个会在开发者克隆恶意代码仓库时被利用，让攻击者远程执行代码。写代码的人，克隆来源不明的仓库前要多看一眼。

## iPhone、iPad 和其他设备

iOS 和 iPadOS 一共列了 159 个 CVE，但 SecurityWeek 指出，只有 16 个是这两个系统独有的，其余都和 macOS 等平台共用。visionOS 修了 117 个，只有 1 个是头显独有的。tvOS、watchOS 和 Safari 的漏洞，全部也在至少一个其他产品里修过。

还有一件事没有定论。SANS 的文章提到，更新发布前几天公开了一个名为“hotd0g”的 iOS 沙盒逃逸问题，Ullrich 认为这次更新“看起来没有修复”它；但他也写道，本次更新里还有几个其他沙盒逃逸修复，其中一个有可能就是它。苹果没有就此单独说明，后续以苹果的公告为准。

## 现在该怎么做

1. iPhone 和 iPad：打开“设置 → 通用 → 软件更新”，安装 iOS 27.3 或 iPadOS 27.3。还停在 26 系列的设备，看看是否收到 26.7.4。
2. Mac：打开“系统设置 → 通用 → 软件更新”。用 Sequoia 或 Tahoe 的，至少装上 15.8.4 或 26.7.4。
3. 用不到远程登录（SSH）的 Mac，在“系统设置 → 通用 → 共享”里把“远程登录”保持关闭。OpenSSH 那个漏洞旧版本没有修，这样做能减少暴露面。
4. 在 Mac 或 Windows 上用 Chrome 的，打开 Chrome 菜单里的“帮助 → 关于 Google Chrome”，确认已经更新并重启过浏览器。libxslt 的修复谷歌在 11 月就已发布。
5. Apple Watch、Apple TV 和 Vision Pro 一般会跟着自动更新，可以到各自的设置里确认一下。

上周微软的例行更新也修了 1300 多个漏洞，用 Windows 电脑的可以参考 [微软 12 月补丁星期二](/news/patch-tuesday-december-2026/) 一起处理。系统更新之外，远程控制软件和公共网络也是常见的风险入口，可以看 [远程协助软件怎么用才安全](/guides/remote-access-safety/) 和 [公共 Wi‑Fi 安全使用技巧](/tips/public-wifi-safety/)。
