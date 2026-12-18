# 配图库

所有配图放在 `public/images/`，16:9，抽象、科技感，整体偏冷色，可以有少量暖色点缀，和页面放在一起要和谐。

规则：
- 每个主题（key）用一张独有的图，中英文同主题共用一张。构建脚本会检查，不同主题共用同一张图会直接报错。
- 新文章优先从下表“未使用”的图里挑最贴合的；挑完把这一行的“使用者”改成文章的 key。
- 没有未使用的图时，用 `python3 tools/gen_image.py public/images/<文件名>.jpg --style <nodes|flow|rings|wave|bars> --seed <文章 key> --tint <blue|teal|violet|amber>` 生成一张，并在下表登记，画面描述前写“（代码生成）”。
- 替换配图时必须用新文件名，不要覆盖旧文件，否则浏览器和 CDN 缓存会继续显示旧图。
- 每周的生图任务会往这里补充新的未使用图片。

| 文件 | 画面 | 使用者 |
| --- | --- | --- |
| ai-agents-privacy.jpg | 手机上方悬浮的扫描光圈，像机械眼 | ai-agents-screen-privacy |
| ai-troubleshoot-prompts.jpg | （代码生成）紫色调光流在中心汇聚 | ai-troubleshoot-prompts |
| black-friday-deals.jpg | 线框价签与玻璃卡片在暗处翻落 | black-friday-vpn-deals-guide |
| china-travel.jpg | 夜间飞机舷窗俯瞰城市灯光网格与连接弧线 | china-travel-internet |
| choose-vpn.jpg | 光点沿多条发光路径汇聚成一条亮线，低机位 | how-to-choose-vpn |
| dns-leak.jpg | 玻璃管裂缝渗出一线光，光点洒落 | dns-leak |
| free-vs-paid.jpg | 由粒子组成的半透明锁，右侧消散成尘埃 | free-vs-paid-vpn |
| how-vpn-works.jpg | 同心光环构成的隧道，光点在其中穿行 | how-vpn-works |
| internet-disruptions.jpg | 点阵世界地图，部分区域熄灭、连线断裂 | internet-disruptions-q3-2026 |
| meta-gallery-fine.jpg | 玻璃方块内的照片缩略图被橙色激光扫描 | meta-gallery-fine-italy |
| microsoft-365-outage.jpg | 倾斜的邮件图标墙，一片片熄灭成噪点 | microsoft-365-outage-nov-2026 |
| patch-tuesday-vpn.jpg | 电路板裂纹上覆盖盾形光斑 | patch-tuesday-vpn-nov-2026 |
| public-wifi.jpg | 深夜机场候机厅，虚化光斑与淡淡 Wi‑Fi 弧线 | public-wifi-safety |
| smart-vs-global.jpg | 光束射入棱镜节点，分成两道，下方线框网格 | smart-vs-global-mode |
| troubleshooting-fiber.jpg | 一束发光光纤中间断裂，断口有暖色火花 | vpn-troubleshooting |
| vpn-extension-ai-prompts.jpg | 模糊的聊天气泡从浏览器窗口涌出，汇入一束光 | free-vpn-extension-ai-prompts |
| vpn-latency.jpg | （代码生成）青色点线波面在暗处起伏 | vpn-latency |
| vpn-protocols.jpg | 三条质感不同的光轨延伸向消失点 | vpn-protocols |
| lib-20261129-01.jpg | 深海暗蓝里，一串发光数据包沿海底光缆缓缓流动 | remote-access-safety |
| lib-20261129-02.jpg | 线框钥匙悬浮在一排抽象门锁上方，投下冷光 | foxconn-data-breach-whitearmor |
| lib-20261129-03.jpg | 俯视夜间城市立交，车流光轨化作数据流，一条暖色路线被标亮 | private-dns-ad-blocking-apps |
| lib-20261129-04.jpg | 半透明 AI 芯片剖面，内部神经网络像星座一样闪烁（紫蓝） | google-search-ai-training-opt-out |
| lib-20261129-05.jpg | 雾中雷达屏，扫描光束扫出几个暖橙色信号点 | what-can-vpn-see |
| lib-20261129-06.jpg | 漂浮的玻璃护照与登机牌，背后是夜色中的航线弧线 | ryanair-apexx-data-breach |
| lib-20261129-07.jpg | 雨夜窗玻璃上的水珠，每颗映出一个发光网络节点 | vpn-video-call-lag |
| lib-20261129-08.jpg | 盾形光幕挡住像素风暴，冲击处有暖色火花 | chatgpt-vpn-errors |
| lib-20261204-01.jpg | 暗处悬浮的冰晶状多面体，内核封着一粒暖橙色光点 | no-logs-vpn-meaning |
| lib-20261204-02.jpg | 极光下的雪原，一排通信塔剪影向远处延伸，塔间有淡青色信号波纹 | teamviewer-critical-flaw-tv-2026-1017 |
| lib-20261204-03.jpg | 俯视的电路迷宫，一条琥珀色细线穿出出口 | doordash-ai-data-breach |
| lib-20261204-04.jpg | 半透明玻璃卡片叠成阶梯，顶端一枚发光的金色圆盘（紫蓝） | 未使用 |
| lib-20261204-05.jpg | 微距蓝紫晶体表面，神经元般的分形枝状纹路与零星暖色火花 | 未使用 |
| lib-20261204-06.jpg | 线框化的夜间集装箱码头俯视，发光方块成排，一个集装箱被标成暖橙色 | ad-blocker-site-not-working |
| lib-20261204-07.jpg | 深蓝烟雾中一排拨动开关，只有中间一个亮起暖光 | cloudflare-verify-human-loop |
| lib-20261204-08.jpg | 月夜雨后的山谷公路蜿蜒远去，路面反光，远处一盏孤灯 | 未使用 |
| lib-20261209-01.jpg | 暗处悬浮的玻璃沙漏，流下的不是沙而是发光像素，夹着几粒暖橙色 | apple-security-updates-december-2026 |
| lib-20261209-02.jpg | 俯视的巨大指纹，纹路化作发光的等高线地形，中心一点暖光 | data-breach-what-to-do |
| lib-20261209-03.jpg | 机房通道里，水晶般的植物从服务器机柜中长出，枝条像神经网络（紫蓝，点缀暖色小花） | 未使用 |
| lib-20261209-04.jpg | 一群发光玻璃信封排队飞过夜色海面，领头的一封是暖橙色 | nestle-data-breach-december-2026 |
| lib-20261209-05.jpg | 俯视冰封湖面，冰裂纹从下方透出青光，交汇处渗出一点暖橙 | patch-tuesday-december-2026 |
| lib-20261209-06.jpg | 雪夜山谷中的弧形高架桥，长曝光下列车化作冷白光带，夹一道暖色 | 未使用 |
| lib-20261209-07.jpg | 半展开的玻璃折叠地图，折痕发出青色光线，中间一枚暖色定位光点 | public-dns-servers |
| lib-20261209-08.jpg | 悬浮的玻璃麦克风，四周一圈圈青紫色声波光环向外扩散 | 未使用 |
| lib-20261216-01.jpg | 悬浮的烟色玻璃棋盘，透明棋子从内部发出冷光，只有一枚兵是暖琥珀色 | 未使用 |
| lib-20261216-02.jpg | 深海中一群蓝紫玻璃质感的发光水母，触须化作相连的数据细丝，一只小水母呈暖橙色 | 未使用 |
| lib-20261216-03.jpg | 正面视角的巨大圆形金库门，由同心齿轮构成，微微开启，门缝透出冷蓝光与一线暖光 | abbott-exact-sciences-data-breach |
| lib-20261216-04.jpg | 蓝调时刻航拍雾中群岛，小岛之间由青色光线悬索桥相连成网，远处一岛亮着暖灯 | chrome-secure-dns |
| lib-20261216-05.jpg | 暴风雨夜悬崖上的灯塔，青色光束扫过雨幕碎成光粒，灯室透出暖光 | 未使用 |
| lib-20261216-06.jpg | 暗色反光台面上的磨砂玻璃礼盒，盖子微启溢出蓝紫光，外缠一道暖金色光带 | 未使用 |
| lib-20261216-07.jpg | 幽暗的图书馆长廊，玻璃书页悬空翻飞并化作蓝紫光粒向上汇聚，前景一本书发暖光 | 未使用 |
| lib-20261216-08.jpg | 近地轨道俯瞰夜半球地球，卫星的青色轨道线交织成网，前景一颗卫星亮着暖橙灯 | 未使用 |
