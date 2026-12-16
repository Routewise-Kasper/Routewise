---
title: "Public DNS Servers Compared: How to Choose and Switch"
description: How 1.1.1.1, 8.8.8.8, 9.9.9.9 and other public DNS servers differ on distance, logging, filtering and limits, plus steps to switch and undo it on any device.
date: 2026-12-17
section: guides
category: howto
key: public-dns-servers
image: /images/lib-20261209-07.jpg
sources:
  - title: Cloudflare 1.1.1.1 docs — IP addresses
    url: https://developers.cloudflare.com/1.1.1.1/ip-addresses/
  - title: Cloudflare 1.1.1.1 docs — 1.1.1.1 Public DNS Resolver (privacy commitments)
    url: https://developers.cloudflare.com/1.1.1.1/privacy/public-dns-resolver/
  - title: Cloudflare Blog — Enable Private DNS with 1.1.1.1 on Android 9 Pie
    url: https://blog.cloudflare.com/zh-cn/enable-private-dns-with-1-1-1-1-on-android-9-pie/
  - title: Google Public DNS — Get Started
    url: https://developers.google.com/speed/public-dns/docs/using
  - title: Google Public DNS — Your Privacy
    url: https://developers.google.com/speed/public-dns/privacy
  - title: Google Public DNS — Frequently Asked Questions
    url: https://developers.google.com/speed/public-dns/faq
  - title: Quad9 Documentation — Services
    url: https://docs.quad9.net/services/
  - title: Quad9 Documentation — FAQs
    url: https://docs.quad9.net/FAQs/
  - title: Alibaba Public DNS — DoH/DoT access (Chinese)
    url: https://alidns.com/articles/6018321800a44d0e45e90d71
  - title: Tencent Cloud — Public DNS free edition access (Chinese)
    url: https://cloud.tencent.com/document/product/302/110786
faq:
  - q: Will changing my DNS server make my internet faster?
    a: Only the lookup step before a page starts loading. It won't add bandwidth, so downloads and video streams run at the same speed. If your current resolver is slow or often fails, switching can make a clear difference. If it already works well, you may not notice much.
  - q: Can I use two different providers as primary and secondary DNS?
    a: You can, but your device may use either one at any time. Google's FAQ warns that when you mix resolvers you get the weakest level of security or filtering among them. If you want filtering, put filtering addresses in both slots.
  - q: Does my custom DNS still work when a VPN is connected?
    a: Often not. Many VPNs assign their own DNS servers when they connect, and Google's setup guide notes that VPNs and DNS changer apps can override Android's Private DNS setting. A DNS leak test shows which servers are answering.
  - q: How do I undo a DNS change?
    a: Type the addresses you wrote down before the change back in, or set DNS back to automatic. Your device will then use the servers your ISP or router hands out. Restart the device if the old behavior doesn't come back right away.
---

Search for "how to change DNS" and you'll find the same handful of addresses everywhere: 1.1.1.1, 8.8.8.8, 9.9.9.9 and a few others. Most articles list them and pick a favorite. Fewer explain what differs between them, or why one person swears a server is fast while another finds it slow.

This guide covers what a DNS resolver does, what changing it will and won't fix, how the common public resolvers differ, and how to switch, test and undo the change on each type of device. Addresses and policies come from each provider's own documentation. Providers can change their terms, so check their sites for the current version.

## What a DNS resolver does

Before your browser can connect to a website, your device has to turn the domain name into an IP address. The server that answers that question is a recursive resolver. When people say "my DNS server," this is usually what they mean.

If the resolver has the answer cached, it replies right away. If not, it asks the authoritative servers for that domain, passes the result back to you and caches it for the next person. Google draws this distinction in its own documentation: Google Public DNS is a recursive resolver, not an authoritative name service.

If you haven't changed anything, you're probably using a resolver run by your internet provider, handed to your device by the router when you joined the network. Switching to a public DNS service means replacing that server with one run by another company. Three things change when you do.

Lookup speed and reliability can change. A slow or flaky resolver leaves pages stuck on "connecting," and a different one may clear that up immediately.

The answers can change. Large sites have servers in many places, and the authoritative server picks one based on who's asking. Where your resolver sits affects which copy of a site you get, which we'll come back to.

Who sees your lookups changes. A resolver knows every domain you look up, which amounts to a list of the sites you visit. Switch resolvers and that list goes to a different company. For more on what DNS reveals, see [Can a VPN see your browsing history?](/en/guides/what-can-vpn-see/)

## What switching DNS can and can't fix

Switching makes sense when your current resolver is slow or fails often, when you want a service that blocks malicious domains or adult content, or when you want encrypted lookups so they can't be read or changed in transit. Alibaba's public DNS documentation lists tampered responses as a risk of traditional plaintext DNS and offers encrypted transport as one answer.

It won't help with other problems. It doesn't add bandwidth, so downloads and streaming speeds depend on your connection. It doesn't hide your IP address from the sites you visit, and it doesn't encrypt the traffic between you and those sites. If pages stall because of latency or packet loss on the line itself, a new resolver won't change that. [Why VPN latency is high](/en/guides/vpn-latency/) walks through those causes.

## Common public DNS services at a glance

Every address below comes from the provider's documentation. The encrypted column lists hostnames for DNS over TLS (DoT), which is what Android's Private DNS setting expects, and URLs for DNS over HTTPS (DoH).

| Service | IPv4 | IPv6 | Encrypted access | What the docs say |
| --- | --- | --- | --- | --- |
| Cloudflare 1.1.1.1 | 1.1.1.1, 1.0.0.1 | 2606:4700:4700::1111, 2606:4700:4700::1001 | DoT: 1dot1dot1dot1.cloudflare-dns.com | No filtering; family versions available |
| Cloudflare for Families (malware) | 1.1.1.2, 1.0.0.2 | 2606:4700:4700::1112, 2606:4700:4700::1002 | See Cloudflare docs | Blocks malware domains |
| Cloudflare for Families (malware + adult) | 1.1.1.3, 1.0.0.3 | 2606:4700:4700::1113, 2606:4700:4700::1003 | See Cloudflare docs | Adds adult content blocking |
| Google Public DNS | 8.8.8.8, 8.8.4.4 | 2001:4860:4860::8888, 2001:4860:4860::8844 | DoT: dns.google | No filtering except rare security or legal cases |
| Quad9 | 9.9.9.9, 149.112.112.112 | 2620:fe::fe, 2620:fe::9 | DoT: dns.quad9.net; DoH: https://dns.quad9.net/dns-query | Blocks malicious domains; other variants available |
| Alibaba Public DNS | 223.5.5.5, 223.6.6.6 | 2400:3200::1, 2400:3200:baba::1 | DoT: dns.alidns.com; DoH: https://dns.alidns.com/dns-query | Mainly relevant if you're in mainland China |
| Tencent DNSPod Public DNS | 119.29.29.29 | 2402:4e00::, 2402:4e00:1:: | DoT: dot.pub; DoH: https://doh.pub/dns-query | Free tier capped at 20 QPS per domain, no SLA |

Quad9 runs four variants. 9.9.9.9 blocks malicious domains, 9.9.9.10 doesn't, 9.9.9.11 blocks and supports ECS, and 9.9.9.12 supports ECS without blocking. The next section explains ECS.

## How to choose

DNS speed rankings online tell you how a resolver performed from the tester's location at the time of the test. Your results at home can look completely different. These four questions will usually help more than a ranking.

### How close is it, and does that affect which server you get?

Big sites and streaming services use CDNs with servers in many regions, and DNS decides which one you reach. Google's FAQ describes the catch: the authoritative server returns the address closest to the resolver, not necessarily the one closest to you. If your resolver is on another continent, you can end up on a distant server.

There are two fixes. One is a resolver with locations near you. The other is EDNS Client Subnet (ECS), where the resolver passes part of your IP address to the authoritative server so it can answer based on your location. Google's FAQ says Google Public DNS uses ECS. Quad9 offers ECS on separate addresses and says they give better CDN performance to users who don't route to the closest Quad9 location.

ECS has a cost, since it shares your approximate network with more servers. Alibaba's documentation puts it plainly when describing the setting: a longer mask gives more precise location, a shorter mask gives better privacy.

### What does it log, and for how long?

A resolver sees every domain you look up, so its privacy policy is worth a few minutes.

Cloudflare says it won't keep the source IP of 1.1.1.1 queries in non-volatile storage. IP addresses are truncated and deleted within 25 hours, resolver logs are deleted within 25 hours, and aggregated statistics may be kept indefinitely. It says it won't sell or share users' personal data with third parties or use it to target ads, and that one of the big four accounting firms audits these practices.

Google splits its logs in two. Temporary logs hold your IP address together with your queries and are deleted within 24 to 48 hours, though they can be kept longer to deal with security or abuse. Permanent logs are a sample with the IP removed and replaced by city or region-level location, and the page doesn't say how long they're kept. Google says it doesn't use this data to target ads or link it to your information from other Google services, except for security and abuse handling.

Whichever provider you look at, three questions cover most of it: does it store your full IP, for how long, and does it use or combine the data for anything beyond running the service?

### Do you want filtering?

Some resolvers block known malicious domains and some block nothing. Cloudflare 1.1.1.1, Google Public DNS and Quad9's 9.9.9.10 don't filter. Cloudflare for Families and Quad9's 9.9.9.9 do.

Filtering stops some phishing and malware sites, and occasionally blocks something legitimate. When Quad9 blocks a domain, it answers NXDOMAIN, which looks like the domain doesn't exist. Its FAQ explains how to tell: an NXDOMAIN with AUTHORITY: 0 is a Quad9 block. If a site or app stops loading after you switch, filtering is a likely suspect, and [our guide to private DNS breaking apps](/en/tips/private-dns-ad-blocking-apps/) covers how to track down what's being blocked.

A filtering resolver is a sensible choice for a family member's phone or a child's tablet. On your own devices, if you visit a lot of small or unusual sites, an unfiltered resolver means fewer surprises.

### Are there limits or uptime promises?

Free services have edges. Tencent Cloud's documentation says its free Public DNS tier is limited to 20 queries per second per domain and doesn't commit to an uptime SLA. Normal home browsing is unlikely to come near that, but scripts or servers making heavy use of it could.

Providers also occasionally change or withdraw service in particular regions. Writing down your current settings and keeping a second option in mind makes that easy to handle.

## Primary and secondary DNS: keep them matched

Most devices take two DNS addresses. It's common to assume the secondary only kicks in when the primary fails. In practice many systems switch between the two or query both and take whichever answers first.

That matters more than it sounds. Google's FAQ warns that if you list its resolver alongside others, you get the weakest level of security or filtering of all of them, and mixing with resolvers that don't validate DNSSEC turns that protection off. Put 1.1.1.3 as primary to block adult content and 8.8.8.8 as secondary, and the filtering may work only some of the time.

Pair addresses from the same service and the same variant: 1.1.1.2 with 1.0.0.2, 9.9.9.9 with 149.112.112.112, 8.8.8.8 with 8.8.4.4. Google also recommends setting at least two addresses and not entering the same one twice.

## How to switch on each device

Write down your current DNS settings first. Google's setup guide specifically says to note the existing server addresses on paper before you start, and recommends that only people comfortable with system settings make these changes. The examples use Cloudflare's addresses; swap in any other service's.

### Windows

On Windows 11, go to Settings > Network & internet, open the Wi-Fi or Ethernet connection you're using, choose Hardware properties, then click Edit next to DNS server assignment. Switch to Manual, turn on IPv4, enter 1.1.1.1 and 1.0.0.1, and save.

Google's guide describes the older route, which still works: open the network adapter's Properties, select Internet Protocol Version 4 (TCP/IPv4), click Properties and choose "Use the following DNS server addresses." If your network uses IPv6, change that entry too, or Windows may keep using your old IPv6 DNS.

### macOS

On recent versions, open System Settings > Network, select your connection, click Details, go to DNS and add the addresses with the plus button. Older versions use System Preferences > Network > Advanced > DNS, which is the path Google's guide describes.

### iPhone and iPad

Go to Settings > Wi-Fi, tap the info icon next to your network, choose Configure DNS, switch to Manual, remove the existing entries and add the new ones. Google notes that this applies only to that Wi-Fi network, so you'll need to repeat it on other networks, and it doesn't cover cellular data.

### Android

On Android 9 and later, use Private DNS under Settings > Network & internet (on some phones it's under Advanced). Choose "Private DNS provider hostname" and enter a hostname, not an IP address: dns.google, dns.quad9.net or 1dot1dot1dot1.cloudflare-dns.com, for example. The setting applies on every network and the lookups are encrypted.

### Router

Changing DNS on the router switches every device in the house. Google's steps are generic: sign in to the router's admin page (often 192.168.0.1 or 192.168.1.1), find the DNS server fields, enter the new addresses, save and restart your browser. Menu names vary by brand, so check the router's manual. Google also points out that some ISPs hard-code DNS settings into their equipment, which can block the change.

## Testing the change and undoing it

Google's test is straightforward. Load a site you use often and refresh a few times so you're not seeing a cached copy. If it won't load, try a page by IP address; if the IP works and the name doesn't, the DNS setting is the problem.

For a closer look, run nslookup with a domain name on your computer to see which server answers, or run a DNS leak test and check that the servers listed belong to the provider you picked. [What is a DNS leak?](/en/guides/dns-leak/) explains how to read the results.

To undo the change, enter your old addresses again or set DNS back to automatic, and restart the device if needed. You'll be back on whatever your ISP or router provides.

## When a VPN is on, which DNS wins?

If you've set a public DNS and also use a VPN, it's fair to wonder which one is doing the lookups.

When a VPN connects, it usually assigns its own DNS servers so lookups travel through the tunnel instead of going around it. Google's setup guide notes that VPNs and DNS changer apps can override Android's Private DNS setting. So while a VPN is connected, the DNS you typed in may not be in use.

Split tunneling, where some traffic goes direct and some through the VPN, makes this more complicated, and apps handle it differently. [Smart mode vs. global mode](/en/guides/smart-vs-global-mode/) explains how split routing works. A DNS leak test with the VPN connected is the quickest way to see what's really happening.

## Common misconceptions

### Should I use whichever DNS tops the speed tests?

A speed test measures response time from the tester's location at that moment. Your network may behave very differently. When resolvers differ by a few milliseconds, page loads feel the same, and the CDN server you're routed to tends to matter more.

### Does a public DNS make me private?

It moves your lookup history from your ISP to the DNS provider. With plain DNS, the lookups can still be seen in transit. Encryption through DoH or DoT keeps them from being read along the way. Hiding your IP address from the sites you visit is a job for a VPN or proxy, not DNS.

### Can I put anything in the secondary slot?

As covered above, your device may use the secondary at any time. Mixing two services with different filtering makes the filtering unreliable. Use the matching address from the same provider.

DNS changes take a minute and are easy to reverse. Note your current settings, pick a provider based on where you are and what you need, and give it a week before deciding whether to switch again.
