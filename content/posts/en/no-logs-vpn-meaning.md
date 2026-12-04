---
title: "What Does No-Logs VPN Mean? What Providers Still Keep"
description: No-logs has no standard definition. Learn the log types, why VPNs keep some records, what audits and RAM-only servers prove, and policy wording to watch.
date: 2026-12-05
section: guides
category: privacy
key: no-logs-vpn-meaning
image: /images/lib-20261204-01.jpg
affiliate: true
faq:
  - q: Does a no-logs VPN store nothing at all?
    a: Usually not. Most providers use no-logs to mean they don't keep browsing activity or data that ties traffic back to you. Account details, payment records and anonymous usage statistics are typically still kept. The privacy policy is what defines it.
  - q: If a VPN passed a third-party audit, is it safe to trust?
    a: An audit is useful evidence that, during the audit period and within its scope, the systems matched the policy. It can't cover changes made afterwards and may not cover every server, so check the report's date and scope.
  - q: What can I do myself to reduce what gets logged?
    a: Stick to HTTPS sites, use split tunneling so domestic traffic skips the VPN, keep personal details off your VPN account, and pay attention to browser extensions and logged-in accounts, which often know more than the VPN does.
---

Almost every VPN homepage says "no logs." The phrase has no industry-wide definition, though, and nobody checks each provider's claim on your behalf. Two services can both say no-logs while meaning very different things: one keeps no record of your real IP address at all, the other just skips recording which sites you visit and still stores connection times and data usage.

Our earlier guide, [Can your VPN see your browsing history?](/en/guides/what-can-vpn-see/), covered what a provider can see technically. This one goes a step further. When a VPN says it doesn't log, what exactly is it leaving out, what is it probably still keeping, and how can you judge the claim from the outside?

## Breaking "logs" into types

A log is a record a server writes automatically as it runs. A VPN server handles a huge number of connections every day, so if it recorded everything, it would collect a lot. Sorted by sensitivity, the records fall into roughly four groups.

**Activity logs** (also called usage logs). Which domains you visited, when, and what you downloaded. This is essentially a browsing history, and it is the category privacy hinges on. When a provider advertises no-logs, this is the first thing it's promising not to keep.

**Connection logs.** When you connected, for how long, which server you used and how much data moved. Sometimes they also include your real IP address and the internal VPN address you were assigned. Any one of these items says little on its own. Put your real IP next to a connection timestamp, though, and traffic leaving a given server at a given time can be traced back to a specific home connection or phone number.

**Aggregate statistics.** Things like "the Tokyo server peaked at 70% load tonight" or "users in one country average two hours of connection a day." These don't point to any individual, and providers use them to add capacity and balance routes.

**Account and payment data.** Your email address, order numbers, payment method and plan expiry date. These usually aren't called logs at all, which means they sit outside the no-logs promise. People often miss this. A VPN that doesn't record your browsing can still know who paid for the account.

Laid out this way, it's easy to see where no-logs claims diverge. Mostly it comes down to the second group: whether the real IP is stored, whether timestamps are precise to the second or rounded to the day, and how long any of it is kept.

## Why providers keep some records

Keeping nothing at all sounds ideal. Running a network service, though, depends on a few kinds of record.

**Device limits.** If a plan allows a set number of devices online at once, the server has to know how many connections an account has right now. That only takes a live counter that can be cleared when you disconnect, but it is still a record.

**Abuse handling.** If someone uses a server to blast spam or launch attacks, other websites may block that whole IP range and ordinary users lose access too. To deal with it, a provider needs to at least see, in the moment, which connection the abnormal traffic is coming from.

**Troubleshooting and routing.** Spotting a sudden rise in failed connections in one region, or an overloaded server, takes statistics. Crash reports sent by the app after it fails belong here too.

**Billing.** Knowing when a plan expires and whether a payment went through is part of providing the service.

So the more useful questions are whether what's kept can be linked to you, how long it's kept, and whether the provider spells this out in its policy.

## No-logs vs. zero-logs

English-language VPN coverage uses two terms that often get blurred together.

- **No-logs** usually means a promise not to store sensitive information that identifies users. In practice that covers activity logs and connection logs tied to identity, while still allowing anonymous statistics and account data.
- **Zero-logs** is the stricter-sounding claim: no connection records are kept at all, or they exist only briefly in memory.

Neither term has a fixed standard. Some providers put zero-logs on the homepage while their policy lists several data points they retain. Others only say no-logs but describe in detail what they keep and for how long. The wording in the policy tells you far more than which label made it onto the homepage.

## What evidence a provider can offer

You can't log in to a provider's servers to see what's on the disks, so you're left with outside signals. Each one is useful within limits.

### Third-party audits

A provider hires an accounting firm or security company to inspect server configurations, code and internal processes, then publishes the report or a summary. This is one of the more common forms of evidence.

When reading an audit, check three things:

1. **Date.** An audit reflects the state of things during that period. A report from two or three years ago doesn't cover system changes since then.
2. **Scope.** Did it cover the whole server fleet or a sample? Only the VPN servers, or internal databases and logging systems as well?
3. **How much is public.** A full report usually explains the method and any issues found. A one-page summary tells you less.

Keep the limitation in mind: an audit shows that what the auditors saw matched the policy at the time. It can't vouch for the future.

### RAM-only servers

Some providers run servers entirely in memory (RAM), with nothing written to a hard drive. When the machine loses power or restarts, whatever was in memory is gone. The point is that even if someone physically takes the hardware, there's no stored history to read.

This addresses whether data sits on a disk. It doesn't address whether data was being sent somewhere else while the server was running. Treat RAM-only infrastructure as a plus to weigh alongside the policy and audits.

### Transparency reports and track record

Some providers publish regular transparency reports listing how many legal or law enforcement data requests they received and how they responded. A report stating that a request couldn't be fulfilled because the data didn't exist carries more weight than homepage copy.

A provider's history matters as well: whether it has had security incidents and how openly it explained them afterwards. Searching for the provider's name plus "security incident" or "data request" will turn up reporting; check that the sources are credible.

### Where the company is registered

A provider's legal home determines which country's laws it follows, including any mandatory data retention rules and the conditions under which it must hand data over. These rules vary widely and change over time. If your decision depends on them, check the current law in the relevant jurisdiction yourself.

## Policy wording that's easy to skim past

Our earlier guide listed six questions to ask a privacy policy. Here are some phrasings that tend to slip by.

**How "personally identifiable information" is defined.** A policy may say it doesn't collect personally identifiable information. Read on to see the definition. If IP addresses aren't included, "we don't collect PII" and "we store your real IP" can both be true.

**"Anonymized" and "aggregated."** Aggregate stats are fine. What matters is how long the raw data is kept before it's aggregated. "Raw data is aggregated and deleted within 24 hours" tells you much more than "we use aggregated data."

**"May," "where necessary," "for a limited period."** These words leave room. "We may retain connection timestamps for as long as operationally required" doesn't actually tell you how long.

**Third-party services.** Analytics, crash reporting and support chat tools built into the website and app each handle data in their own way. If the policy mentions third-party analytics, look for an opt-out in the app's settings.

**Mismatches with the homepage.** A homepage that says zero-logs paired with a policy listing connection times and data volumes is worth noting.

If something is vague, ask support to explain in writing what's stored and for how long. How specific the answer is tells you something too.

## Common misconceptions

**"No logs means anonymous."** A VPN that keeps no records is one less party holding your history. Your logged-in accounts, browser extensions, cookies and browser fingerprint can still identify you.

**"Any VPN that logs anything is a no-go."** Short-lived connection counters and anonymous statistics have limited privacy impact and are part of running a service. The red flags are long-term storage of real IPs and browsing records, or a policy that won't say what it keeps.

**"A free no-logs VPN is just as dependable."** Servers cost money to run. The privacy policy usually hints at where a free product's revenue comes from, such as advertising partners or data analytics. Recent reports of [free VPN extensions accused of harvesting AI chats](/en/news/free-vpn-extension-ai-prompts/) show why that question is worth asking.

**"If the VPN doesn't log, my ISP doesn't know either."** Your internet provider can still see that you're connected to a VPN server, when, and how much data is moving. A misconfigured setup can also leak DNS queries; [what is a DNS leak](/en/guides/dns-leak/) shows how to test for that.

## What you can do yourself

However good a policy looks, it's still a promise. Handing over less data in the first place is up to you:

- Use split tunneling. Domestic sites connect directly without passing through the VPN server, so the provider has nothing to see for that traffic. [Smart mode vs. global mode](/en/guides/smart-vs-global-mode/) explains how it works.
- Keep personal details off your account. Skip optional fields, and consider an email address you only use for subscriptions.
- Check for HTTPS, so page content stays encrypted as it passes any intermediate server.
- Turn off diagnostics you don't need. If the app has toggles for usage data or crash reports, switch off the ones you don't want.
- Revisit the policy when it changes, and look at which clauses were updated.

## The short version

No-logs usually means a provider doesn't keep browsing activity or connection data that can be tied to you. Account details, payment records and anonymous statistics generally fall outside that promise. To judge a provider, set the homepage slogan aside, read what the policy says is kept and for how long, and then look at outside signals like audits, RAM-only servers and transparency reports. For the rest of the buying checklist, see [how to choose a VPN](/en/guides/how-to-choose-vpn/).

We use [Hi快VPN (HiFast)](/go/hifast) day to day. On the account side, an account is created automatically the first time you open the app, and you can buy a plan without registering. If you bind an email, it becomes your account and unlocks a 2-hour free trial. In the default smart mode, domestic traffic connects directly instead of passing through the VPN server. For questions about data handling, the in-app support team can help. Check the official site for current pricing.
