---
title: "Laggy Video Calls on a VPN: 9 Fixes to Try Right Now"
description: Choppy Zoom, Teams or FaceTime calls with your VPN on? Nine fixes, easiest first, from reading call stats and freeing upload bandwidth to picking servers.
date: 2026-11-29
section: tips
category: nettips
key: vpn-video-call-lag
image: /images/lib-20261129-07.jpg
affiliate: true
faq:
  - q: My speed test looks fast, so why do video calls lag on a VPN?
    a: Speed tests mostly measure download bandwidth. Video calls depend more on latency, jitter, packet loss and upload bandwidth, so a fast download number can sit alongside a choppy call.
  - q: Should I turn off my VPN for video calls?
    a: It depends on where the other people are. If everyone is in the same country and the call service is local, split tunneling (or a short break from the VPN) often gives a steadier call. Keep the VPN on when you need it for the service or the network you're on.
  - q: Which VPN server should I use for a video meeting?
    a: Pick a location close to the meeting service and most participants, with low and steady measured latency. The server nearest to you on a map isn't always the right one.
---

Your VPN handles browsing and streaming fine, but on a video call the other person's voice keeps cutting out and your picture freezes, then jumps ahead. Video calls are fussier than almost anything else you do online. The data has to arrive on time, and a packet that shows up late is as useless as one that gets lost.

[VPN Latency Explained](/en/guides/vpn-latency/) covers what latency, jitter and packet loss are. This piece is about what to do when a call is breaking up. The fixes run from quickest to most involved, and the first few take a minute or two.

## Find out where it's breaking

**Open the call app's network stats.** Zoom's settings have a Statistics page showing latency, jitter and packet loss. Teams has a Call health panel you can open during a call, and Google Meet shows network stability under Troubleshooting & help. FaceTime and most messaging apps don't expose these numbers, so use the comparison below instead.

Look at two things. If jitter keeps spiking above a few tens of milliseconds, or packet loss stays above zero, the problem is likely on the network path. If the numbers look fine and the video still stutters, check your CPU. Virtual backgrounds, filters and a pile of browser tabs can max it out.

**Make a test call without the VPN.** Same room, same time, VPN off. If the call is still choppy, start with your Wi‑Fi and internet connection. If it's smooth, the server, protocol or settings are the next place to look.

## Leave room for upload

**Pause background uploads.** Streaming mostly uses download bandwidth, while a video call sends your camera feed out continuously. Home connections often have a fraction of the upload capacity they have for download, and cloud sync, photo backup or another device sending files will compete with your call. Pausing sync before a meeting often helps more than switching servers.

**Lower your own video quality.** Turn off HD video, or switch the camera off when the connection is poor and keep audio only. Voice needs far less bandwidth, so people can at least hear you clearly.

**Use Ethernet or 5 GHz Wi‑Fi.** A weak Wi‑Fi signal causes retransmissions that show up as jitter and packet loss, VPN or not. Plug in a cable if your computer allows it. On Wi‑Fi, sit closer to the router and use the 5 GHz band rather than 2.4 GHz through several walls.

## Choose the right server and mode

**Keep local calls off the tunnel.** If you're calling family or coworkers in the same country on a local service, sending that traffic to a server abroad and back only adds distance. Split tunneling lets local traffic go direct; [Smart Mode vs Global Mode](/en/guides/smart-vs-global-mode/) explains how it works. If you're in a full-tunnel or global mode, switch before the call.

**Pick a server near the meeting, not near you.** Cross-border call latency has two legs: you to the VPN server, and the VPN server to the call service. A location close to the service and most participants usually matters more than the one closest to you. When a region has several servers, go by measured latency and stability, and trust a test at the busy evening hour over a single daytime reading.

**Prefer a UDP-based protocol.** Real-time audio and video usually run over UDP, which skips a lost packet instead of waiting for it. If the VPN carries everything over TCP, one lost packet inside the tunnel makes the data behind it wait for a resend, and the call stalls and then lurches forward. If your app lets you choose, try WireGuard or OpenVPN in UDP mode first. [VPN protocols compared](/en/guides/vpn-protocols/) goes through the differences.

## Extra steps on phones

Walking around during a call can make your phone hop between Wi‑Fi and mobile data. Each switch forces the VPN to reconnect, and the call drops for a few seconds. If you're moving, turn Wi‑Fi off and stay on mobile data, or stay put somewhere with a good signal. Features that switch networks automatically, such as Wi‑Fi Assist on iPhone or similar options on Android, can also flip back and forth at the edge of coverage, so consider turning them off for the call.

Still unstable? Work through the [VPN troubleshooting checklist](/en/guides/vpn-troubleshooting/), which helps pin down whether the cause is your local network, the server or the device.

## A tool that handles routing for you

These fixes work with any VPN. If you'd like one that splits traffic by default and picks servers for you, [Hi快VPN (HiFast)](/go/hifast) is an option. Smart mode is on by default, so domestic traffic goes direct, and the app matches servers by latency and bandwidth, with available servers marked by a green dot. It covers about 18 countries and regions, and every plan has unlimited data. Binding an email gets you a 2-hour free trial with access to all servers, enough to run the checks above before your next meeting. Check the official site for current pricing.
