---
title: "Chrome's Use Secure DNS Setting: Should It Be On or Off?"
description: What Chrome's Use secure DNS toggle does, how automatic and custom modes differ, and when to keep, change or turn it off with filters, Private DNS or a VPN.
date: 2026-12-19
section: tips
category: nettips
sources:
  - title: Chrome Help — Manage Chrome safety and security
    url: https://support.google.com/chrome/answer/10468685?hl=en
  - title: Chromium Blog — A safer and more private browsing experience with Secure DNS (May 19, 2020)
    url: https://blog.chromium.org/2020/05/a-safer-and-more-private-browsing-DoH.html
  - title: Chromium Blog — Secure DNS on Chrome for Android (Sept 2, 2020)
    url: https://blog.chromium.org/2020/09/a-safer-and-more-private-browsing.html
  - title: Chromium Blog — Addressing some misconceptions about our plans for improving the security of DNS (Oct 2019)
    url: https://blog.chromium.org/2019/10/addressing-some-misconceptions-about.html?hl=zh_TW
  - title: Chromium Developers — DNS over HTTPS
    url: https://www.chromium.org/developers/dns-over-https
  - title: AdGuard DNS Knowledge Base — Known issues
    url: https://adguard-dns.io/kb/zh-CN/private-dns/solving-problems/known-issues/
  - title: Microsoft Learn — DnsOverHttpsMode policy
    url: https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/dnsoverhttpsmode
key: chrome-secure-dns
image: /images/lib-20261216-04.jpg
faq:
  - q: Does Chrome's secure DNS switch me to Google's DNS?
    a: Not by default. The default mode keeps your current DNS provider and only moves to that provider's encrypted service if it's on Chrome's list. A 2019 Chromium blog post said Google had no plans to force users to change providers. Your queries go somewhere else only if you pick a different provider yourself.
  - q: Some sites stopped loading after I turned on secure DNS. What now?
    a: With a custom provider, Chrome doesn't fall back to regular DNS, so a provider problem shows up as an error saying the server's IP address couldn't be found. Check the address you entered, switch back to your current provider, or turn the toggle off for now.
  - q: Why is Use secure DNS grayed out?
    a: Google's help page says you can't use the feature if your device is managed or has parental controls turned on. On a work or school computer, an administrator usually sets it through policy.
---

Chrome's settings have a toggle called Use secure DNS, and on many computers it's already on. It controls how the browser looks up the IP address behind a web address. Most of the time you won't notice it. Once you've set your own DNS, added a DNS filter or turned on a VPN, though, it can produce results you didn't expect.

Here's what each state of the toggle does, followed by what to pick in common setups.

## What the setting controls

Before loading a site, the browser asks a DNS server for the domain's IP address. Classic DNS queries travel in plain text, so other people on the network and your internet provider can see which domains you look up, and the answers can be tampered with.

Chrome's secure DNS uses DNS over HTTPS to send those queries inside an encrypted connection. Google's help page puts it this way: Chrome encrypts your information during the lookup process.

According to the Chromium blog, the desktop rollout started with Chrome 83 in May 2020, and Android support arrived with Chrome 85 in September 2020.

The setting only covers Chrome. Other apps on your device keep using the system's DNS. It also only encrypts the lookup. The IP address sites see and the traffic between you and a site are outside its scope.

## Automatic mode and custom providers

The default keeps your current service provider. Chrome ships with a list of DNS providers that support encrypted DNS and compares it with the DNS your system uses. If there's a match, Chrome switches to that provider's encrypted service. If not, it keeps using ordinary DNS. When a secure lookup fails, Chrome falls back to the same provider's regular DNS, so pages rarely break because of it. The Chromium blog says this approach preserves extra services from your provider, such as family-safe filtering. On Android it also takes into account a Private DNS hostname you've set.

The other route is choosing a provider yourself, either from the drop-down list or by entering a DoH address under Custom. In this mode Chrome won't fall back to unencrypted lookups. Google's help page warns that a provider problem can produce an error saying the server's IP address couldn't be found, and suggests checking your provider setting or turning secure DNS off. The Chromium developer page notes you can enter several addresses separated by spaces, which helps if one server fails.

Administrators see the same logic in policy form. Microsoft Edge's DnsOverHttpsMode policy has three values: off, automatic (encrypted first, plain DNS on error) and secure (encrypted only, resolution fails on error).

## Where to find it

On a computer, paste chrome://settings/security into the address bar, or go to Settings > Privacy and security > Security and scroll down to Advanced. The Use secure DNS toggle and provider menu are there.

On Android, tap the three-dot menu, then Settings > Privacy and security. Under Security, tap Use secure DNS to turn it on or off and pick a provider.

If the toggle is grayed out, the device is probably managed. Google's help page says the feature isn't available on managed devices or with parental controls on, and the Chromium blog adds that Chrome disables it when Windows parental controls are enabled.

## Which setting fits your situation

### You haven't touched your DNS settings

Leave it on the default. It keeps your provider and falls back on errors, so it seldom causes trouble. A 2019 Chromium blog post stated that Google had "no plans to force users to change their DNS provider."

### Your system uses a filtering DNS service

If you use AdGuard DNS, NextDNS or a similar filter and notice that apps are filtered but Chrome still shows ads, or Chrome's requests don't appear in your filter's log, check this toggle. AdGuard's known issues page says that when Chrome uses its own DNS, its dashboard shows no requests from the browser, and recommends turning off Use secure DNS so Chrome uses the operating system's DNS.

In default mode, filtering keeps working if your filter happens to be on Chrome's list. The bypass usually comes from manually choosing a different provider in Chrome. The reverse symptom, where a site works in Chrome but the app fails, has the same root. See [Private DNS ad blocking breaking an app](/en/tips/private-dns-ad-blocking-apps/) for how to track down the blocked domain.

### You're on a VPN

Once you pick a specific provider in Chrome, the browser sends its lookups straight to that provider instead of the DNS your VPN or system supplies. The queries are encrypted, but if you expect the VPN to handle all DNS, Chrome becomes the exception. A DNS leak test run with the VPN connected shows what's happening; the method is in [What is a DNS leak](/en/guides/dns-leak/). Keeping the default, or using the same provider in both the system and the browser, makes the outcome easier to predict.

### You want Chrome to use one public DNS service

Pick it from the list or enter its address as a custom provider. Before choosing, compare how providers handle logging, filtering and nearby resolution in [our public DNS comparison](/en/guides/public-dns-servers/). There's no fallback once you choose, so if that service goes down, pages won't load until you switch.

### It's a work or school computer

An administrator usually controls this, and you shouldn't try to get around it. Take access problems to IT.

## Checking the result

After a change, reload a site you visit often to confirm it loads. If you use a filtering service, open its query log, refresh a few pages and look for new requests from this device. To see which resolver the browser is using, run a DNS leak test and check who owns the servers it lists.

If a site only fails in Chrome and works in another browser, rule out extensions as well. [Ad blocker breaking a site](/en/tips/ad-blocker-site-not-working/) covers that side.
