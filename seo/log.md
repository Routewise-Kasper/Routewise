# 发布记录与周报

## 2026-12-19 · 每日发布（技巧）
- 发布：chrome-secure-dns（技巧 / nettips，中英各 1 篇）
  - zh：/tips/chrome-secure-dns/ 《Chrome“使用安全 DNS”要不要开？各选项说明》，目标关键词“Chrome 安全 DNS”“使用安全 DNS 要不要开”
  - en：/en/tips/chrome-secure-dns/ “Chrome's Use Secure DNS Setting: Should It Be On or Off?”，目标关键词 “Chrome secure DNS”、“should I use secure DNS in Chrome”
- 轮换依据：上一晚发的是资讯（abbott-exact-sciences-data-breach），无资讯顺延记录，今晚按轮换发技巧；下一晚发资讯
- 选题依据：backlog 中文“Chrome 安全 DNS 设置”。中文结果以 V2EX 讨论帖为主，英文结果多为 ghacks、pureinfotech 等开关教程，只讲在哪里开关，缺少“自动模式和自定义模式的区别→退回机制→和系统 DNS、私人 DNS、过滤服务、VPN 的关系→按情况取舍”的说明。与 backlog 中“DoH 和 DoT 区别”（指南）区分：本篇只讲 Chrome 这个设置，不展开协议对比。承接 private-dns-ad-blocking-apps、public-dns-servers、dns-leak。文中事实出自 WebFetch 读到正文的来源：Chrome 帮助页（加密查找过程、自动模式出错退回明文、自定义不退回且报找不到服务器 IP、安卓路径、受管理设备或家长控制时不可用）；Chromium 博客 2020-05-19（Chrome 83、ChromeOS/Windows/macOS、匹配当前服务商、退回同一服务商普通 DNS、Windows 家长控制和企业策略时停用、保留服务商附加功能）、2020-09-02（Chrome 85 安卓、同样适用于已设的私人 DNS、受管理环境停用）、2019-10（无强制更换 DNS 服务商计划）；Chromium 开发者文档（自定义可填多个模板空格分隔）；AdGuard DNS 已知问题页（Chrome 用自己的 DNS 时面板看不到请求、关闭后改用系统 DNS）；Microsoft Learn DnsOverHttpsMode（off/automatic/secure 三档）。电脑版路径和 chrome://settings/security 出自 ghacks 2021-10 教程。“指定服务商后浏览器查询不走 VPN 给的 DNS”为上述“Chrome 用自己的 DNS”的直接推论，文中建议用 DNS 泄漏测试自行确认。iOS 版帮助页内容未读到，文中未写 iPhone 步骤；中文界面里除“使用安全 DNS”“隐私和安全”“安全”外的选项名称未核实，按描述写，未加引号
- 配图：lib-20261216-04.jpg（雾中群岛由青色光线悬索桥相连，远处一岛暖灯），已登记；图库剩 12 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报；删去一句引出下文的空转句；加粗 0、破折号 0、无“最”等绝对化用语。英文破折号 0（仅 sources 标题）、无 not X but Y、“never”小标题改写，无 best/guaranteed；标题 56 字符，description 初稿 162 字符改为 156。中文约 1820 字，英文约 990 词
- 未涉及 Hi快，无 /go/ 链接；站内链接 private-dns-ad-blocking-apps、dns-leak、public-dns-servers、ad-blocker-site-not-working（中英均可达）
- 站点维护：发布前 main 构建正常（36+36 篇）；发布后 37+37 篇，hreflang 正常（zh-CN / en / x-default）。推送仍提示仓库已迁移到 Routewise-Kasper/Routewise，推送成功
- backlog：移出已发 1 条，新增 2 条（家长控制 DNS 过滤 zh；Firefox DNS over HTTPS settings en）
- 用量：WebSearch 5 次，WebFetch 9 次（含 Google Workspace 知识库重定向未跟进 1 次）

## 2026-12-18 · 每日发布（资讯）
- 发布：abbott-exact-sciences-data-breach（资讯 / security，中英各 1 篇）
  - zh：/news/abbott-exact-sciences-data-breach/ 《雅培数据泄露：癌症诊断业务开始通知受影响者》，目标关键词“雅培 数据泄露”“Exact Sciences 数据泄露”
  - en：/en/news/abbott-exact-sciences-data-breach/ “Abbott Data Breach: Cancer Diagnostics Unit Begins Notifications”，目标关键词 “Abbott data breach”、“Exact Sciences data breach notification”
- 轮换依据：上一晚发的是指南（public-dns-servers），无资讯顺延记录，今晚按轮换发资讯；下一晚发技巧
- 核实：WebSearch standard 两次只返回标题，改 extended；读 SecurityWeek 首页拿到 12-16/17 新闻列表。BleepingComputer 司法部 NemesIIS 一文 WebFetch 报 server_error，重试被拒，未用；CSA 12-17 简报 client_error。雅培事件 WebFetch 读到 SecurityWeek（12-17 5:54 ET，Eduard Kovacs）正文和加州总检察长公开的 Exact Sciences 通知信模板（PDF），文中事实均出自这两份：6-19 前后入侵、7-08 发现、7-15 ShinyHunters 认领（标明为团伙说法、未核实）、7-16 首次披露、8 月初雅培称电话钓鱼且无加密勒索软件（标明为雅培说法）、HIBP 近 1100 万邮箱、11-23 审查完成、12-11 开始通知、德州约 130 万人；14,458,982 人来自 BreachTally/AcidPeak/Breach Census，SecurityWeek 称无法核实，文中单独说明且标题未用该数字；数据类型、Kroll 24 个月免费监控、通知信建议均出自通知信模板（未写客服电话）。ABC6 报道因网址过长被代理拒绝，未用。未对任何当事方下结论
- 选题依据：48 小时内、当事公司已正式通知、涉及消费者医疗和社保号数据，可直接给出处理步骤。站内无重复关键词，承接 nestle-data-breach-december-2026、data-breach-what-to-do。其他候选（司法部经 NemesIIS 被入侵、Redis 开发系统被入侵、美国保险公司攻击潮、Trend Micro）偏企业向，留作线索
- 配图：lib-20261216-03.jpg（微微开启的同心齿轮金库门），已登记；图库剩 13 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报（两处冒号引列表已改为句号）；删去一处“没有…而是”句式；加粗 0、破折号 0；description 88 字。英文破折号 0（仅 sources 标题）、删去一处 “X, not Y” 收尾、无 never/best 等绝对化用语；标题 64 字符，description 初稿 162 字符改为 156。中文约 1280 字，英文约 770 词
- 未涉及 Hi快，无 /go/ 链接；站内链接 nestle-data-breach-december-2026、data-breach-what-to-do、remote-access-safety（中英均可达）
- 站点维护：发布前 main 构建正常（35+35 篇）；发布后 36+36 篇，hreflang 正常（zh-CN / en / x-default）
- backlog：新增 2 条（医疗信息泄露怎么办 zh；what is vishing en）
- 用量：WebSearch 5 次，WebFetch 8 次（含失败 3 次、被拒 1 次）

## 2026-12-17 · 每日发布（指南）
- 发布：public-dns-servers（指南 / howto，中英各 1 篇）
  - zh：/guides/public-dns-servers/ 《公共 DNS 怎么选？常见地址的区别和更换方法》，目标关键词“公共DNS推荐”“公共 DNS 怎么选”“223.5.5.5 1.1.1.1 区别”
  - en：/en/guides/public-dns-servers/ “Public DNS Servers Compared: How to Choose and Switch”，目标关键词 “public DNS server comparison”、“1.1.1.1 vs 8.8.8.8 vs 9.9.9.9”、“how to change DNS server”
- 轮换依据：上一晚发的是资讯（apple-security-updates-december-2026），无资讯顺延记录，今晚按轮换发指南；下一晚发资讯
- 选题依据：backlog 中文“公共 DNS 怎么选”。中文结果以 V2EX 讨论帖、CSDN/博客园地址合集为主，英文结果多为 “best DNS servers” 清单文，普遍只列地址和测速，缺少“解析器原理→CDN/ECS 距离→日志→过滤→主备搭配→各设备更换与回退”的完整说明。承接 dns-leak、private-dns-ad-blocking-apps。文中事实出自 WebFetch 读到正文的官方文档：Cloudflare IP 地址页（含家庭版 1.1.1.2/1.1.1.3）与隐私页（不存来源 IP、25 小时删除、不出售、四大审计，页面未提 ECS，文中未写 Cloudflare 的 ECS 做法）；Cloudflare 博客（DoT 主机名，沿用 private-dns 一文来源）；Google Get Started（地址、改前记录原设置、仅建议熟悉系统者修改、各系统步骤、浏览器测试法、回退、运营商可能写死 DNS、VPN 可能覆盖私人 DNS）、Privacy（临时日志 24–48 小时、永久日志抽样去 IP）、FAQ（ECS、CDN 按解析器位置分配、混用取最弱一档、DNSSEC）；Quad9 Services（四组地址、ECS 版本）与 FAQs（NXDOMAIN + AUTHORITY: 0 为拦截）；阿里公共 DNS 接入说明（地址、DoH/DoT、明文应答可能被篡改、ECS 掩码与隐私）；腾讯云 Public DNS 免费版说明（地址、doh.pub/dot.pub、20 QPS、不承诺 SLA、安卓 DoT 不支持拦截规则）。Windows 11 设置路径、新版 macOS 路径为通用系统操作说明。Cloudflare 比利时停服线索（CyberInsider 12-10）未读原文，未写入
- 配图：lib-20261209-07.jpg（半展开的玻璃折叠地图，中间一枚暖色定位光点），已登记；图库剩 14 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报，破折号 0、加粗 0、提示性冒号 0；“哪个 DNS 最快”“测速第一”改为“测速排行”“测速排名靠前”，“最好”改为“建议”，剩余“最近/最弱”为引述谷歌 FAQ 的客观描述；description 初稿 116 字超限，改为 87 字。英文破折号 0（仅 sources 标题）、无 not X but Y、去掉 3 处 actually、1 处 never、1 处 best；标题 53 字符，description 157 字符。中文正文约 3640 字，英文约 2190 词（不含表格）
- 未涉及 Hi快，无 /go/ 链接；站内链接 what-can-vpn-see、vpn-latency、private-dns-ad-blocking-apps、dns-leak、smart-vs-global-mode（中英均可达）
- 站点维护：发布前 main 构建正常（34+34 篇）；发布后 35+35 篇，hreflang 正常（zh-CN / en / x-default）。git push 提示仓库已迁移到 Routewise-Kasper/Routewise（大小写变化），推送成功
- backlog：移出已发 1 条，新增 2 条（DoH 和 DoT 区别 zh；router won't change DNS en）
- 用量：WebSearch 6 次，WebFetch 14 次（含 Google 两页权限请求超时失败 2 次，重新搜索后读取成功）

## 2026-12-16 · 每日发布（资讯）
- 发布：apple-security-updates-december-2026（资讯 / security，中英各 1 篇）
  - zh：/news/apple-security-updates-december-2026/ 《苹果 12 月安全更新：iOS 27.3 修复数百个漏洞》，目标关键词“苹果 安全更新 12 月”“iOS 27.3 更新”
  - en：/en/news/apple-security-updates-december-2026/ “Apple's December Updates: iOS 27.3 Fixes Hundreds of Flaws”，目标关键词 “Apple security updates December 2026”、“iOS 27.3 security”
- 轮换依据：上一晚发的是技巧（private-dns-ad-blocking-apps），无资讯顺延记录，今晚按轮换发资讯；下一晚发指南
- 核实：WebSearch standard 两次只返回标题，改 extended；读 SecurityWeek 和 Security Affairs 首页找到 12-14/15 的新闻。苹果更新 WebFetch 读到 SecurityWeek（12-15 7:28 ET，Eduard Kovacs）和 SANS ISC 日记（12-15，Johannes Ullrich）正文，文中事实均出自这两篇：10 份公告、347 / 331 两种计数（分别注明出处并在 FAQ 解释口径）、CVE-2026-125350（libxslt，谷歌 11-09 修复 Chrome 时称已被利用，未见针对苹果用户的利用证据）、各平台版本号、macOS 323 个 CVE、OpenSSH 仅 Golden Gate 修复、CUPS 三版均修、20 个 root 提权、9 个绕过 Gatekeeper、iOS 159 个中 16 个独有、visionOS 117 个、Xcode 3 个；“hotd0g”沙盒逃逸按 SANS 原话写为未定论。发布日期按 SecurityWeek“周一发布”写作美国时间 12-14。设置路径和“关闭远程登录”为一般操作建议。未对任何当事方下结论
- 选题依据：48 小时内、厂商正式发布、读者可直接操作。站内无重复关键词，承接 patch-tuesday-december-2026。其他候选（Woolworths 网络攻击、Deloitte 工资数据泄露、五家欧洲航空公司泄露）未写，留作后续线索
- 配图：lib-20261209-01.jpg（悬浮玻璃沙漏流下发光像素），已登记；图库剩 7 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报；“最受关注”改为“唯一有在野利用记录”，加粗 0、破折号 0。英文破折号 0（仅 sources 标题）、无 not X but Y、无绝对化用语；标题初稿 67 字符超限，改为 59 字符；description 156 字符。中文约 1290 字，英文约 760 词
- 未涉及 Hi快，无 /go/ 链接；站内链接 patch-tuesday-december-2026、remote-access-safety、public-wifi-safety（中英均可达）
- 站点维护：发布前 main 构建正常（33+33 篇）；发布后 34+34 篇，hreflang 正常
- backlog：新增 2 条（Mac 远程登录 SSH 关闭 zh；what is a sandbox escape en）
- 用量：WebSearch 4 次，WebFetch 5 次

## 2026-12-15 · 每日发布（技巧）
- 发布：private-dns-ad-blocking-apps（技巧 / nettips，中英各 1 篇）
  - zh：/tips/private-dns-ad-blocking-apps/ 《私人 DNS 去广告后 App 打不开？排查与放行方法》，目标关键词“私人 DNS 去广告 App 打不开”“私人 DNS 放行”
  - en：/en/tips/private-dns-ad-blocking-apps/ “Private DNS Ad Blocking Breaking an App? How to Fix It”，目标关键词 “private DNS ad blocking breaking apps”、“NextDNS allowlist app not working”
- 轮换依据：上一晚发的是资讯（ryanair-apexx-data-breach），无资讯顺延记录，今晚按轮换发技巧；下一晚发资讯
- 选题依据：backlog 中文“私人 DNS 广告过滤 App 打不开”。英文结果以 NextDNS 社区求助帖为主（多个“allowlist not working”“app doesn't work while NextDNS is enabled”帖子），中文结果多为 Private DNS 设置教程，缺少“确认原因→查日志找第三方域名→放行→放行后仍不行”的完整说明。承接 ad-blocker-site-not-working（浏览器层）。文中事实出自六处（WebFetch 读到正文）：Android 帮助（私人 DNS 菜单路径、三个选项、建议保持开启、只保护 DNS 查询和应答）；Cloudflare 博客（Android 9 引入、DoT、须填主机名、1dot1dot1dot1.cloudflare-dns.com、域名仍可能被看到）；AdGuard DNS 知识库概览（查询日志、安全设置含新注册域名 30 天）、用户规则（添加规则步骤）、已知问题（Chrome 安全 DNS 绕过系统 DNS）；NextDNS 社区帖（红条表示拦截、主域名已解析而第三方域名被拦、逐个放行、放行列表变长削弱过滤），社区说法均注明“社区回答”，未当作官方说明。“开关飞行模式或重启”为一般操作建议
- 配图：lib-20261129-03.jpg（俯视夜间城市立交，一条暖色路线被标亮），已登记；图库剩 8 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报；初稿列表中 4 处加粗已去掉，加粗 0，“最省事”改为“先做对照测试”，无“最”字。英文破折号 0（仅 sources 标题）、无 not X but Y；2 处 never 改为 don't；标题初稿 71 字符超限，改为 54 字符；description 158 字符。中文约 1900 字，英文约 1080 词
- 未涉及 Hi快，无 /go/ 链接；站内链接 ad-blocker-site-not-working、dns-leak、what-can-vpn-see（中英均可达）
- 站点维护：发布前 main 构建正常（32+32 篇）；发布后 33+33 篇，hreflang 正常
- backlog：移出已发 1 条，新增 2 条（Chrome 安全 DNS zh；iPhone Limit IP Address Tracking en）
- 用量：WebSearch 6 次，WebFetch 7 次

## 2026-12-14 · 每日发布（资讯）
- 发布：ryanair-apexx-data-breach（资讯 / security，中英各 1 篇）
  - zh：/news/ryanair-apexx-data-breach/ 《瑞安航空数据泄露：50 万乘客信息经支付商 APEXX 外泄》，目标关键词“瑞安航空 数据泄露”“Ryanair 信息泄露”
  - en：/en/news/ryanair-apexx-data-breach/ “Ryanair Data Breach: 500,000 Passengers Hit via APEXX”，目标关键词 “Ryanair data breach”、“APEXX breach”
- 轮换依据：上一晚发的是指南（data-breach-what-to-do），无资讯顺延记录，今晚按轮换发资讯；下一晚发技巧
- 核实：WebSearch standard 找到 The Hacker News 12-07 周报（超出 48 小时），extended 找到 12-12 周报和 12-13 CSA 简报作线索。候选 Cloudflare 1.1.1.1 退出比利时（CyberInsider 12-10）超出 48 小时，未写资讯，转入 backlog。瑞安航空事件 12-11 确认，WebFetch 读到 BleepingComputer（12-11 15:16，Lawrence Abrams）和 Security Affairs（12-11 23:08 UTC，Pierluigi Paganini）全文，文中事实均出自这两篇：约 50 万乘客、12-03 前后 APEXX 数据库被访问、姓名/联系方式/订座号外泄、支付信息称未受影响、暂停 APEXX 收款、受影响订单锁定在线改名改期改航线（行李和选座仍可在线）、向爱尔兰数据保护委员会报告（BleepingComputer 说法，Security Affairs 只写“数据保护机构”，文中注明出处）、瑞安航空和 APEXX 声明原话。Security Affairs 关联文章标题提到 Wizz Air 和 Jet2，搜索未能核实与 APEXX 的关系，未写入。“管理预订只需姓名和订座号”作为一般背景以审慎措辞写出，注明瑞安航空未解释限制原因。未对任何当事方下结论
- 选题依据：48 小时内、当事公司已正式确认；涉及普通乘客，可直接给出防诈骗做法。站内无重复关键词，承接 nestle-data-breach-december-2026 和 data-breach-what-to-do
- 配图：lib-20261129-06.jpg（漂浮的玻璃护照与登机牌），已登记；图库剩 9 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报；删去一处“不在…而在”句式和一句引列表的空转句；加粗 0、破折号 0。英文破折号 0（仅 sources 标题）、无 not X but Y；“never”只出现在瑞安航空声明原话的引语里；description 159 字符。中文约 1150 字，英文约 700 词
- 未涉及 Hi快，无 /go/ 链接；站内链接 nestle-data-breach-december-2026、data-breach-what-to-do、public-wifi-safety（tips 版块，中英均可达）
- 站点维护：发布前 main 构建正常（31+31 篇）；发布后 32+32 篇，hreflang 正常
- backlog：新增 2 条（公共 DNS 怎么选 zh；airline booking reference phishing en）
- 用量：WebSearch 5 次，WebFetch 4 次

## 2026-12-13 · 每日发布（指南）
- 发布：data-breach-what-to-do（指南 / privacy，中英各 1 篇）
  - zh：/guides/data-breach-what-to-do/ 《个人信息泄露了怎么办？按泄露类型逐项处理》，目标关键词“个人信息泄露了怎么办”“数据泄露后怎么办”
  - en：/en/guides/data-breach-what-to-do/ “What to Do After a Data Breach: Steps by Type of Data Exposed”，目标关键词 “what to do after a data breach”、“data breach what to do”
- 轮换依据：上一晚发的是资讯（nestle-data-breach-december-2026），无资讯顺延记录，今晚按轮换发指南；下一晚发资讯
- 选题依据：backlog 英文 “data breach what to do”，合并中文“身份证号泄露怎么办”的部分内容（身份证号一节）。英文结果多为 FTC/州政府说明页和 Norton、Experian、Tom's Guide 等清单式文章，中文结果多为企业应对指南和泛泛的清单，缺少“按泄露的信息类型分别处理”的完整说明。承接本月雀巢、DoorDash、富士康三篇泄露资讯。文中事实出自五处（WebFetch 读到正文）：北卡州信息技术部 2026-06-09 指南（改密码+MFA、锁卡、警惕假装帮忙处理泄露的联系、信用冻结免费且三家在线办理并保存 PIN、IdentityTheft.gov、儿童信用记录与冻结）；FTC《Data Breaches: What to know, What to do》（2016，按 SSN/登录信息/银行卡分别处理、annualcreditreport.com、冻结或欺诈警报、提早报税）；加州总检察长消费者说明（2014 年页面，只用同密码账号一起改、密保问题、密码管理器、信用监测不提醒已有卡盗刷、借记卡报告越晚损失可能越大，未用其中的电话号码和具体金额/天数）；网信办发布的《个人信息保护法》第四十五、四十七、五十七、六十五条；新华网 2022-07-21“一证通查 2.0”报道（文中注明入口和覆盖范围以官方最新说明为准）。法律内容注明“一般介绍，不构成法律意见，以当地法规为准”
- 配图：lib-20261209-02.jpg（俯视巨大指纹化作发光等高线地形），已登记；图库剩 10 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报（4 处冒号引列表已改为句号或完整句）；加粗从 4 处减到 0（误解一节改为 ### 问句小标题），删去 3 处“最”。英文破折号 0（仅 sources 标题）、无 not X but Y、无 never/best 等绝对化用语，“strongest protections”改为“a key protection”；description 157 字符。中文正文约 3990 字，英文约 2180 词（含表格）
- 未涉及 Hi快，无 /go/ 链接；站内链接 nestle-data-breach-december-2026、doordash-ai-data-breach、foxconn-data-breach-whitearmor、remote-access-safety、what-can-vpn-see（中英均可达）
- 站点维护：发布前 main 构建正常（30+30 篇）；中文 sources 标题含冒号导致 YAML 报错，已加引号修复；发布后 31+31 篇，hreflang 正常
- backlog：移出已发 1 条（en data breach what to do），新增 2 条（密码管理器 zh；how to freeze your credit en）
- 用量：WebSearch 5 次，WebFetch 4 次

## 2026-12-12 · 每日发布（资讯）
- 发布：nestle-data-breach-december-2026（资讯 / security，中英各 1 篇）
  - zh：/news/nestle-data-breach-december-2026/ 《雀巢确认数据泄露：员工和消费者信息被访问》，目标关键词“雀巢 数据泄露”“雀巢 黑客”
  - en：/en/news/nestle-data-breach-december-2026/ “Nestlé Data Breach: Employee and Consumer Data Accessed”，目标关键词 “Nestlé data breach”、“Nestlé ransom Emperador”
- 轮换依据：上一晚发的是技巧（ad-blocker-site-not-working），无资讯顺延记录，今晚按轮换发资讯；下一晚发指南
- 核实：WebSearch standard 只返回标题，改 extended 找到 12-10/11 的新闻汇总，再搜到雀巢事件多家报道。WebFetch 读到 The Record（12-10，Daryna Antoniuk）和 Bitdefender Hot for Security（12-11，Filip Truță）全文，文中事实均出自这两篇：12-07 初步承认、12-10 确认三类数据被访问、声明原话、已通知主管部门与受影响个人；Emperador（51 GB、约 36 万文件、8000 万美元、12-26 期限）与 The Cabal（Entra ID 98.7 万多条）的声称均标明未经核实，两家报道细节有出入处分别注明出处；彭博社信息注明“Bitdefender 援引”。The Record 首次读取因权限请求超时失败 1 次，重新搜索后读取成功。未对任何当事方下结论
- 选题依据：48 小时内、当事公司已正式确认；涉及消费者数据，可直接给出防诈骗做法。站内无重复关键词，承接 doordash-ai-data-breach（The Cabal 也声称对其负责）
- 配图：lib-20261209-04.jpg（发光玻璃信封飞过夜色海面），已登记；图库剩 11 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报；“相邻句结构同款”两处已改句式，“最先出现”改为“紧跟着出现”；加粗 0。英文破折号 0（仅 sources 标题）、无 not X but Y、无 never/best 等绝对化用语；description 160 字符。中文约 1470 字，英文约 685 词
- 未涉及 Hi快，无 /go/ 链接；站内链接 doordash-ai-data-breach、foxconn-data-breach-whitearmor、remote-access-safety（中英均可达）
- 站点维护：发布前 main 构建正常（29+29 篇）；发布后 30+30 篇，hreflang 正常
- backlog：新增 2 条（数据泄露后冒充赔偿诈骗 zh；Microsoft Entra ID breach what it means en）
- 用量：WebSearch 3 次，WebFetch 3 次（含权限超时失败 1 次）

## 2026-12-11 · 每日发布（技巧）
- 发布：ad-blocker-site-not-working（技巧 / nettips，中英各 1 篇）
  - zh：/tips/ad-blocker-site-not-working/ 《广告拦截导致网页打不开？单独放行一个网站的方法》，目标关键词“广告拦截 网页打不开”“广告拦截 白名单”
  - en：/en/tips/ad-blocker-site-not-working/ “Ad Blocker Breaking a Website? How to Allowlist One Site”，目标关键词 “ad blocker breaking website”、“how to allowlist a site in ad blocker”
- 轮换依据：上一晚发的是资讯（patch-tuesday-december-2026），无资讯顺延记录，今晚按轮换发技巧；下一晚发资讯
- 选题依据：backlog 中文“广告拦截插件 网页打不开 白名单”。英文结果多为 hongkiat、adblock-tester 等泛泛的白名单教程和 Mozilla 论坛求助帖，中文结果以 AdGuard 自家页面为主，缺少“先判断原因、再按工具放行、讲清放行代价”的完整说明。文中步骤均出自五处（WebFetch 读到正文）：uBlock Origin Lite 官方 FAQ（换过滤模式、停用其他扩展、MV3 规则转换限制、不建议多拦截器并用）；UW-Madison 知识库（uBO/uBOL 按网站关闭过滤的操作，2026-07-17 更新）；AdGuard Windows 支持页（过滤器/用户规则/跟踪保护逐项排查）；Mozilla 支持页（增强型跟踪保护按网站关闭）；1Blocker 帮助页（Safari iOS/Mac 按网站关闭内容拦截器）。与 cloudflare-verify-human-loop 区分：那篇讲 Cloudflare 挑战页，本篇讲拦截器误伤，已互链；未写任何绕过反拦截检测的方法
- 配图：lib-20261204-06.jpg（线框集装箱码头，一个集装箱标成暖橙色），已登记；图库剩 12 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报（“最快的办法是对照：”“适合想找出具体原因的人：”两处冒号引列表已改；“问题在于”段首零回指已改）；加粗从 10 处减到 0（工具名改为 ### 小标题）。英文破折号 0（仅 sources 标题和 Wisconsin–Madison 专名的连接号）、无 not X but Y、去掉 2 处 never；description 156 字符。中文约 2000 字，英文约 1120 词
- 未涉及 Hi快，无 /go/ 链接；站内链接 dns-leak、cloudflare-verify-human-loop、smart-vs-global-mode（中英均可达）
- 站点维护：发布前 main 构建正常（28+28 篇）；发布后 29+29 篇，hreflang 正常
- backlog：移出已发 1 条，新增 2 条（私人 DNS 去广告导致 App 打不开 zh；uBlock Origin Lite filtering modes en）
- 用量：WebSearch 5 次，WebFetch 5 次（Mozilla report-breakage 页返回人机验证页 1 次，改读同站另一篇成功）

## 2026-12-10 · 每日发布（资讯）
- 发布：patch-tuesday-december-2026（资讯 / security，中英各 1 篇）
  - zh：/news/patch-tuesday-december-2026/ 《微软 12 月补丁星期二：修复 1300 多个漏洞》，目标关键词“微软 12 月补丁”“补丁星期二 12 月”
  - en：/en/news/patch-tuesday-december-2026/ “December 2026 Patch Tuesday: 1,300+ Fixes, Exchange Still Open”，目标关键词 “December 2026 Patch Tuesday”、“Exchange zero-day CVE-2026-145693”
- 轮换依据：上一晚发的是指南（remote-access-safety），无资讯顺延记录，今晚按轮换发资讯；下一晚发技巧
- 核实：WebSearch extended 找到 12-08 微软例行更新的多家报道。WebFetch 读到 SecurityWeek（12-08，Eduard Kovacs）和 Ivanti 官方博客（12-08 更新）全文，文中事实均出自这两篇：各产品漏洞数、严重/重要分级、两个已公开漏洞（讲述人、Entra Connect）、Exchange CVE-2026-145693 未修复及缓解措施、Azure API Management 已修复且被利用、Chrome 158。两家总数不同（1329 / 1326），文中按出处分别写明并在 FAQ 解释口径。BleepingComputer（报 1541 个、四个零日）WebFetch 两次 SERVER_ERROR，其数字未使用；Azure 补丁时间两家说法不一（mid-November / 12-03），文中只写“例行更新之前已发布”
- 选题依据：48 小时内、厂商官方发布；站内已有 11 月补丁（VPN 组件）资讯，本篇关键词为 12 月整体更新与 Exchange 零日，不重复。正文给出个人用户三步操作和管理员优先顺序
- 配图：lib-20261209-05.jpg（冰封湖面冰裂纹透出青光），已登记；图库剩 13 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报（两处冒号引列表已改为句号）；加粗 0，无“最”字。英文破折号 0（仅 sources 标题）、无 not X but Y、无绝对化用语；description 149 字符。中文约 1470 字，英文约 740 词
- 未涉及 Hi快，无 /go/ 链接；站内链接 teamviewer-critical-flaw-tv-2026-1017、remote-access-safety、patch-tuesday-vpn-nov-2026（中英均可达）
- 站点维护：发布前 main 构建正常（27+27 篇）；发布后 28+28 篇，hreflang 正常
- backlog：新增 2 条（Windows 更新失败排查 zh；Windows 锁屏安全设置 en）
- 用量：WebSearch 2 次，WebFetch 4 次（含 BleepingComputer 失败 1 次、重试被拒 1 次）

## 2026-12-09 · 每日发布（指南）
- 发布：remote-access-safety（指南 / privacy，中英各 1 篇）
  - zh：/guides/remote-access-safety/ 《远程控制软件怎么设置才安全？防骗与补救指南》，目标关键词“远程控制软件 安全设置”“远程控制 诈骗”
  - en：/en/guides/remote-access-safety/ “Remote Access Software Safety: Settings, Scams and Recovery”，目标关键词 “remote access scam what to do”、“gave scammer remote access to computer”
- 轮换依据：上一晚发的是资讯（teamviewer-critical-flaw-tv-2026-1017），无资讯顺延记录，今晚按轮换发指南；下一晚发资讯
- 选题依据：合并 backlog 中文“远程控制软件安全设置”和英文“remote access scam what to do”两条（同一主题）；英文结果有 Aura、hacked.com、TalkTalk、维多利亚州警方等多家“被远程控制后怎么办”页面和 Microsoft Q&A 求助帖，中文结果多为各远控厂商自家设置页和对比帖，缺少从原理讲到补救的完整说明。承接 TeamViewer 漏洞资讯。文中事实出自三处（WebFetch 读到全文）：TeamViewer 中文社区“固定密码的风险和无人值守访问安全替代方案”（固定密码三点风险、轻松访问、连接双因素认证）；Victoria Police “Remote access scams”（诈骗套路与补救步骤）；Microsoft 支持页 “Protect yourself from tech support scams”（微软不主动来电、提示不含电话、不要求加密货币/礼品卡、已被骗后的处理）。其他远控软件只写“有类似思路的选项，以设置页为准”，未点名评价任何厂商；报警渠道写“以当地公安机关说明为准”
- 配图：lib-20261129-01.jpg（深海光缆上流动的数据包），已登记；图库剩 6 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq 误报（两处冒号引列表已改为句号），加粗从 18 处减到 0，删去 2 处“最”（“最高的 10 分”改“满分 10 分”），结尾三连改为一句。英文破折号 0、无 not X but Y；转述微软原文的 never 改为 don't/won't，结尾三连排比删掉。中文约 3350 字，英文约 1950 词
- 未涉及 Hi快，无 /go/ 链接；站内链接 teamviewer、patch-tuesday、doordash、foxconn、public-wifi-safety（中英均可达）
- 站点维护：发布前 main 构建正常（26+26 篇）；发布后 27+27 篇，hreflang 正常。public-wifi-safety 在 tips 版块，初稿误写为 /guides/，构建后检查发现已改正
- backlog：移出已发 2 条，新增 2 条（屏幕共享退款诈骗 zh；TeamViewer 连接双因素认证 en）
- 用量：WebSearch 3 次，WebFetch 3 次

## 2026-12-08 · 每日发布（资讯）
- 发布：teamviewer-critical-flaw-tv-2026-1017（资讯 / security，中英各 1 篇）
  - zh：/news/teamviewer-critical-flaw-tv-2026-1017/ 《TeamViewer 高危漏洞：哪些版本要马上更新》，目标关键词“TeamViewer 漏洞”“TeamViewer 更新”
  - en：/en/news/teamviewer-critical-flaw-tv-2026-1017/ “TeamViewer Critical Vulnerability: Which Versions to Update Now”，目标关键词 “TeamViewer vulnerability”、“CVE-2026-125690”
- 轮换依据：上一晚发的是技巧（cloudflare-verify-human-loop），无资讯顺延记录，今晚按轮换发资讯；下一晚发指南
- 核实：WebSearch standard 返回的候选（Woolworths 1400 万用户泄露）发布于 12-04，超出 48 小时，未用；改 extended 找到 TeamViewer 12-07 公告。WebFetch 读到 TeamViewer 官方安全公告 TV-2026-1017 全文（12-07）和 The CyberSec Guru（12-07）全文，文中事实均出自这两篇：CVSS 10.0 及向量、受影响/不受影响产品、各平台修复版本、服务器端临时措施、公告建议、未发现被利用。报告日期 12-04 和“未进 CISA KEV 目录”只出自 The CyberSec Guru，文中注明出处。Neowin WebFetch 报 client_error，未使用
- 选题依据：48 小时内、厂商已正式公告；个人用户常装 TeamViewer 帮家人远程看电脑，修复版本号和“暂时停用”的建议可直接照做。站内无重复关键词
- 配图：lib-20261204-02.jpg（极光雪原通信塔与信号波纹），已登记；图库剩 6 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报；加粗从 5 处减到 2 处，删去 4 处“最”字（“最高分”为 CVSS 事实保留）；“帮助→关于”路径加“一般”。英文破折号 0、无 not X but Y、无绝对化用语；description 压到 158 字符。中文约 1500 字，英文约 745 词
- 未涉及 Hi快，无 /go/ 链接
- 站点维护：发布前 main 构建正常（25+25 篇）；英文 sources 标题含冒号导致 YAML 报错，已加引号修复；发布后 26+26 篇，hreflang 正常
- backlog：新增 2 条（远程控制软件安全设置 zh；remote access scam en）
- 用量：WebSearch 4 次，WebFetch 4 次

## 2026-12-07 · 每日发布（技巧）+ 月度全站体检
- 发布：cloudflare-verify-human-loop（技巧 / nettips，中英各 1 篇）
  - zh：/tips/cloudflare-verify-human-loop/ 《Cloudflare 人机验证一直循环？开 VPN 时这样排查》，目标关键词“Cloudflare 人机验证 一直循环”“开 VPN 人机验证”
  - en：/en/tips/cloudflare-verify-human-loop/ “Cloudflare "Verify You Are Human" Loop on a VPN: How to Fix It”，目标关键词 “Cloudflare verify you are human loop”、“Cloudflare challenge VPN”
- 轮换依据：上一晚发的是资讯（doordash-ai-data-breach），无资讯顺延记录，今晚按轮换发技巧；下一晚发资讯
- 选题依据：backlog 英文“Verify You Are Human loop on a VPN”；英文结果有 Mozilla 支持论坛多条求助帖、Alphr 等排错页，中文结果有 Cloudflare 社区“驗證頁面無限循環”帖和多篇繁中排错文，但前排多为指纹浏览器、代理厂商的“绕过”类文章，缺少面向普通用户的正规排查。文中原因与建议均出自 Cloudflare 开发者文档两篇排错页（WebFetch 读到全文，已列入 sources）；明确不讲绕过，网站规则拦截时建议带 Ray ID 联系网站。与 chatgpt-vpn-errors 区分：那篇讲 OpenAI 的异常活动报错，本篇讲 Cloudflare 挑战页，已互相内链
- 配图：lib-20261204-07.jpg（深蓝烟雾中一排拨动开关，中间一个亮起暖光），已登记；图库剩 8 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报；删去一句无依据的“很多人遇到的就是这种情况”，“多半不在你这边”改为“可能”；英文破折号 0、去掉 never、无 not X but Y、无绝对化用语；英文 description 压到 154 字符。中文约 1650 字，英文约 940 词
- Hi快 相关只用 facts.md：约 18 个国家/地区、绿点标可用线路、按延迟和带宽自动匹配、默认智能模式可切全局、绑定邮箱 2 小时试用、价格以官网为准；affiliate: true
- 月度全站体检（本月第一个周一）：构建产物 64 个 HTML、sitemap 62 条 URL、robots 正常；全站 JSON-LD 均可解析（Article/BreadcrumbList/FAQPage）；hreflang 双向互指全部正确；站内链接全部可达。仅 /en/guides/china-travel-internet/ 与 /guides/free-vs-paid-vpn/ 是单语言文章，没有 hreflang 标签（属构建脚本行为，按规定不改 build.mjs，供运营参考）
- 修订旧文 3 个主题（加 updated: 2026-12-07）：
  - how-to-choose-vpn（中英）：结尾“我们自己在用的 / What we use”有编造使用经历之嫌，改为中性的“关于 Hi快VPN”；英文小标题去掉 not X but Y 句式；客服一节的“退款规则”改为“账单和账号规则”（facts.md 禁止提退款政策，避免与产品推荐相邻产生歧义）；隐私政策一节补链 no-logs-vpn-meaning、what-can-vpn-see
  - dns-leak（中英）：原来只有 1 条站内链接，补充“智能模式下直连网站走本地 DNS 不一定是泄漏，可切全局对照”并链 smart-vs-global-mode，补链 what-can-vpn-see
  - smart-vs-global-mode（英）：原来只有 1 条站内链接，补链 chatgpt-vpn-errors、cloudflare-verify-human-loop（中文版 11-26 已修订，未动）
- 站点维护：发布前 main 构建正常（24+24 篇）；发布后 25+25 篇
- backlog：移出已发选题，新增 2 条（广告拦截导致网页打不开 zh；Cloudflare Ray ID en）
- 用量：WebSearch 3 次，WebFetch 2 次

## 2026-12-06 · 每日发布（资讯）
- 发布：doordash-ai-data-breach（资讯 / security，中英各 1 篇）
  - zh：/news/doordash-ai-data-breach/ 《DoorDash 确认遭 AI 工具入侵：用户联系信息外泄》，目标关键词“DoorDash 数据泄露”“AI 网络攻击”
  - en：/en/news/doordash-ai-data-breach/ “DoorDash Data Breach: Attackers Used AI Tools to Reach User Data”，目标关键词 “DoorDash data breach”、“AI-powered cyberattack”
- 轮换依据：上一晚发的是指南（no-logs-vpn-meaning），无资讯顺延记录，今晚按轮换发资讯；下一晚发技巧
- 核实：WebSearch standard 只返回旧聚合页，改 extended 找到候选（12-04 多家报道）。WebFetch 读到 Help Net Security（12-04，Sinisa Markovic）和 SecurityWeek（12-04，Ionut Arghire）全文，文中事实均出自这两篇：访问时间 10-22 至 11-25、四国用户、Wolt/Deliveroo 未受影响、未泄露项目、DoorDash 原话。受影响人数、攻击者、AI 具体手法均未公开，文中写明；欧盟委员会、意大利/瑞士预警、加拿大 NEXCOL 只按报道转述，注明彼此未被证实有关联。zerohour.day 报 client_error、BleepingComputer 报 SERVER_ERROR，未使用
- 选题依据：48 小时内、当事方已确认；公司官方把入侵手段写成“AI 工具”，与站内 AI/安全系列相关；正文给出防钓鱼的可操作步骤，并说明 VPN 对服务器端泄露无作用。站内无重复关键词（与 foxconn-data-breach-whitearmor 区分：不同事件、不同关键词）
- 配图：lib-20261204-03.jpg（电路迷宫中一条琥珀色细线穿出出口），已登记；图库剩 9 张未使用
- 去 AI 味：中文扫描“高”项仅剩 front matter faq/sources 误报（“具体可以这样做：”空转引导句已删），顿号罗列压缩 3 处，加粗从 6 处减到 2 处，删去两处“最”；删掉一句无来源的“过去很少见”判断。英文正文破折号 0、无 not X but Y、去掉 never，无绝对化用语；中文约 1300 字，英文约 740 词
- 未涉及 Hi快，无 /go/ 链接
- 站点维护：发布前 main 构建正常（23+23 篇）；发布后 24+24 篇，站内链接均可达，hreflang 正常
- backlog：新增 2 条（冒充客服钓鱼短信识别 zh；AI-powered cyberattacks for consumers en）
- 用量：WebSearch 3 次，WebFetch 4 次

## 2026-12-05 · 每日发布（指南）
- 发布：no-logs-vpn-meaning（指南 / privacy，中英各 1 篇）
  - zh：/guides/no-logs-vpn-meaning/ 《无日志 VPN 是什么意思？到底不记录哪些数据》，目标关键词“无日志 VPN 是什么意思”“VPN 连接日志”
  - en：/en/guides/no-logs-vpn-meaning/ “What Does No-Logs VPN Mean? What Providers Still Keep”，目标关键词 “no-logs VPN meaning”、“no-logs vs zero-logs”
- 轮换依据：上一晚发的是资讯（foxconn-data-breach-whitearmor），无资讯顺延记录，今晚按轮换发指南；下一晚发资讯
- 选题依据：backlog 中文“无日志是什么意思”；中文搜索结果被各家 VPN 的“无日志”功能页占满，缺少中立讲解；英文结果里 TechRadar、Tom's Guide 等有专门的 no-logs vs zero-logs 对比页，需求明确。与 what-can-vpn-see 区分：那篇讲服务商技术上能看到什么，本篇讲“无日志”承诺的范围（四类数据）、为什么要留记录、审计/内存服务器/透明度报告各能证明什么、政策措辞陷阱。概念参考 TechRadar “The difference between no-logs and zero-logs VPNs” 原文（WebFetch 读到全文），文中未引用具体数字，未点名评价任何厂商
- 配图：lib-20261204-01.jpg（冰晶多面体内封一粒暖色光点），已登记；图库剩 10 张未使用
- 去 AI 味：中文扫描“高”项仅剩 front matter faq 误报（提示性冒号、空转句引列表、相邻句同款已逐条改），加粗从 22 处减到 8 处，删去“最”字；英文破折号 0、无 not X but Y、无 best/never/most 等绝对化用语；英文 1800 词左右，中文约 3600 字
- Hi快 相关只用 facts.md：首次打开自动生成账号、无需注册即可购买、绑定邮箱后邮箱即账号并有 2 小时试用、默认智能模式国内直连、App 内在线客服、价格以官网为准；facts.md 无日志政策信息，文中未写 Hi快 记录或不记录什么；affiliate: true
- 站点维护：发布前 main 构建正常（22+22 篇）；发布后 23+23 篇，站内链接均可达，hreflang 正常。英文站无 free-vs-paid-vpn，英文版改链到 free-vpn-extension-ai-prompts
- backlog：移出已发选题，新增 2 条（VPN 审计报告怎么看 zh；RAM-only VPN servers en）
- 用量：WebSearch 2 次，WebFetch 1 次

## 2026-12-04 · 每日发布（资讯）
- 发布：foxconn-data-breach-whitearmor（资讯 / security，中英各 1 篇）
  - zh：/news/foxconn-data-breach-whitearmor/ 《富士康确认服务器遭入侵：求职者信息可能外泄》，目标关键词“富士康数据泄露”“富士康 黑客”
  - en：/en/news/foxconn-data-breach-whitearmor/ “Foxconn Breach: What WhiteArmor Claims and What's Confirmed”，目标关键词 “Foxconn data breach”、“WhiteArmor ransomware”
- 轮换依据：上一晚发的是技巧（chatgpt-vpn-errors），今晚按轮换发资讯；下一晚发指南
- 核实：WebSearch standard 只返回标题，改 extended 找到候选；WebFetch 直接读到 Cyber Security News 12-03 原文全文（Guru Baran），文中事实全部出自该篇（其转引 India Today、Comparitech）。黑客声称的数据量均标明“富士康未核实”，12-19 公开期限写明是团伙单方面期限，未确认是否支付赎金；未对当事方下结论。cisoseries.com 周报 WebFetch 报 client_error，未使用
- 选题依据：48 小时内、富士康已确认；声称泄露的 20 万余条求职者记录含中国居民身份证号，对中文读者有直接影响；正文给出防诈骗的可操作步骤，并说明 VPN 对此类泄露无作用。站内无重复关键词
- 配图：lib-20261129-02.jpg（线框钥匙悬浮在门锁上方），已登记；图库剩 3 张未使用（01、03、06）
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报（两处“空转句引出列表”已改）；“最多”改写；英文破折号 0、无 not X but Y、无绝对化用语；英文标题压到 65 字符内
- 未涉及 Hi快，无 /go/ 链接
- 站点维护：发布前 main 构建正常（21+21 篇）；发布后 22+22 篇，站内链接均可达
- backlog：新增 2 条（身份证号泄露怎么办 zh；数据泄露后 48 小时 en）
- 用量：WebSearch 3 次，WebFetch 3 次

## 2026-12-03 · 每日发布（技巧）
- 发布：chatgpt-vpn-errors（技巧 / aitips，中英各 1 篇）
  - zh：/tips/chatgpt-vpn-errors/ 《开 VPN 用 ChatGPT 报错？异常活动提示怎么处理》，目标关键词“ChatGPT 异常活动”“开 VPN ChatGPT 报错”
  - en：/en/tips/chatgpt-vpn-errors/ “ChatGPT Not Working With a VPN? Fixing Unusual Activity Errors”，目标关键词 “ChatGPT unusual activity VPN”、“ChatGPT not working with VPN”
- 轮换依据：上一晚发的是资讯（google-search-ai-training-opt-out），且已补上顺延，今晚按轮换发技巧；下一晚发资讯
- 选题依据：英文搜索结果中 OpenAI 社区、Bitdefender 社区有大量“开 VPN 后提示 unusual activity / Something went wrong”的求助帖，WebNots、SlashGear、PCGuide 等有专门排错页；中文结果有掘金、V2EX 相关帖。站内无重复关键词。报错含义与官方建议均出自 OpenAI 帮助中心两篇文章（WebFetch 直接读到全文，已列入 sources）；文中写明 OpenAI 只在支持的地区提供服务，提醒遵守服务条款和当地法规，不涉及绕过地区限制
- 配图：lib-20261129-08.jpg（盾形光幕挡住像素风暴），已登记；图库剩 4 张未使用（01、02、03、06）
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报；删去“第一”类措辞；英文破折号 0，改掉一处 not X but Y 句式，无绝对化用语
- Hi快 相关只用 facts.md：约 18 个国家/地区、绿点标可用线路、按延迟和带宽自动匹配、默认智能模式可切全局、绑定邮箱 2 小时试用、价格以官网为准；affiliate: true
- 站点维护：发布前 main 构建正常（20+20 篇）；发布后 21+21 篇，站内链接和 hreflang 正常
- backlog：新增 2 条（AI 工具“所在地区不可用” zh；Cloudflare verify-human loop en）
- 用量：WebSearch 2 次，WebFetch 2 次

## 2026-12-02 · 每日发布（资讯，补上顺延）
- 发布：google-search-ai-training-opt-out（资讯 / ai，中英各 1 篇）
  - zh：/news/google-search-ai-training-opt-out/ 《Google 搜索记录可单独关闭 AI 训练：开关怎么用》，目标关键词“Google 搜索记录 AI 训练”“关闭 Google AI 训练”
  - en：/en/news/google-search-ai-training-opt-out/ “Google Lets You Opt Out of AI Training on Your Search History”，目标关键词 “Google search history AI training opt out”、“Search Services History”
- 轮换依据：上一晚记录“资讯顺延”，今晚优先补资讯，已补上；下一晚按轮换发技巧（资讯→指南→资讯→技巧，上一组指南 what-can-vpn-see 之后本应是资讯，今晚已发）
- 核实：Google 11-30 官方博客公告（48 小时内）。web-fetch 子代理读到 BleepingComputer（12-01，Mayank Parmar）与 MacRumors（11-30，Juli Clover）全文，文中事实均出自这两篇。直接读取 blog.google 与 therecord.media 报 PROVENANCE_REQUIRED（链接来自聚合页而非搜索结果，权限请求超时），usnews.com 报 client_error；聚合站 stateofsurveillance.org 提到的律所调查等内容未能在原始报道中核实，正文未写
- 选题依据：与站内 AI/隐私系列相关、对普通用户有可操作性（设置入口、人工审核与 AI 训练两个开关的区别）；站内无重复关键词
- 配图：lib-20261129-04.jpg（AI 芯片剖面），已登记；图库剩 4 张未使用
- 去 AI 味：中文扫描“高”项仅 front matter faq/sources 误报；“最好”改为“不宜/尽量”；英文破折号 0、去掉 never、无 not X but Y
- 未涉及 Hi快，无 /go/ 链接
- 站点维护：发布前 main 构建正常（19+19 篇）；发布后 20+20 篇，站内链接均可达
- 用量：WebSearch 4 次，web-fetch 6 次

## 2026-11-30 · 每日发布（指南，资讯再次顺延）
- 发布：what-can-vpn-see（指南 / privacy，中英各 1 篇）
  - zh：/guides/what-can-vpn-see/ 《VPN 能看到我的浏览记录吗？服务商能看到什么》，目标关键词“VPN 能看到浏览记录吗”“VPN 服务商能看到什么”
  - en：/en/guides/what-can-vpn-see/ “Can Your VPN See Your Browsing History? What Providers See”，目标关键词 “can VPN see browsing history”、“what can VPN providers see”
- 轮换依据：上一晚记录了“资讯顺延”，今晚优先补资讯；仍核实不了，顺延到轮换里资讯之后的指南。下一晚继续优先补资讯
- 资讯顺延原因：WebSearch（extended）有 48 小时内候选（如 this.weekinsecurity.com 11-29 周报），但本环境没有 WebFetch，代替的网页读取再次被权限拒绝，读不到任何原始报道正文，按规则不发。连续三晚如此，需要运营在定时任务环境里开通网页读取，否则资讯版块会一直顺延
- 选题依据：backlog 中文“VPN 隐私 — VPN 能看到我的哪些数据”；中英搜索结果里 Proton、Bitdefender、Windscribe、Check Point 等都有“VPN 能看到什么”专页（含多语言版本），需求明确；站内 how-vpn-works 只用一行表格带过，dns-leak 只讲 DNS，本篇讲服务商视角、日志类型和隐私政策检查清单，关键词不重叠
- 配图：lib-20261129-05.jpg（雾中雷达屏扫出信号点），已登记；图库剩 5 张未使用
- 去 AI 味：中文扫描“高”项仅剩 front matter faq 误报；顿号罗列压缩 5 处，加粗从 26 处减到约 10 处；删去“最”“保证”；英文已查破折号（0）、not X but Y、三连排比、绝对化用语（never/most 已改）
- Hi快 相关只用 facts.md：智能模式国内直连、首次打开自动生成账号、App 内在线客服、绑定邮箱 2 小时试用、价格以官网为准；facts.md 没有日志政策信息，文中未写 Hi快 记录或不记录什么
- 站点维护：发布前 main 构建正常（18+18 篇），无需修复；发布后 19+19 篇，站内链接全部可达
- backlog：移出已发选题，新增 2 条（无日志 VPN zh；ECH en）

## 2026-11-29 · 每日发布（技巧，资讯顺延）
- 发布：vpn-video-call-lag（技巧 / nettips，中英各 1 篇）
  - zh：/tips/vpn-video-call-lag/ 《开了 VPN 视频通话卡顿？9 个立刻能试的办法》，目标关键词“VPN 视频通话卡顿”“开 VPN 微信视频卡”
  - en：/en/tips/vpn-video-call-lag/ “Laggy Video Calls on a VPN: 9 Fixes to Try Right Now”，目标关键词 “VPN video call lag”、“Zoom lag VPN”
- 轮换依据：上一条发的是指南（vpn-latency），今晚应发资讯；资讯核实不了，顺延到下一类技巧。下一晚优先补资讯
- 资讯顺延原因：WebSearch（extended）找到 48 小时内的候选，如 TechRadar “Urban VPN under legal scrutiny over claims it harvested users' private AI prompts”，但本环境没有 WebFetch，代替的网页读取也被权限拒绝，读不到原文正文，无法核实诉讼方、时间和状态，按规则不发
- 选题依据：backlog 中英两边都有“VPN 视频通话卡顿”；搜索结果里 Zoom/Teams 社区、宽带论坛有大量“开 VPN（含 WARP）后视频会议不稳定”的求助帖，V2EX 也有相关讨论；站内 vpn-latency 讲原理，本篇只讲可操作的技巧，关键词区分开（latency/ping vs video call lag）
- 配图：lib-20261129-07.jpg（雨夜窗玻璃水珠映网络节点），已登记；图库剩 7 张未使用
- 去 AI 味：中文扫描唯一“高”项为 front matter faq 误报；删去“最”“保证”类措辞；英文已查破折号、not X but Y、三连排比、绝对化用语
- 站点维护：发布前 main 构建正常（17+17 篇），无需修复
- backlog：移出已发选题，新增 2 条（上行带宽 zh；Zoom unstable connection on VPN en）

## 2026-11-28 · 每日发布（指南）
- 发布：vpn-latency（指南 / basics，中英各 1 篇）
  - zh：/guides/vpn-latency/ 《VPN 延迟高怎么办？延迟、抖动和丢包讲清楚》，目标关键词“VPN 延迟高”“ping 值多少正常”
  - en：/en/guides/vpn-latency/ “VPN Latency Explained: Ping, Jitter, Packet Loss and Fixes”，目标关键词 “VPN latency”、“VPN ping”
- 轮换依据：首次按每日流程执行，上一条记录最后发的是资讯（patch-tuesday-vpn-nov-2026），按“资讯→指南→资讯→技巧”本次发指南；下次发资讯
- 选题依据：backlog 中英两边都有“VPN 延迟”；搜索结果里“降低 ping”“VPN ping 多少正常”“network jitter”类页面多，现有站内文章只在选购/排错里顺带提到延迟，没有专门讲延迟、抖动、丢包的区别和测法
- 配图：图库无未使用图片，用 tools/gen_image.py 生成 vpn-latency.jpg（wave / teal）并登记
- 去 AI 味：中文扫描除 front matter faq 误报外无“高”项；英文已查破折号、not X but Y、绝对化用语
- 跳过：本次未发资讯。原因：本环境 WebFetch 不可用、WebSearch 只返回标题，无法读到原始报道全文核实细节（如 11-27 有标题提到 1Password 相关事件，未能核实），按规则不发未核实新闻
- 备注：backlog 新增 2 条（游戏加速器 vs VPN；VPN 视频通话卡顿英文版）

## 2026-11-26 · 内容加深与技巧版块
- 新增技巧版块（tips：aitips / nettips / apps），首页、导航同步
- 新增 7 组：how-vpn-works、vpn-protocols、dns-leak（指南）；public-wifi-safety、ai-troubleshoot-prompts（技巧）；meta-gallery-fine-italy、patch-tuesday-vpn-nov-2026（资讯）
- 重写加深：how-to-choose-vpn、vpn-troubleshooting、smart-vs-global-mode（中文）
- 引入去 AI 味规范 seo/writing（chinese-de-ai-writing、blader/humanizer，均 MIT），全部中文稿过扫描并修订
- 替换 troubleshooting 配图（原图与 choose-vpn 过于相似）；建立 seo/images.md 图库与配图唯一性检查；新增 tools/gen_image.py 代码生图兜底

## 2026-11-26 · 改版与资讯版块上线
- 新设计：参考 aeye 模板的网格/像素风，主题色国际橙 #FF4F00，Geist 字体，像素转场、打字机、滚动渐显等微动效
- 新增资讯版块（中英各 5 篇）：microsoft-365-outage-nov-2026、free-vpn-extension-ai-prompts、ai-agents-screen-privacy、internet-disruptions-q3-2026、black-friday-vpn-deals-guide
- 10 张 Gemini 配图放入 public/images

## 2026-11-26 · 首批上线
- zh：how-to-choose-vpn、vpn-troubleshooting、smart-vs-global-mode、free-vs-paid-vpn
- en：how-to-choose-vpn、vpn-troubleshooting、smart-vs-global-mode、china-travel-internet
- 备注：首批为基础教程，建立站内链接结构；Search Console 接入后开始按真实搜索词选题
