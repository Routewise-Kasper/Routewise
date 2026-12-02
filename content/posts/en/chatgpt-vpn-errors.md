---
title: "ChatGPT Not Working With a VPN? Fixing Unusual Activity Errors"
description: Getting "unusual activity detected" or "Something went wrong" in ChatGPT while on a VPN? What each error means, why shared VPN IPs get flagged, and what to try.
date: 2026-12-03
section: tips
category: aitips
sources:
  - title: OpenAI Help Center — Why am I receiving a suspicious activity alert
    url: https://help.openai.com/zh-hans-cn/articles/10471992-why-am-i-receiving-a-suspicious-activity-alert
  - title: OpenAI Help Center — Troubleshooting ChatGPT error messages
    url: https://help-lb.openai.com/en/articles/7996703-troubleshooting-chatgpt-error-messages
key: chatgpt-vpn-errors
image: /images/lib-20261129-08.jpg
affiliate: true
faq:
  - q: Why does ChatGPT say "unusual activity" when I use a VPN?
    a: OpenAI's help center says the message appears when traffic looks automated or unusual, and suggests turning off VPNs or proxies that may route traffic through flagged IP addresses. VPN exit IPs are shared by many users, so one person running scripts can affect everyone on that address.
  - q: Does a suspicious activity alert mean my account is banned?
    a: Not necessarily. OpenAI describes these alerts as mostly precautionary. Its advice is to change your password, turn on two-factor authentication and sign out of all devices, then troubleshoot your network setup.
  - q: I switched VPN servers and still get errors. What next?
    a: Check status.openai.com for an outage, clear cookies, disable extensions and secure DNS, and test in a private window. If it persists, contact OpenAI support with screenshots, the time it started and whether you use a VPN.
---

You open ChatGPT with your VPN on and get "We detect suspicious activity," or you type a question and the reply is just "Something went wrong." An hour later it works again. Most of these errors come from the network setup, and only a few point to a problem with the account itself.

The error explanations and official advice below come from two OpenAI help center articles: one on troubleshooting error messages and one on suspicious activity alerts. One note first: OpenAI offers ChatGPT only in the countries and regions it supports, so check its terms and your local laws. These tips are for people who are already in a supported region and keep a VPN on for privacy, work or travel.

## Match the error to its cause

Different messages point in different directions. Based on OpenAI's help center, here is roughly how they map:

| Message | OpenAI's explanation | Try first |
| --- | --- | --- |
| We detect suspicious activity / Unusual activity detected | Traffic resembles automated or unusual behavior | Turn off VPN or proxy, sign in again in a private window |
| Something went wrong | General error; could be a temporary server issue or your local setup | Refresh, start a new chat, check the status page |
| A network error occurred / websocket error | Your device can't hold a reliable connection to OpenAI's servers | Disable VPN, proxy and security filters, switch networks |
| There was a problem preparing your chat | An extension or URL blocker is interfering with the page | Disable extensions that block scripts or change pages |
| Endless "Thinking…" spinner or blank page | No specific message; the session has stalled | Hard refresh, sign out and back in, disable extensions and secure DNS |

"Disable VPNs or proxies" shows up in nearly every row. It means the VPN is worth testing. It doesn't prove the VPN caused the error.

## Why a VPN can look unusual

**Exit IPs are shared.** Once you connect, websites see the VPN server's IP address, and many other users may be on that same address at the same moment (our guide on [what a VPN can see](/en/guides/what-can-vpn-see/) covers who sees what). If someone on that IP sends automated requests, risk systems can flag the address and everyone behind it gets the warning. OpenAI's wording is to turn off VPNs or proxies "that may route traffic through flagged IP addresses."

**Your location keeps jumping.** Signing in from an unexpected location or device is the first trigger OpenAI lists for suspicious activity alerts. Japan in the morning, the US in the afternoon and your home connection in between looks exactly like that to an account system.

**Too many layers.** A VPN plus a proxy extension, secure DNS and iCloud Private Relay makes it hard to tell which path your traffic takes. OpenAI groups VPNs, proxies, Private Relay, extensions and automation tools into a single troubleshooting step for that reason.

## Work through it in order

**Check the status page.** Open status.openai.com before anything else. During an outage, switching servers or clearing caches won't help.

**Switch servers, then stay put.** The current exit IP may be flagged, so try another server in the same region. Once it works, stick with that region instead of hopping between countries, which cuts down on location alerts.

**Keep one proxy layer.** Turn off proxy extensions in the browser and run a single VPN. On iPhone or Mac, pause Private Relay in iCloud settings while you test. If your antivirus has web protection or you use secure DNS, switch those off for one comparison run.

**Try full-tunnel mode.** Split tunneling or rule-based "smart" modes decide which sites go through the VPN. If a rule misses one of the domains a page relies on, the page may load only partly. Switch to full-tunnel (global) mode while troubleshooting so all traffic uses one exit. If that fixes it, the split rules are the issue; see [smart mode vs global mode](/en/guides/smart-vs-global-mode/) for how the two differ.

**Clear cookies or use a private window.** Clear site data for chatgpt.com, or sign in from a private window. Private windows load few or no extensions by default, which makes them a quick way to rule extensions in or out. Another browser works too.

**Compare networks.** Run your laptop off a phone hotspot once, or move to another Wi‑Fi network. If the error goes away, the problem is the original network or server. If it follows you everywhere, look at the account or the device.

## Steps on the account side

For a suspicious activity alert, OpenAI recommends three things first: set a strong password used only for ChatGPT, turn on two-factor authentication, and sign out of all devices. Account sharing can also trigger alerts, so if you've shared the login, stop after changing the password.

If errors continue, contact OpenAI support and include the account email, screenshots of the error, when it first appeared (with time zone), your device, browser and OS, whether you use a VPN or proxy, and any request ID or Ray ID shown on the page. With all of that up front, support has less to ask about.

The same approach works for other AI sites that act up on a VPN: status page first, then exit IP, extensions and cookies. If the VPN itself won't connect or crawls, start with our [VPN troubleshooting checklist](/en/guides/vpn-troubleshooting/).

## A note on picking servers

These steps apply whichever VPN you use. If you want one where switching servers is simple, [Hi快VPN (HiFast)](/go/hifast) covers about 18 countries and regions, marks available servers with a green dot, and can match a server automatically by latency and bandwidth. Smart mode is the default, and you can switch to global mode by hand when troubleshooting. Binding an email gives you a 2-hour free trial with access to all servers. Check the official site for current pricing.
