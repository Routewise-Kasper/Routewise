---
title: "Private DNS Ad Blocking Breaking an App? How to Fix It"
description: An app stops loading after you set an ad-blocking Private DNS? Confirm DNS is the cause, find the blocked domain in your filter's query log and allow only it.
date: 2026-12-15
section: tips
category: nettips
sources:
  - title: Android Help — Manage advanced network settings on Android
    url: https://support.google.com/android/answer/9654714?hl=en
  - title: Cloudflare Blog — Enable Private DNS with 1.1.1.1 on Android 9 Pie
    url: https://blog.cloudflare.com/zh-cn/enable-private-dns-with-1-1-1-1-on-android-9-pie/
  - title: AdGuard DNS Knowledge Base — Private AdGuard DNS overview
    url: https://adguard-dns.io/kb/private-dns/overview/
  - title: AdGuard DNS Knowledge Base — User rules
    url: https://adguard-dns.io/kb/private-dns/setting-up-filtering/user-rules/
  - title: AdGuard DNS Knowledge Base — Known issues
    url: https://adguard-dns.io/kb/private-dns/solving-problems/known-issues
  - title: NextDNS Help — allowed app still not working
    url: https://help.nextdns.io/t/x2hl0pc/allowed-app-still-not-working
key: private-dns-ad-blocking-apps
image: /images/lib-20261129-03.jpg
faq:
  - q: How do I know Private DNS is what's breaking the app?
    a: Go to Settings > Network & internet > Private DNS, pick Off, save, then fully close and reopen the app. If it works now, DNS filtering was blocking something. If it still fails, look at your network, VPN or the app's own servers. Switch Private DNS back on when you're done.
  - q: I allowed the app's main domain. Why is it still broken?
    a: The blocked request is often a third-party domain the app depends on, such as a login, payment, image or analytics service. Watch your filter's query log while you open the app and allow each domain it marks as blocked.
  - q: Can I just turn Private DNS off?
    a: You can, but Google's help page recommends keeping it on. If you only want to drop ad filtering, switch to a provider hostname that doesn't filter. Your DNS queries stay encrypted and nothing gets blocked.
---

You set an ad-blocking DNS service as Private DNS on your phone, and ads mostly vanished. A few days later, one app sits on a spinning loader, its images don't appear, or the sign-in button does nothing. Reinstalling doesn't help.

DNS filtering is a likely cause. It's the same kind of false positive a browser ad blocker produces, except it happens at the system level and affects every app on the device. Here's why it happens, how to confirm it and how to allow just the domain that matters.

## Why DNS filtering breaks apps

Before an app can connect anywhere, it has to turn a domain name into an IP address. That lookup is a DNS query. Android added Private DNS in Android 9, which encrypts those queries with DNS over TLS. Cloudflare's setup guide notes that the field takes the provider's hostname, not an IP address.

An ad-blocking DNS service adds one step. If the domain you're looking up is on a blocklist, it doesn't return the real address, so the request doesn't go out.

Apps talk to far more domains than their own. Sign-in may go through a third-party account service, payments through a payment provider, and images and video through a content delivery network. Many apps also bundle ad and analytics SDKs. If a blocklist is broad, or a service shares a domain with ad traffic, a working feature gets blocked along with the ads.

A browser extension only affects pages in that browser. Private DNS is a device-wide setting, and Android's Private DNS screen has no per-app switch. So when an app breaks, you either allow the domain in your DNS service or turn Private DNS off for a while.

## Confirm that DNS is the cause

Compare the app with and without filtering. Following Google's help page, open Settings > Network & internet > Private DNS (search for "Private DNS" if you can't find it), choose Off and tap Save. Then fully close the app and open it again.

- If it works with Private DNS off, DNS filtering is the cause.
- If it still fails, the problem is somewhere else: your network, a VPN route or the app's own servers.

Put your hostname back afterward.

One result can mislead you. If the website version of a service loads and the app doesn't, the app isn't necessarily at fault. AdGuard DNS's known-issues page says Chrome can use its own DNS server when "Use secure DNS" is on, so browser requests may skip your filter entirely while app requests go through it.

If your home router also uses a filtering DNS, try the app on mobile data. That tells you whether the block is on the phone or the router.

## Find the blocked domain in the query log

Once you know DNS filtering is responsible, find the exact domain. Allowing just that one keeps the rest of your ad blocking in place.

With a personal filtering setup that has its own dashboard and query log, the method is about the same everywhere. Keep the log open, open the broken app on your phone, and see which requests in that window are marked as blocked.

### AdGuard DNS

AdGuard's documentation says the private version keeps a detailed query log of every request, sortable by status, device, time and more. When you find the blocked domain, go to Servers, select your server, open User rules and click Add new rule. Enter the domain and choose to unblock it. If you know the rule syntax, the rule editor lets you write rules directly.

### NextDNS

According to replies in NextDNS's help community, blocked requests show up in the logs with a red bar. One thread there is a good example. A user allowed an app's main domain and nothing changed. Another member checked the log and pointed out that the main domain had resolved normally all along, so something else, likely a third-party domain, was being blocked. The suggestion was to open the app while watching the log, allow each newly blocked domain one at a time and test again until the app works.

That example shows something people miss. The blocked domain often isn't the app's own, so allowing the main domain alone usually won't fix it.

## Still broken after allowing it

Cached answers can linger. Your phone, the app and your router may hold on to earlier lookups for a while, so fully close the app and reopen it. If that's not enough, toggle airplane mode or restart the phone.

There may be another filter in the way. A router DNS, an ad-blocking app on the phone and a browser's secure DNS can each block on their own, and allowing a domain in one place doesn't reach the others. For browser extensions, see [how to allowlist one site in an ad blocker](/en/tips/ad-blocker-site-not-working/).

Security rules are a separate case. Besides ad blocklists, AdGuard DNS has security settings that block malicious, phishing and scam domains, plus newly registered domains under 30 days old. If one of those rules caught the domain, think about whether you trust it before you allow it.

Change one thing at a time. If you add several rules at once and the app starts working, you won't know which rule mattered.

## The trade-offs of allowing vs. turning it off

Every domain you allow weakens the filter a little. A member of the NextDNS community made the same point and suggested pausing filtering only when you need an app you rarely use. That doesn't work for an app that runs all the time, so for those, allowing the specific domains is the practical route.

If what you really want is encrypted DNS and you don't care much about ads, switch to a hostname that doesn't filter, such as 1dot1dot1dot1.cloudflare-dns.com from Cloudflare's guide. Google recommends keeping Private DNS on, so changing the hostname is a better fit than switching it off.

It also helps to know what Private DNS covers. Google says it protects only DNS questions and answers. Cloudflare's post adds that even with encrypted DNS, third parties may still see which sites you visit. For more on how DNS lookups travel and how they leak, read [what a DNS leak is](/en/guides/dns-leak/), and for who on the network sees what, see [what your VPN provider can see](/en/guides/what-can-vpn-see/).

Menu names vary by phone maker, and filtering dashboards change over time, so go by what your device and provider show today.
