---
title: "Cloudflare \"Verify You Are Human\" Loop on a VPN: How to Fix It"
description: Stuck on Cloudflare's "Verify you are human" check on a VPN? Why the challenge keeps looping, the fixes Cloudflare suggests, and when to contact the site.
date: 2026-12-07
section: tips
category: nettips
sources:
  - title: Cloudflare Docs — Challenge solve issues
    url: https://developers.cloudflare.com/cloudflare-challenges/troubleshooting/challenge-solve-issues/
  - title: Cloudflare Docs — Troubleshooting Cloudflare Challenges
    url: https://developers.cloudflare.com/cloudflare-challenges/troubleshooting/
key: cloudflare-verify-human-loop
image: /images/lib-20261204-07.jpg
affiliate: true
faq:
  - q: Why do I get more Cloudflare challenges when my VPN is on?
    a: Cloudflare lists poor IP reputation as a trigger and names shared VPNs and corporate proxies as common causes. Many people use the same VPN exit IP, so if someone on that address runs bots, everyone behind it gets challenged more often.
  - q: What should I do if the checkbox keeps sending me back to the same page?
    a: Work through Cloudflare's suggestions in order. Update the browser, pause ad blockers and other extensions, make sure JavaScript is on, try a private window or another browser, then turn off the VPN or switch networks. If nothing works, note the Ray ID and contact the site's administrator.
  - q: Should I use a tool to bypass Cloudflare challenges?
    a: No. The challenge is a security setting chosen by the website. This article covers how a regular visitor's browser can pass it. If the site's own rules are blocking you, the site is the one that can fix it.
---

You open a site and get a page that says "Verify you are human." You tick the box, the spinner turns, the page reloads, and you're looking at the same box again. Turn the VPN off and the site loads on the first try.

That page comes from Cloudflare, which many websites use to filter bot traffic. The causes and fixes below come mainly from two troubleshooting pages in Cloudflare's developer docs, and they're aimed at ordinary visitors who happen to have a VPN running. The challenge is a security measure the website chose, so this guide won't cover getting around it. It covers getting your browser through it.

## What the challenge is checking

Cloudflare puts it plainly: when a legitimate visitor sees a challenge, "the reason typically stems from a security feature flagging their request." The triggers it lists include a high threat score, poor IP reputation, traffic that looks automated, firewall rules the site owner wrote (for example, rules aimed at certain regions or user agents), and Browser Integrity Check.

Once you pass, the site stores a cookie in your browser (Cloudflare's docs call it `cf_clearance`) so you aren't asked again for a while. Loops usually happen at one of two points. Either that cookie isn't saved, or it does and the next request still looks suspicious.

## Why a VPN makes loops more likely

**You share the exit IP.** On a VPN, websites see the VPN server's address, and lots of other users are on it at the same moment. Cloudflare's docs say "if your IP has a history of suspicious activity, it may be flagged," and they name shared VPNs and corporate proxies as common causes. If someone on your exit is scraping sites, you pay for it with extra challenges. For more on what a site sees versus what your provider sees, read [can your VPN see your browsing history](/en/guides/what-can-vpn-see/).

**The connection drops packets.** A challenge takes several round trips between your browser and Cloudflare. If the tunnel is flaky or switches exits partway through, the challenge can't finish. Cloudflare lists network issues as a cause and also says "some virtual private networks (VPN) or proxies may interfere" with the check.

**Too many layers.** A VPN plus an ad blocker, a privacy extension and secure DNS gives you several places where the challenge script can get blocked. Cloudflare's docs state that the check relies on JavaScript and that ad blockers and similar extensions "may block the scripts" it needs.

Some loops have nothing to do with your VPN. Cloudflare says loops happen "in very specific cases where we detect strong bot signals," and an outdated browser (Internet Explorer isn't supported) or disabled JavaScript will fail every time.

## Fixes to try, in order

**Update your browser.** Cloudflare's first recommendation is the latest stable version, since older builds can fail its checks.

**Pause extensions.** Ad blockers, script blockers and privacy tools are the first suspects. Disable them and reload. If the site loads, add it to the extension's allowlist so you can turn protection back on everywhere else.

**Check JavaScript and cookies.** If your privacy settings block all cookies, the clearance cookie can't be stored. Allow cookies for that one site.

**Use a private window or another browser.** Private windows load few or no extensions by default and start without old cookies, which tells you quickly whether the cause is an extension, cached data or the network.

**Switch servers, or disconnect for a moment.** If the current exit IP has a bad reputation, another server in the same region often gets through. To confirm the VPN is involved, disconnect once and try again. If you use split tunneling or a rule-based smart mode, a domain the challenge needs might be leaving through a different route, so switch to full-tunnel (global) mode while testing. Our [smart mode vs global mode](/en/guides/smart-vs-global-mode/) guide explains the difference.

**Try another network.** Cloudflare suggests switching networks, such as a phone hotspot. If that works, the original network or server is the issue. If the loop follows you everywhere, look at the browser and device again.

If the loop happens inside an app's built-in browser (say, a link opened from a chat app), Cloudflare notes that a WebView without cookie or storage support, or one whose user agent changes mid-session, can fail the check. Copy the link into your regular browser instead.

## When none of it works

At that point the problem may be on the site's side. The owner may have set stricter rules that only they can change. Cloudflare's advice is to contact the site administrator with the error code and Ray ID. The Ray ID is the string of letters and numbers at the bottom of the challenge page, and it lets the site look up why that request was challenged. If the widget shows a "Submit Feedback" option, you can report the problem there too.

AI sites such as ChatGPT can throw "unusual activity" errors on a VPN for related reasons; see [ChatGPT not working with a VPN](/en/tips/chatgpt-vpn-errors/) for that case. If the VPN won't connect at all, start with our [VPN troubleshooting checklist](/en/guides/vpn-troubleshooting/).

## A note on switching servers

These steps work with any VPN. If you'd like one where changing servers is quick, [Hi快VPN (HiFast)](/go/hifast) covers about 18 countries and regions, marks available servers with a green dot, and can pick a server automatically by latency and bandwidth. Smart mode is the default, and you can switch to global mode by hand. Binding an email gives you a 2-hour free trial with access to all servers. Check the official site for current pricing.
