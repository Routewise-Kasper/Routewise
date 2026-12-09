---
title: "December 2026 Patch Tuesday: 1,300+ Fixes, Exchange Still Open"
description: Microsoft's December 8 updates fix more than 1,300 flaws, none flagged as exploited, but the actively exploited Exchange zero-day is still unpatched.
date: 2026-12-10
section: news
category: security
key: patch-tuesday-december-2026
image: /images/lib-20261209-05.jpg
sources:
  - title: "SecurityWeek — Microsoft's December Patches Fix 1,300 Flaws but Not the Exchange Zero-Day"
    url: https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/
  - title: Ivanti — December 2026 Patch Tuesday
    url: https://www.ivanti.com/blog/december-2026-patch-tuesday
faq:
  - q: Do I need to update my home Windows PC right away?
    a: Soon, yes. SecurityWeek reports that none of the newly fixed flaws appear to have been exploited, so there's no need to panic, but the release is large and includes a Narrator bug that can bypass sign-in restrictions from the lock screen. Go to Settings, then Windows Update, check for updates and restart.
  - q: I use Outlook. Does the Exchange zero-day affect me?
    a: The flaw is in the Outlook Web Access component of Exchange Server Subscription Edition, so it's a job for organizations that run their own Exchange servers. Home users have nothing to install for it; if you use a work mailbox, your IT team handles it.
  - q: Why do reports give different totals?
    a: They count differently. SecurityWeek counts 1,329 Microsoft-specific CVEs, Ivanti counts 1,326 from Microsoft's December 8 release data, and some tallies also include third-party components such as browser engines.
---

Microsoft shipped its December Patch Tuesday updates on December 8. SecurityWeek's Eduard Kovacs counts more than 1,300 vulnerabilities in total, with 1,329 CVEs specific to Microsoft products: 811 in Windows, 220 in Office, more than 100 in SQL Server and 78 in developer tools. November's release fixed more than 1,000, including an Outlook zero-day that was already being exploited.

The headline number is big, but home users have less to worry about than it suggests. According to SecurityWeek, none of the newly fixed vulnerabilities appear to have been exploited. The one that attackers are using right now, in Exchange Server, didn't get a patch this month.

## What's in the release

Ivanti's breakdown of Microsoft's data puts the total at 1,326 CVEs: 105 rated Critical and 1,221 rated Important. Elevation of privilege (563) and remote code execution (394) account for most of them. Among the Critical fixes, 38 are in Hyper-V, 11 in Excel and 6 in Visio. Exchange Server also gets four Critical remote code execution fixes, separate from the unpatched zero-day below.

Two flaws were publicly disclosed before the patches arrived. Neither is flagged as exploited, and Microsoft rates both "exploitation less likely."

| CVE | Component | What it allows |
| --- | --- | --- |
| CVE-2026-135312 | Windows Narrator | An attacker with physical access can bypass sign-in restrictions from the lock screen and run code as the sign-in account. Requires the Microsoft account sign-in option. |
| CVE-2026-20961 | Entra Connect | An authenticated attacker can escalate privileges. |

The Narrator bug needs hands on your device, so it can't be triggered over the internet. If your laptop travels or your office PC sits where others can reach it, that's a reason to install this month's update sooner.

## The Exchange zero-day is still unpatched

CVE-2026-145693 affects Outlook Web Access in Exchange Server Subscription Edition. Ivanti lists it at CVSS 9.3, and CISA added it to its Known Exploited Vulnerabilities catalog on December 7. Microsoft hasn't released a fix or given a date for one.

Until a patch exists, mitigation is the only option. Ivanti's notes say Microsoft has re-enabled a temporary mitigation, and servers where admins removed an earlier mitigation after July's update won't get it back automatically, so each server needs checking. Servers that can't use the automatic mitigation service can apply it by hand with Microsoft's EOMT script. Known side effects include broken OWA calendar printing and inline images that may not display. Exchange 2016 and 2019 won't receive a fix, and Microsoft advises treating them as permanently vulnerable.

The other exploited flaw, CVE-2026-139934 in Azure API Management (CVSS 9.8 per Ivanti), was patched before Patch Tuesday. SecurityWeek reports attackers used it against several organizations, including Norwegian energy companies. Ivanti points out that patching doesn't undo credential theft, so exposed instances should be checked for compromise and have their secrets rotated.

## What home users should do

1. Open Settings, then Windows Update, select "Check for updates," install and restart. The Narrator fix comes with the standard cumulative update.
2. Update Office. Most installs update on their own, but you can trigger it from File, then Account, then Update Options in any Office app. Treat spreadsheet attachments from strangers with suspicion either way.
3. Update your browser separately. Per Ivanti, Chrome 158 fixed 21 critical issues in its December 1 release. Chrome and Edge both show the current version on their About page.

While you're at it, check programs that run in the background with broad permissions, like remote access tools and VPN clients. TeamViewer patched a CVSS 10.0 flaw earlier this month; our [TeamViewer update guide](/en/news/teamviewer-critical-flaw-tv-2026-1017/) lists the fixed versions, and our [remote access safety guide](/en/guides/remote-access-safety/) covers safer settings. Last month's patches also touched Windows' built-in VPN components, covered in [the November Patch Tuesday VPN fixes](/en/news/patch-tuesday-vpn-nov-2026/).

## Priorities for admins

Ivanti's suggested order: confirm the Exchange SE mitigation on every server and plan separately for Exchange 2016 and 2019; hunt for compromise on Azure API Management Classic-tier instances; update Entra Connect sync servers through the Entra Connect installer or auto-upgrade, since Windows Update won't deliver that fix; then move to Hyper-V hosts, the four Critical Exchange fixes, Excel and Visio.

SecurityWeek also notes that Microsoft's December release notes mention exploitation of both the Exchange and Azure flaws, while the original advisories didn't appear to have been updated yet. If you own patching, keep an eye on those advisory pages this week.
