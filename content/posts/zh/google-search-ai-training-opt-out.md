---
title: Google 搜索记录可单独关闭 AI 训练：开关怎么用
description: Google 宣布用户可以保留搜索服务记录，同时不让以后的活动用于训练生成式 AI。新开关覆盖哪些服务、还有哪些没说清、普通用户现在能做什么，这里一次讲明白。
date: 2026-12-02
section: news
category: ai
key: google-search-ai-training-opt-out
image: /images/lib-20261129-04.jpg
sources:
  - title: BleepingComputer — Google lets users opt out of AI training on Search activity without disabling Search history
    url: https://www.bleepingcomputer.com/news/google/google-lets-users-opt-out-of-ai-training-on-search-activity-without-disabling-search-history/
  - title: MacRumors — Google Adding AI Training Opt-Out for Search History
    url: https://www.macrumors.com/2026/11/30/google-search-history-ai-opt-out/
faq:
  - q: 打开这个新开关后，以前的搜索记录也不会被用来训练 AI 吗？
    a: Google 的说法只针对“以后的活动”。已经保存的记录怎么处理，目前的报道里都没有提到，想彻底处理旧记录，可以在 Google 账号的活动记录里手动删除。
  - q: 我在设置页找不到这个选项，是不是地区不支持？
    a: 不一定。Google 表示这项设置会在未来几个月里陆续面向全球推出，所以暂时看不到很正常，可以过一段时间再去看。
  - q: 用 VPN 能防止 Google 拿搜索记录训练 AI 吗？
    a: 不能。只要你登录了 Google 账号，搜索记录就会跟账号绑定，换 IP 改变不了这一点，能起作用的是账号里的隐私设置。
---

Google 在 11 月 30 日的官方博客里宣布了一项新的隐私设置：用户可以继续开着“搜索服务记录”（Search Services History），同时选择不让自己**以后**在搜索类服务里的活动被拿去训练生成式 AI 模型。MacRumors 和 BleepingComputer 随后都做了报道。

在这之前，想不让搜索记录进 AI 训练，办法只有一个：把记录整个关掉。关掉以后，个性化推荐、历史回看这些功能也跟着没了。新开关把这两件事拆开了。

## 新开关管哪些服务

Google 公告里的原话是，用户可以“保留搜索服务记录开启，并选择不让以后在搜索服务中的活动”用于训练生成式 AI 模型，括号里举例点名的是 Google 搜索、地图和购物。

BleepingComputer 的报道把“搜索服务”列得更全，包括搜索、地图、购物、航班、酒店、翻译和新闻。问题在于，Google 的公告只举了前三个作例子，新开关是否对后面几项同样生效，两篇报道都没有逐项说明。在 Google 给出更细的说明之前，不宜默认它覆盖了全部七项服务。

设置入口在 Google 账号的搜索服务记录页面（myactivity.google.com/search-services/settings）。Google 表示这项设置会在“未来几个月”里逐步面向全球推出，所以现在打开页面看不到新选项，并不代表你的账号不支持。

## 这件事是怎么来的

据 MacRumors 报道，今年早些时候，Google 开始在搜索记录里保存用户与搜索服务互动时产生的媒体内容，包括图片、文件和音视频录音。这些内容的来源很杂：Google Lens 拍照搜索、语音搜索的录音、翻译里的口语练习、用户自己上传的文件，都可能被存进去。

Google 当时通过弹窗和邮件通知了用户。通知里写到，保存的媒体会被用来“开发和改进 Google 服务和技术，包括 AI 模型”。MacRumors 指出，这句关于 AI 的说明放在了邮件底部，不少人没有注意到，之后多家媒体做了报道。当时用户面对的选择只有两个：要么关掉保存，要么接受这些内容进入 AI 训练。

这次 Google 没有公开解释为什么调整。MacRumors 把它放在此前那轮批评的背景下报道。

## 还有一个容易混淆的开关

Google 账号里原本就有一项设置，用来决定保存在搜索服务记录里的图片、文件和录音录像能不能交给**人工审核员**查看，用于改进 AI 模型。BleepingComputer 举的例子是：审核员会检查 Lens 有没有认对物体，或者语音搜索有没有听懂录音。

要注意的是，关掉人工审核，并不等于关掉 AI 训练。按 BleepingComputer 引用的 Google 说法，即使关闭了人工审核，以后保存的媒体“仍可能被用于训练 Google 的生成式 AI 模型”。人工审核和 AI 训练是两个开关，管的是两件事。

## 普通用户现在可以做什么

如果你在用 Google 搜索、地图或 Lens，又不希望自己的活动进入 AI 训练，可以按下面的顺序处理：

1. 打开 Google 账号的搜索服务记录设置页，看看新的 AI 训练选项有没有出现。没出现就过几周再看，Google 说的是“未来几个月”内陆续推出。
2. 同一页面里检查人工审核那一项，按自己的意愿决定开还是关。记住它和 AI 训练是分开的。
3. 新开关只管以后的活动。对已经保存的记录不放心，可以在活动记录里手动删除。
4. 用 Lens 拍照、上传文件或语音搜索时，留意内容本身。证件、病历、合同这类照片，尽量别交给任何在线识图或搜索工具。

:::note
用 VPN 解决不了这个问题。登录 Google 账号后，搜索记录跟账号绑定，换一个 IP 地址不会改变 Google 能看到什么。VPN 能保护哪一段、保护不了哪一段，可以看 [VPN 能看到我的浏览记录吗](/guides/what-can-vpn-see/)。
:::

## 为什么值得关注

搜索记录里存的东西比很多人想的多。随着拍照搜索、语音搜索和 AI 回答变成日常用法，这份记录里会有越来越多的照片、录音和你问过的问题。这些数据能不能被拿去训练模型，这次之前只写在一封邮件的底部，很多用户没有注意到。

这次 Google 把开关单独拿出来，至少让“保留记录”和“同意训练”不再绑在一起。但覆盖范围还没说清，推出时间也拖到未来几个月。类似的问题在别的产品上同样存在，比如我们之前写过的 [免费 VPN 插件被指收集 AI 聊天记录](/news/free-vpn-extension-ai-prompts/)，以及 [Signal 和苹果收紧 AI 代理权限](/news/ai-agents-screen-privacy/)。在你常用的服务里，隔一段时间翻一次隐私设置，比等通知邮件更可靠。
