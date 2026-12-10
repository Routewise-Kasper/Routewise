---
title: "Ad Blocker Breaking a Website? How to Allowlist One Site"
description: Buttons dead, captcha missing, video won't play? Confirm your ad blocker is the cause, then allowlist one site in uBlock Origin, AdGuard, Firefox or Safari.
date: 2026-12-11
section: tips
category: nettips
sources:
  - title: uBlock Origin Lite Wiki — Frequently asked questions (FAQ)
    url: https://github.com/uBlockOrigin/uBOL-home/wiki/Frequently-asked-questions-%28FAQ%29
  - title: UW-Madison KnowledgeBase — Browsers - Disabling Ad Blocking for a Site
    url: https://kb.wisc.edu/sd/160029
  - title: AdGuard Support — Websites display incorrectly
    url: https://adguard.com/zh_cn/support/adguard_for_windows/common_issues/display_incorrectly.html
  - title: Mozilla Support — Forum response - Enhanced Tracking Protection
    url: https://support.mozilla.org/en-US/kb/forum-response-enhanced-tracking-protection
  - title: 1Blocker Help — Quick access to content blockers in Safari
    url: https://support.1blocker.com/en/articles/6436183-quick-access-to-content-blockers-in-safari
key: ad-blocker-site-not-working
image: /images/lib-20261204-06.jpg
faq:
  - q: How can I tell if my ad blocker is breaking a site?
    a: Pause the blocker and reload, or open the same address in a private window or a different browser. If the page works, the blocker is the likely cause. If it still fails, look at your network, your VPN server and the site itself.
  - q: Does allowlisting one site turn off blocking everywhere?
    a: No. uBlock Origin, AdGuard, Firefox Enhanced Tracking Protection and Safari content blockers all let you allow a single site, and every other site stays filtered. The trade-off is that ads and trackers on the allowed site will load.
  - q: I allowlisted the site and it's still broken. What now?
    a: Check whether you have more than one blocker installed, or whether your browser's built-in tracking protection is also filtering. If you use an ad-filtering DNS service or a router-level blocker, a browser allowlist can't reach it, so allow the domain in that tool's settings.
---

You click "Place order" and nothing happens. The captcha under a login form is a blank box. A video player shows a black rectangle. Then you pause your ad blocker, reload, and everything works.

Ad blockers break legitimate features more often than people expect. Usually you don't need to switch the blocker off entirely. Allowing the one site that's broken is enough. Below is why it happens, how to confirm the cause, and the allowlist steps for the common tools.

## Why ad blockers break normal features

Ad blockers run on filter rules, mostly taken from publicly maintained filter lists. Those rules do two jobs. They stop network requests to ad and analytics domains, and they hide page elements that look like ads.

The catch is that a page loads far more than the site's own code. Captchas, payment widgets, video players and comment sections often come from third-party domains, sitting right next to ad and analytics scripts. When a rule is written broadly, or a site changes how it loads something, a working component gets treated as an ad. A dead button usually means a script it depends on didn't load. An empty area may mean an element was hidden.

Filter lists aren't the only source of trouble. AdGuard's troubleshooting page splits the causes into installed filters, user rules you added yourself, and tracking protection settings. An element you blocked by hand months ago and forgot about can break a site just as well.

If you're on Chrome or Edge, you may be using uBlock Origin Lite, which has an extra limitation. Its FAQ says many filters can't be converted to the rule format the browser's newer API accepts, so it "will be less effective at dealing with websites using anti-content blocker or minimizing website breakage" than the original uBlock Origin.

## Confirm the blocker is the cause

Run a quick comparison using any of these:

- Pause the blocker and reload the page.
- Open the same address in a private window. Browsers usually don't load extensions there, and you start without old cache or cookies.
- Try a different browser that has no extensions installed.

The uBlock Origin Lite FAQ suggests a similar order. Switch to a different filtering mode first. If that doesn't help, disable all other extensions and open the site in a new tab.

Two layers are easy to miss. Browsers have their own blocking: Firefox has Enhanced Tracking Protection and Safari has content blockers, and pausing an extension doesn't touch either. Then there's filtering at the network level. If your router or your phone's private DNS setting points at an ad-filtering DNS service, blocked domains won't resolve, and switching browsers won't help. You'd allow the domain in that service or router instead. For background on how DNS lookups travel, see [what a DNS leak is](/en/guides/dns-leak/).

## How to allowlist one site

### uBlock Origin (the original, on Firefox)

Click the uBlock Origin icon in the toolbar, click the large blue power button, and reload. Click it again and reload to turn filtering back on. According to the University of Wisconsin–Madison's IT knowledge base, the setting sticks for that site until you change it.

### uBlock Origin Lite (Chrome, Edge)

Click the toolbar icon and drag the slider all the way left to "no filtering." Drag it back to "optimal" to restore blocking. If only one element looks wrong, the FAQ's advice is to try a different filtering mode before switching filtering off.

### AdGuard (Windows app)

AdGuard's own guide goes further and helps you find the exact cause:

1. Go to Settings → Ad blocking → Installed filters and disable all filters. Check whether the site works.
2. If it does, re-enable filters one at a time, reloading after each, until the site breaks again.
3. Repeat the same process for user rules (Filter editor → User rules) and for tracking protection settings.
4. If an official AdGuard filter is at fault, email support@adguard.com so the team can fix the rule.

### Firefox Enhanced Tracking Protection

Click the shield icon on the left of the address bar and switch off the toggle at the top of the panel. Mozilla says the site is added to your exception list and the page reloads. Trackers will load on that one site while protection stays on everywhere else.

### Safari on iPhone and iPad

Open the site, tap the aA button in the address bar, choose Website Settings, and turn off Use Content Blockers. For a one-time look, the same menu has an option to turn off content blockers for the current tab only.

### Safari on Mac

Right-click the address bar, open the settings for that site, and uncheck Enable Content Blockers. For a temporary reload, press and hold the reload button and choose Reload Without Content Blockers. Blocking returns when you close the tab.

Menu wording can differ slightly between versions, so go by what your device shows.

## Before you allowlist everything

Allowing a site has a cost. Its ads and tracking scripts will load. Mozilla says it plainly: turning off the toggle "will allow trackers to load on that website." Allow only the sites you actually need, and keep the blocker running elsewhere.

If you can pin down the rule, do that instead of allowing the whole site. The AdGuard method of re-enabling filters one by one takes a few minutes, but once you know which list caused the problem, the rest of the site's ads stay blocked. Reporting the site and the rule to the list maintainers fixes it for everyone.

Stick to one blocker. The uBlock Origin Lite FAQ recommends against running other content blockers alongside it. With two blockers stacked, allowing a site in one does nothing about the other, and troubleshooting gets messy.

Some sites ask you to disable your blocker before you continue. That's the site's choice. You can allow it or go elsewhere; there's no need to hunt for ways around the detection.

## When a VPN is part of the picture

If a page acts up while your VPN is on, the blocker isn't automatically to blame. A Cloudflare "Verify you are human" page that keeps looping is more often about the VPN exit IP's reputation, which we cover in [fixing the Cloudflare verify loop on a VPN](/en/tips/cloudflare-verify-human-loop/). If a site only fails with the VPN connected, compare smart (split) mode against global mode. Our guide to [smart mode vs global mode](/en/guides/smart-vs-global-mode/) explains the difference.

A simple way to sort it out: if the page works with the blocker off, it's the blocker. If it works with the VPN off, look at the server or route. If it fails with both off, the site itself may be having problems.
