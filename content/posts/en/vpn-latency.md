---
title: "VPN Latency Explained: Ping, Jitter, Packet Loss and Fixes"
description: Why a VPN adds latency, how ping, jitter and packet loss differ from bandwidth, what numbers are normal, and practical steps to test and lower VPN latency.
date: 2026-11-28
section: guides
category: basics
key: vpn-latency
image: /images/vpn-latency.jpg
affiliate: true
faq:
  - q: What is a normal VPN ping?
    a: It depends on what you're doing. Browsing and streaming usually feel fine at one or two hundred milliseconds. Video calls work better under about 150 ms with little variation, and competitive games want it as low as possible. Consistency across repeated tests matters more than a single good reading.
  - q: Does a VPN always increase latency?
    a: In most cases it adds some, because traffic detours through the VPN server. How much depends on the server's location, route quality and load. Occasionally a different route lowers latency, but that isn't the norm.
  - q: Does the closest server always have the lowest latency?
    a: Not necessarily. Network paths don't follow geography, and a nearby server can be slower if traffic is routed the long way or the server is busy. Go by measured latency.
---

Pages load, videos play, but the moment you join a video call the other person's voice breaks up and the picture freezes. A speed test shows plenty of download speed, so what's wrong?

The cause is usually latency, jitter or packet loss. These behave differently from download speed and need their own fixes. This guide explains each one, why a VPN raises latency, and how to measure it and bring it down.

## What latency is

Latency is the time a packet takes to travel from your device to a destination and back, measured in milliseconds (ms). The "ping" figure in speed tests and VPN apps is this round-trip time.

Think of a letter that needs a signed receipt. Bandwidth is the size of the mail truck. Latency is how many days pass between posting the letter and getting the receipt back. A bigger truck doesn't help if the route is long or the sorting office has a queue.

A round trip adds up from a few parts:

**Propagation.** The time the signal spends in the fiber. Light covers roughly 200 km per millisecond in fiber, so a route across an ocean costs tens of milliseconds on distance alone. Nothing removes this.

**Queuing.** Time spent waiting inside routers and switches. The busier the network, the longer the wait. When latency climbs in the evening, this is usually the part that grew.

**Processing.** Every device on the way reads the header and forwards the packet. VPN encryption and decryption also fall here, and on modern hardware they add very little.

So two connections at 100 ms can have different causes. If distance is the reason, only a closer exit helps. If congestion is the reason, a different time of day or a less loaded server may fix it.

## Jitter, packet loss and bandwidth

One latency number doesn't tell the whole story. Here are the four measurements side by side.

| Metric | What it measures | What it affects most | When it's high |
| --- | --- | --- | --- |
| Latency | Round-trip time of a packet | Calls, games, how fast a page starts loading | Echo-like delay, inputs feel sluggish |
| Jitter | How much latency varies | Video calls, voice, live streams | Audio cuts out, video stutters then recovers |
| Packet loss | Share of packets that don't arrive | Almost all real-time apps | Garbled video, dropped words, stalled pages |
| Bandwidth | How much data moves per second | Downloads, HD video | Slow downloads, lower video quality |

Jitter often gets overlooked. A server that holds steady at 120 ms can give smoother calls than one that averages 80 ms but swings between 40 and 200. Call apps keep a small buffer to absorb variation, and when swings exceed it, you hear gaps.

Packet loss hurts more than the percentage suggests. Web pages and downloads use TCP, which resends lost packets and slows the whole connection when losses pile up. Video calls usually skip the missing data instead, so you see a smeared frame or miss half a sentence.

## Why a VPN adds latency

Without a VPN, your traffic goes from your home along whatever path your ISP picks. With one, it goes from your device to the VPN server and then to the website. That extra stop usually makes the trip longer.

Picture driving across town with a required stop at a checkpoint. If the checkpoint is beside your route, you lose a few minutes. If it's in the next city, you lose an hour. Where the VPN server sits decides how big the detour is.

Other factors add to it:

- **Server load.** More users on one server means longer queues, which is why the same server can feel different at noon and at 9 p.m.
- **Busy international links.** Cross-border traffic funnels through a limited number of links. At peak hours they congest, raising latency and loss no matter which provider you use.
- **Protocol choice.** Protocols differ in how they handshake and whether they use TCP or UDP. Running TCP apps inside a TCP tunnel means both layers retransmit on loss, which magnifies delay. See [VPN Protocols Explained](/en/guides/vpn-protocols/) for the trade-offs.
- **Sending everything through the tunnel.** In global mode, even local sites take the detour. [Smart vs. Global Mode](/en/guides/smart-vs-global-mode/) covers why routing only the traffic that needs it helps.

## What numbers are normal

There's no single standard. It depends on the job.

For browsing, social apps and streaming, one or two hundred milliseconds is rarely noticeable. Video buffers ahead, so it tolerates delay well.

For voice and video calls, the ITU-T G.114 recommendation puts comfortable one-way delay at 150 ms or less. That's roughly 300 ms round trip, but in practice a round trip around 150 ms with low jitter gives you more margin.

For competitive games, lower is better. Players can feel the difference between 40 ms and 140 ms.

Stability beats a single good reading. A server that stays within a narrow range across a dozen tests with zero loss is a safer pick than one that occasionally shows a great number.

## How to measure it

**Check the latency shown in your app.** Most VPN apps list a ping value for each server. It usually measures only the leg from you to the VPN server, not from the server onward.

**Use the built-in ping command.** With the VPN connected, open Command Prompt on Windows and run `ping -n 20 example.com`, or open Terminal on macOS and run `ping -c 20 example.com`, using a site you visit often. You'll get minimum, average and maximum latency plus packet loss. A wide gap between minimum and maximum means high jitter. If every request times out, the site may ignore ping, so try another.

**Look for "loaded latency" in speed tests.** Some speed tests also report latency while the download and upload run. If idle latency is 50 ms and it jumps to 300 ms during the download, your home connection is queuing under load. Switching VPN servers won't fix that.

Test twice: once during the day and once between 8 and 11 p.m. A server picked only from daytime tests may be crowded in the evening.

## Reading your results

Before you start hopping between servers, work out which part of the path is adding the delay.

| What you see | Likely cause | Try first |
| --- | --- | --- |
| High even with the VPN off, or spikes when downloading | Your home network or ISP | Use Ethernet, move closer to the router, pause big downloads |
| Normal without VPN, high on every server | Peak-hour congestion on international links, or the protocol | Try another time, another protocol, a neighboring region |
| One server high, others fine | That server is busy or poorly routed | Switch servers |
| Average fine, but high maximum and some loss | Jitter and packet loss | Check Wi-Fi signal and background traffic, then switch servers |
| App shows low ping but one site is still slow | The leg from server to site, or the site itself | Compare another exit region to rule out the site |

A quick test with the VPN off gives you a baseline. Skip it and you can spend an evening switching servers when the real issue was your router all along.

## How to lower VPN latency

Start with the easy steps.

1. **Pick servers by measured latency, not by the map.** Shortlist two or three low-ping servers and compare them again at peak time.
2. **Use split routing or smart mode.** Local sites connect directly, and less traffic competes for the tunnel.
3. **Try another protocol.** If your app lets you choose and your network doesn't restrict UDP, UDP-based protocols usually have lower latency. Switch back if it won't connect.
4. **Fix the local link.** Use Ethernet where you can. On Wi-Fi, sit closer to the router and prefer the 5 GHz band. Weak Wi-Fi adds delay and loss that no VPN can remove.
5. **Pause heavy background traffic.** Cloud sync, system updates and someone else's large download all make other packets wait. Pause them before an important call.
6. **Change region or time.** If one region slows down every evening, a neighboring one may hold up better.
7. **Restart the router and modem.** It's a cheap step and sometimes clears a router that has slowed down after a long uptime.

Still unstable? Work through [the VPN troubleshooting checklist](/en/guides/vpn-troubleshooting/), which is organized by symptom.

## Common misconceptions

**"More bandwidth means lower latency."** They're unrelated. A gigabit line connecting to a server on the other side of the world still sees one or two hundred milliseconds.

**"A VPN will lower my gaming ping."** Usually it adds latency because of the detour. It can drop only when your ISP's normal route is unusually indirect and the VPN path happens to be shorter. That happens, but don't count on it.

**"The app says 30 ms, so it can't lag."** That figure usually covers only the hop to the VPN server. A slow or congested onward leg still raises total latency, and low latency with high jitter or loss still stutters.

**"High latency means a bad VPN."** It can just as easily be weak Wi-Fi, a background download or a slow website. Compare against the VPN-off baseline before deciding.

## Choosing a tool

Whether an app shows per-server latency and picks servers for you decides how much tinkering you do day to day. [How to Choose a VPN](/en/guides/how-to-choose-vpn/) has a full checklist.

If you want an app that picks servers by latency for you, [Hi快VPN (HiFast)](/go/hifast) is one option. It matches servers automatically by latency and bandwidth, marks available servers with a green dot, and uses smart mode by default so local traffic connects directly. It covers about 18 countries and regions, and every plan has unlimited data. Binding an email unlocks a 2-hour free trial with access to all servers, enough to run the tests above at peak hours. Check the official site for current pricing.
