---
title: "DoorDash Data Breach: Attackers Used AI Tools to Reach User Data"
description: DoorDash says attackers used automated AI tools to access names, emails, phone numbers and addresses. What was exposed, what wasn't, and what users should do.
date: 2026-12-06
section: news
category: security
key: doordash-ai-data-breach
image: /images/lib-20261204-03.jpg
sources:
  - title: Help Net Security — DoorDash breached by attackers using AI, user data accessed
    url: https://www.helpnetsecurity.com/2026/12/04/doordash-data-breach-ai-tools/
  - title: SecurityWeek — DoorDash User Information Compromised in AI-Assisted Attack
    url: https://www.securityweek.com/doordash-user-information-compromised-in-ai-assisted-attack/
faq:
  - q: Was my payment card exposed in the DoorDash breach?
    a: DoorDash says no full bank account information, payment card information or passwords were accessed. The exposed data is mainly contact details, so the bigger risk is phishing that uses your name, phone number and address.
  - q: Are Wolt and Deliveroo users affected?
    a: According to SecurityWeek, no. The affected users are in the US, Australia, Canada and New Zealand.
  - q: How did the attackers use AI?
    a: DoorDash has not said. It has only stated that the attackers used automated AI tools, and it has not identified who they are or what they wanted.
---

DoorDash has disclosed that attackers used AI tools to get into its systems and access user information. In a help center notice, the company wrote: "In November, we discovered that unauthorized actors used AI tools to gain access to information about our users."

Help Net Security and SecurityWeek both reported the disclosure on December 4. According to SecurityWeek, the attackers had access from October 22 to November 25, and DoorDash discovered the intrusion in November.

## What was accessed

For most affected users, the exposed data is contact information:

| Group | Data accessed |
| --- | --- |
| Customers | Name, email address, phone number, delivery address or drop-off location |
| A small subset of Dashers | The above, plus number of deliveries made or assigned, date of first delivery, and certain referral bonus amounts |

DoorDash says the following was **not** accessed: full bank account information, payment card information, passwords, and Dashers' government ID numbers or driver's license details.

Affected users are in the US, Australia, Canada and New Zealand. DoorDash also owns Wolt and Deliveroo and operates in more than 40 countries, but SecurityWeek reports that Wolt and Deliveroo were not affected.

Several things are still unknown. DoorDash has not said how many people were affected, though it says it notified them directly. It has no indication of who was behind the attack or why. And beyond the phrase "automated AI tools," neither report includes technical detail about how the attackers got in.

## How DoorDash responded

The company says it shut down the unauthorized access, opened an investigation, and patched the affected systems. It is still monitoring, has contacted law enforcement, and has brought in an outside cybersecurity firm.

DoorDash also plans to lean further on AI for defense. "We were already using AI to find and fix vulnerabilities," the company said. It says it has no evidence that the data has been used to cause harm.

## Why it matters

Leaked contact details are common in breach reports. What stands out here is that a large consumer platform named AI tools as the method in its own notice to users.

Help Net Security placed the DoorDash incident alongside other recent cases:

- On November 19, the European Commission said it had taken several applications offline after being hit by "an AI generated cyber campaign."
- Days later, Italy's CSIRT Italia and Switzerland's NCSC warned that autonomous AI agents were being used to break into organizations, including critical infrastructure operators.
- Canada's government reported unauthorized activity it believes involved AI-enabled tools, including a breach of NEXCOL, its online export controls system.

The reports don't link these incidents to one another, and the methods and responsible parties in each have not been publicly established.

## What DoorDash users should do

A name, phone number, email and home address are enough for a convincing scam. Someone who can greet you by name and mention your usual delivery address will sound a lot more like real customer support. DoorDash's own advice is to "be careful with emails, texts, and calls you weren't expecting," avoid clicking links in them, and not share passwords or sign-in codes with anyone.

A few practical steps:

- If a message claims to be from DoorDash about a refund or an order problem, don't use its link or call back the number it gives. Open the app yourself and go to the help section.
- Treat sign-in codes as yours alone. A caller asking you to "confirm" a code you just received is trying to take over your account.
- Your DoorDash password wasn't exposed, but if you reuse it on other sites, change it there. Reused passwords are what turn one breach into several.
- Dashers should expect scams themed around payouts or referral bonuses, since some of that data was accessed.
- Keep an eye on card statements anyway. Payment data wasn't accessed, according to DoorDash, but checking costs nothing.

A VPN wouldn't have changed anything here. The data sat on DoorDash's servers, and a VPN only protects the connection between your device and the network. Our guide on [what a VPN provider can and can't see](/en/guides/what-can-vpn-see/) covers where that protection starts and stops. The same applied to the recent [Foxconn breach](/en/news/foxconn-data-breach-whitearmor/).

:::note
As of the reports, DoorDash had not disclosed the number of affected users or identified the attackers, and its investigation is ongoing. Check DoorDash's help center for any updated notice.
:::
