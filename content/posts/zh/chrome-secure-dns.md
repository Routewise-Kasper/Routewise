---
title: Chrome“使用安全 DNS”要不要开？各选项说明
description: Chrome 设置里的“使用安全 DNS”到底做了什么，自动和自定义两种用法差在哪，和系统 DNS、私人 DNS、DNS 过滤怎么配合，什么情况保持默认、什么情况该改或关掉。
date: 2026-12-19
section: tips
category: nettips
sources:
  - title: Chrome 帮助 — Manage Chrome safety and security
    url: https://support.google.com/chrome/answer/10468685?hl=en
  - title: Chromium 博客 — A safer and more private browsing experience with Secure DNS（2020-05-19）
    url: https://blog.chromium.org/2020/05/a-safer-and-more-private-browsing-DoH.html
  - title: Chromium 博客 — Secure DNS 支持安卓版（2020-09-02）
    url: https://blog.chromium.org/2020/09/a-safer-and-more-private-browsing.html
  - title: Chromium 博客 — Addressing some misconceptions about our plans for improving the security of DNS（2019-10）
    url: https://blog.chromium.org/2019/10/addressing-some-misconceptions-about.html?hl=zh_TW
  - title: Chromium 开发者文档 — DNS over HTTPS
    url: https://www.chromium.org/developers/dns-over-https
  - title: AdGuard DNS 知识库 — 已知问题
    url: https://adguard-dns.io/kb/zh-CN/private-dns/solving-problems/known-issues/
  - title: Microsoft Learn — DnsOverHttpsMode 策略
    url: https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/dnsoverhttpsmode
key: chrome-secure-dns
image: /images/lib-20261216-04.jpg
faq:
  - q: Chrome 的“使用安全 DNS”会把我的 DNS 换成谷歌的吗？
    a: 默认不会。默认用法是沿用你当前的 DNS 服务商，只有这家服务商在 Chrome 的支持名单里时，才改走它的加密通道。Chromium 博客也写明没有强制用户更换 DNS 服务商的计划。只有你手动选了别的服务商，查询才会发给那一家。
  - q: 开了安全 DNS 以后有的网站打不开怎么办？
    a: 如果你选的是自定义服务商，Chrome 不会退回普通 DNS，服务商出问题时页面会报找不到服务器 IP 地址。先检查填的地址有没有写错，或者改回默认的“当前服务提供商”，再不行就暂时关掉这个开关。
  - q: 为什么“使用安全 DNS”是灰色的，改不了？
    a: 谷歌帮助页说明，设备受组织管理或开启了家长控制时，无法使用 Chrome 的安全 DNS 功能。公司或学校的电脑，这项设置通常由管理员通过策略决定。
---

打开 Chrome 的设置，在“隐私和安全”下面能看到一个“使用安全 DNS”的开关，很多人的电脑上它默认就是开着的。它管的是浏览器查网址对应 IP 的那一步，平时感觉不到，可一旦你自己设过 DNS、装了 DNS 过滤或者开着 VPN，它就可能让结果和你预想的不一样。

下面把这个开关的几种状态讲清楚，再按常见情况说该怎么设。

## 这个开关管的是哪一步

访问网站前，浏览器要先问 DNS 服务器“这个域名的 IP 是多少”。传统 DNS 查询是明文的，同一网络里的人和运营商都能看到你查了哪些域名，也有被篡改的可能。

Chrome 的安全 DNS 用的是 DNS over HTTPS，把这些查询放进加密连接里发出去。谷歌帮助页的说法是，开启后 Chrome 会在查找网站 IP 地址的过程中加密你的信息。

按 Chromium 博客的记录，电脑版从 Chrome 83（2020 年 5 月）开始逐步推出，安卓版从 Chrome 85（2020 年 9 月）开始支持。

要注意它只管 Chrome 自己。系统里其他 App 的 DNS 查询不受影响，加密的也只是“查地址”这一步，网站看到的 IP、你和网站之间的内容都和它无关。

## 两种用法：沿用当前服务商，或者指定一家

默认是沿用你当前的服务提供商。Chrome 内置了一份支持加密 DNS 的服务商名单，会拿你系统里设的 DNS 去对照，对上了就改走这家的加密地址，对不上就照旧用普通 DNS。查询失败时，它会退回这家服务商的普通 DNS，所以基本不会因此打不开网页。Chromium 博客专门解释过，这样做是为了保留服务商的附加功能，比如家庭过滤。安卓版还会把你设好的私人 DNS 一并考虑进去。

另一类是自己指定：从下拉列表里选一家常见服务商，或者选“自定义”填一个 DoH 地址。这时 Chrome 不再退回明文查询。谷歌帮助页提醒，服务商出问题时，页面会报找不到服务器的 IP 地址，需要检查设置或者关掉安全 DNS。Chromium 开发者文档提到，自定义栏可以填多个地址，用空格隔开，其中一个出故障时还有别的可用。

企业管理员看到的是同一套逻辑。微软 Edge 的 DnsOverHttpsMode 策略把它分成三档：off 关闭，automatic 先走加密、出错时退回明文，secure 只走加密、出错就解析失败。

## 在哪里改

电脑版：在地址栏输入 chrome://settings/security 直接跳到“安全”页，或者按“设置 → 隐私和安全 → 安全”进入，往下翻到“高级”里的“使用安全 DNS”。

安卓版：点右上角三个点，进入“设置 → 隐私和安全”，在“安全”下面点“使用安全 DNS”，可以开关，也可以选服务商。

如果开关是灰色的，多半是设备受管理。谷歌帮助页写明，设备受组织管理或开启了家长控制时无法使用这项功能，Chromium 博客也提到 Windows 家长控制开着时会停用它。

## 按情况决定开还是关

### 没折腾过 DNS 的普通用户

保持默认就行。默认模式不换服务商，失败了会退回，基本不会添麻烦。2019 年的 Chromium 博客也写过，谷歌没有强制用户更换 DNS 服务商的计划。

### 系统里设了带过滤的 DNS

用 AdGuard DNS、NextDNS 这类过滤服务时，如果发现手机或电脑上的 App 广告被拦了，Chrome 里的广告却照样出现，或者过滤服务的日志里看不到 Chrome 的请求，就要查这个开关。AdGuard 的已知问题页写到，Chrome 用自己的 DNS 时，面板上不会出现来自它的请求，建议关掉“使用安全 DNS”，让浏览器改用系统设置的 DNS。

如果开关开着但选的是默认模式，而你的过滤服务恰好在 Chrome 的名单里，过滤会照常生效。被绕开的通常是你在 Chrome 里手动指定了另一家的情况。反过来，App 里打不开、Chrome 里能打开的现象也是这么来的，排查办法见[私人 DNS 去广告后 App 打不开](/tips/private-dns-ad-blocking-apps/)。

### 开着 VPN

在 Chrome 里指定了某家服务商以后，浏览器的 DNS 查询会直接发给那一家，不再用 VPN 或系统给的 DNS。查询本身是加密的，但如果你开 VPN 时希望所有 DNS 都交给 VPN 处理，就会出现例外。想确认实际走向，开着 VPN 做一次 DNS 泄漏测试，方法见[DNS 泄漏是什么](/guides/dns-leak/)。一般情况下，保持默认模式，或者让系统和浏览器用同一家，结果更好预测。

### 想让浏览器固定用某家公共 DNS

可以在列表里选，或者自定义填地址。选之前可以先看看各家在日志、过滤和就近解析上的区别，参考[公共 DNS 怎么选](/guides/public-dns-servers/)。记住指定之后没有退回机制，那家服务出故障时网页会直接打不开。

### 公司或学校的电脑

开关通常由管理员控制，自己改不了，也不建议绕开。有访问问题找 IT 部门。

## 改完怎么确认

改完设置后，重新打开一个之前常去的网站，看能否正常加载。用了过滤服务的，打开它的查询日志，刷新几个网页，看有没有出现来自这台设备的新请求。想知道浏览器实际在用哪家解析器，可以做一次 DNS 泄漏测试，看结果里的服务器归属。

如果某个网站只在 Chrome 里打不开，换个浏览器正常，除了这个开关，也可以顺手排除一下扩展的影响，思路见[广告拦截导致网页打不开](/tips/ad-blocker-site-not-working/)。
