---
title: "Apple's December Updates: iOS 27.3 Fixes Hundreds of Flaws"
description: Apple's iOS 27.3, macOS Golden Gate 27.3 and eight other advisories fix more than 300 flaws, including one exploited against Chrome. Here's what to install.
date: 2026-12-16
section: news
category: security
key: apple-security-updates-december-2026
image: /images/lib-20261209-01.jpg
sources:
  - title: SecurityWeek — Vulnerability Exploited in Chrome Among 347 Fixed by Apple
    url: https://www.securityweek.com/vulnerability-exploited-in-chrome-among-347-fixed-by-apple/
  - title: SANS Internet Storm Center — Apple Patches December 2026
    url: https://isc.sans.edu/diary/rss/33626
faq:
  - q: Is any of these flaws being used against iPhones?
    a: There are no reports of that. Apple's advisories don't mark any of the fixes as exploited. The libxslt bug (CVE-2026-125350) was exploited against Chrome users, and SecurityWeek found no evidence that it was used against Apple users.
  - q: Why do some reports say 347 flaws and others 331?
    a: They count differently. SecurityWeek counted 347 unique CVEs across the 10 advisories, while SANS counted 331. The same bug often appears in several advisories at once (iOS, macOS and Safari, for example), so the total depends on how duplicates are handled.
  - q: My Mac runs Sequoia or Tahoe. Is updating enough?
    a: Install Sequoia 15.8.4 or Tahoe 26.7.4 either way. According to SecurityWeek, the CUPS remote code execution bug is fixed in all three macOS versions, but the OpenSSH one is fixed only in macOS Golden Gate. If you don't use Remote Login, keep it switched off in System Settings, General, Sharing.
---

Apple published 10 security advisories on Monday, December 14 (US time), covering iPhone, iPad, Mac, Apple Watch, Apple TV and Vision Pro, plus Safari and Xcode. SecurityWeek counts 347 unique vulnerabilities in the batch. One of them had already been exploited, though against Chrome users rather than Apple's.

Apple's own advisories don't flag any of the fixes as exploited. For most people this is a routine update: worth installing soon, but no reason to panic.

## Which versions are out

The SANS Internet Storm Center lists the releases:

| Platform | Versions |
| --- | --- |
| iPhone and iPad | iOS 27.3, iPadOS 27.3; also iOS 26.7.4 and iPadOS 26.7.4 |
| Mac | macOS Golden Gate 27.3, macOS Tahoe 26.7.4, macOS Sequoia 15.8.4 |
| Other devices | watchOS 27.3, tvOS 27.3, visionOS 27.3 |
| Apps | Safari 27.3, Xcode 27.3 |

Counts vary. Johannes Ullrich at SANS puts the total at 331, while Eduard Kovacs at SecurityWeek counts 347 unique CVEs. The gap comes from overlap: a single WebKit bug, say, can appear in the iOS, macOS and Safari advisories at the same time.

## The flaw Chrome users already met

The one with a record of in-the-wild exploitation is CVE-2026-125350, in libxslt. That's an open-source GNOME library for transforming XML documents, and browsers and plenty of system components rely on it.

Google patched Chrome on November 9 and said at the time that it knew the bug was being exploited. Apple has now fixed the same library in iOS, iPadOS, macOS Golden Gate, visionOS and Safari 27.3. SecurityWeek says it found no evidence that the flaw was used against Apple users.

This is how one bug ends up in two vendors' patch notes. Chrome and Apple's systems share the same underlying open-source code, so a fix in one browser doesn't reach the copy inside another company's operating system. Each vendor has to ship its own update.

## What Mac users should note

SecurityWeek counts 323 CVEs fixed across macOS Golden Gate, Sequoia and Tahoe. Two of the more serious bugs could allow remote code execution:

- an OpenSSH flaw, fixed only in macOS Golden Gate;
- a flaw in the CUPS printing system, fixed in all three macOS versions.

Most of the rest require a malicious app to already be running on the Mac. Twenty of those could give an attacker root privileges, and nine could let malicious content get past Gatekeeper, the macOS check on where downloaded apps come from.

Xcode gets three fixes. One could let an attacker run code remotely when a developer clones a malicious repository, so it's worth a second look before cloning code from a source you don't know.

## iPhone, iPad and the rest

iOS and iPadOS list 159 CVEs, but SecurityWeek notes that only 16 are unique to those platforms; the rest are shared with macOS and others. visionOS fixes 117, with one specific to the headset. Every tvOS, watchOS and Safari bug was also fixed in at least one other product.

One question is still open. SANS mentions "hotd0g," an iOS sandbox escape disclosed in the days before the update. Ullrich writes that "it does not look like this vulnerability is addressed in this update," while noting that the release includes a few other sandbox escape fixes and one of them could be it. Apple hasn't commented on it separately, so watch Apple's advisories for an answer.

## What to do now

1. On iPhone and iPad, go to Settings, General, Software Update and install iOS 27.3 or iPadOS 27.3. Devices still on the 26 line should check whether 26.7.4 is offered.
2. On a Mac, open System Settings, General, Software Update. If you're on Sequoia or Tahoe, install at least 15.8.4 or 26.7.4.
3. If you don't use Remote Login (SSH), leave it off under System Settings, General, Sharing. The OpenSSH bug isn't fixed on the older macOS versions, so this cuts down exposure.
4. If you use Chrome on a Mac or PC, open the Chrome menu, then Help, About Google Chrome, and make sure it's updated and relaunched. Google shipped the libxslt fix in November.
5. Apple Watch, Apple TV and Vision Pro usually update on their own, but a quick check in each device's settings doesn't hurt.

Microsoft's December release fixed more than 1,300 flaws last week, so Windows users can handle both at once with our [December Patch Tuesday rundown](/en/news/patch-tuesday-december-2026/). Beyond system updates, remote control apps and shared networks are common entry points; see [remote access software safety](/en/guides/remote-access-safety/) and [our public Wi‑Fi checklist](/en/tips/public-wifi-safety/).
