---
title: "TeamViewer Critical Vulnerability: Which Versions to Update Now"
description: TeamViewer patched a CVSS 10.0 flaw chain that lets attackers run code over a network. Fixed versions, how to check yours, and what to do if you can't update.
date: 2026-12-08
section: news
category: security
key: teamviewer-critical-flaw-tv-2026-1017
image: /images/lib-20261204-02.jpg
sources:
  - title: TeamViewer — Security Bulletin TV-2026-1017
    url: https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/
  - title: "The CyberSec Guru — TeamViewer CVSS 10.0 Zero-Click RCE: Patch CVE-2026-125690 Now"
    url: https://thecybersecguru.com/news/teamviewer-cve-2026-125690-cvss-10-rce-patch
faq:
  - q: I only use TeamViewer to help family members. Do I need to update?
    a: Yes. The bulletin lists the Full Client, Host, QuickSupport and Portable versions as affected, which covers what most home users install. Update to the fixed version or later, or uninstall it if you no longer use it.
  - q: Has the TeamViewer flaw been exploited?
    a: According to TeamViewer's December 7 bulletin, there is no indication of exploitation, and the issue was not publicly known before the bulletin. Technical details have not been released yet.
  - q: TeamViewer added a server-side fix. Is updating still necessary?
    a: Yes. The server-side measure only limits unpatched devices to partners that have connected to them before. TeamViewer says it does not replace the security update.
---

TeamViewer published security bulletin TV-2026-1017 on December 7, fixing a vulnerability chain in its clients tracked as CVE-2026-125690. It carries a CVSS 3.1 score of 10.0, the top of the scale. According to the bulletin, the chain could let an attacker execute code on affected devices over a network. The company's advice is blunt: "We strongly urge all users to update immediately."

The flaw was reported through TeamViewer's bug bounty program. The CyberSec Guru reports that the report came in on December 4 from a researcher who has not been named.

## Why the score is 10.0

The CVSS vector is `AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H`. In plain terms:

- the attack works over the network, with no physical access needed;
- the attacker needs no account or privileges, and you don't have to click or approve anything;
- the impact on confidentiality, integrity and availability is rated high across the board.

Remote access software already has broad control over the machine it runs on, so a flaw at this level matters more than it would in an ordinary app.

There is some good news. TeamViewer says it has no indication that the flaw has been exploited, and it was not publicly known before the bulletin. The CyberSec Guru adds that as of December 7, it was not in CISA's Known Exploited Vulnerabilities catalog. TeamViewer is holding back the technical details for now and plans to add them to the bulletin later, once users have had time to update.

## Affected products and fixed versions

The bulletin lists TeamViewer Remote, TeamViewer Tensor and TeamViewer ONE as affected. TeamViewer DEX, Frontline and Engage are not affected. For the clients home users are most likely to have:

| Platform / client | Fixed version |
| --- | --- |
| Windows, macOS, Linux: Full Client, Host, QuickSupport, Portable | 15.84.7 |
| Windows ARM client | 15.84.7 |
| Android QuickSupport | 15.84.325 |
| Android Host | 15.84.326 |
| iOS QuickSupport | 15.84.419 |
| 15.64 (Windows 7 and 8) | 15.64.12 |
| 14.7 | 14.7.48883 |

The older 13.2 branch has separate fixed builds per platform, and Assist AR clients have their own version numbers, so check the bulletin if you use those. Developers who ship the TeamViewer Android SDK need to move to 15.84.316 and release a new build of their app.

## The server-side stopgap

Before users finish updating, TeamViewer has added a restriction on its side: unpatched devices will only accept connections from partners that have connected to them before. New partners can connect once the device is updated.

That keeps strangers out, but it does nothing about accounts that have connected in the past. The bulletin says plainly that this does not replace the update.

## What to do now

**Check your version.** On desktop, the version number is usually under Help, then About. Compare it with the table above. On a phone, check your app store for a pending update.

Update, and turn on automatic updates. That is TeamViewer's own recommendation. Download installers only from TeamViewer's site or an official app store, and skip any "patch" passed around in forums or chat groups.

**If you can't update yet, stop it.** The bulletin says to stop the TeamViewer applications and services on affected devices until the update is applied. Plenty of people install TeamViewer for a single support session and forget about it, and the Host version starts with the computer. If you haven't used it in months, uninstalling is simpler.

Don't hand out remote access to strangers. This flaw has nothing to do with scams directly, but fake support callers commonly ask victims to install remote access tools. If someone calls out of the blue and asks you to install software and read out an ID and password, hang up. As we noted in the [DoorDash data breach](/en/news/doordash-ai-data-breach/) story, leaked contact details are exactly what fuels those calls.

Check family devices too. If you set up TeamViewer to help a parent, that computer is likely sitting on an old version with nobody watching it.

One more point: a VPN encrypts traffic between you and the network. It can't patch a flaw in software running on your device, so it's no substitute for updating. The same applied to last month's [Windows VPN-related patches](/en/news/patch-tuesday-vpn-nov-2026/).

:::note
At the time of the bulletin, TeamViewer had not released technical details and had found no sign of exploitation. Check TeamViewer's security bulletin page for later updates.
:::
