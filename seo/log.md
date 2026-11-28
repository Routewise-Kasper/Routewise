# 发布记录与周报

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
