---
title: "Remote Access Software Safety: Settings, Scams and Recovery"
description: How remote access apps connect to your computer, which settings lock them down, how tech support scams use them, and what to do if you gave a scammer access.
date: 2026-12-09
section: guides
category: privacy
key: remote-access-safety
image: /images/lib-20261129-01.jpg
faq:
  - q: I gave a scammer remote access to my computer. What should I do first?
    a: Close the remote app and disconnect from the internet, then call your bank or card provider. After that, change important passwords from a different device, remove anything the scammer had you install, run a full security scan, and consider resetting the computer.
  - q: Is my computer safe once the remote session ends?
    a: Not necessarily. During the session the other person could install another remote tool, set a permanent password or turn on unattended access. Check installed programs and your remote app's access settings, and change any passwords that may have been exposed.
  - q: Does a VPN stop someone from controlling my computer remotely?
    a: No. A VPN encrypts traffic between you and the network. If you hand over your ID and password, you have approved the connection, and a VPN cannot block it. Tight app settings and refusing unsolicited help are what protect you.
---

Remote access apps such as TeamViewer, AnyDesk, Chrome Remote Desktop and Windows Quick Assist let you fix a parent's printer from another city or look at a coworker's error message without walking over. Scammers like them for the same reason. A caller claims to be from tech support, asks you to install an app and read out a code, and a few minutes later someone else is moving your mouse.

This month's [TeamViewer critical vulnerability](/en/news/teamviewer-critical-flaw-tv-2026-1017/) showed a second risk: the software itself can have serious bugs. This guide starts with how these apps work, then covers the settings worth changing, ground rules for helping family, how to recognize a remote access scam, and what to do if you already let a stranger in. Menu names differ between apps, so check your app's settings page for the exact option.

## How remote access apps connect to your computer

Most consumer remote access tools work in a similar way. The app on the computer being controlled connects out to the vendor's servers and gets a device ID. The person helping you types that ID into their copy of the app, and the vendor's servers match the two devices and relay data when a direct connection isn't possible.

The ID is like a street address. Plenty of people might know it. What actually opens the door is the credential, and there are three common kinds:

- A temporary password that the app generates and changes regularly or on restart. You read it out during a support call and it stops working later.
- A permanent password (sometimes called a personal or fixed password) that you choose. It stays the same until you change it, which is convenient and also means anyone who learns it can connect.
- Account-based access, where the device is assigned to your account with the vendor and anyone signed in to that account can connect without typing a password.

Once a session is open, the other person sees your whole screen, controls the keyboard and mouse, and in most apps can transfer files. Remote control is close to letting someone sit in your chair. Your open banking tab, your email, chat apps and any one-time codes that pop up on screen are all visible to them. Every setting and rule below follows from that: the questions are who holds the credential and how long it stays valid.

## Attended support vs. unattended access

People use these tools in two different ways, and the risks are not the same.

| | Attended support | Unattended access |
| --- | --- | --- |
| Typical use | A relative calls and you connect to help | You connect to your own home or office PC |
| Someone at the controlled PC? | Yes, they can watch what happens | Usually not |
| Credential | Temporary password, or the user clicks "Allow" | Permanent password or account access |
| Main risk | Being talked into opening the door | A permanent password that is guessed or leaked |

With attended support, the weak point is the person. A scammer's whole goal is to get you to hand over the ID and temporary password yourself. With unattended access, the weak point is the credential. In a post on its community forum, TeamViewer lists three problems with permanent passwords: they can be guessed, especially when they aren't complex; they lack built-in protection against unauthorized connection attempts; and a single leaked password exposes the device and its data.

So the defenses differ. For attended support, control who can ask you to open the door. For unattended access, replace the single password with something harder to misuse.

## Settings that lock down the controlled computer

These are roughly in order of how much they help a typical home user.

Close it when you aren't using it, and uninstall it if you rarely do. An app that starts with the computer and runs in the background is an open entry point all the time. If you only help a parent a few times a year, turn off launch at startup on their machine, or install the app when it's needed and remove it afterwards.

Install updates promptly. The TeamViewer flaw scored 10.0 on the CVSS scale, and the fix was a new version. Software that decides who can control your computer deserves faster updates than most. The same goes for Windows itself; see our note on [November's Windows VPN patches](/en/news/patch-tuesday-vpn-nov-2026/).

For long-term access, don't rely on one permanent password. If you need to reach a home computer while you're away, use account-based access and add a second check. TeamViewer's own guidance describes two options:

- Easy Access assigns the device to your account, so connecting depends on signing in to that account, which you can protect with two-factor authentication.
- Two-factor authentication for connections sends a push notification to your phone each time someone tries to connect, and you approve or deny it. A leaked permanent password is not enough on its own.

Other apps have similar ideas under different names, such as requiring the computer's Windows or macOS login, setting a separate access password, or allowing only specific accounts to connect. Go through anything labeled security, access or permissions in your app's settings.

Protect the vendor account too. Once you use account-based access, the account becomes the key. Give it a unique password, turn on two-factor authentication, and check the list of devices assigned to it now and then. Remove anything you don't recognize.

If you must use a permanent password, make it long and use it nowhere else. A birthday or phone number is easy to guess, and a password reused from another site can be tried against your remote app after that site leaks.

## Ground rules for helping family

If you set up remote access on a parent's or grandparent's computer, a few minutes agreeing on rules saves a lot of cleanup later.

- Remote sessions only start when they contact you. Nobody calls them out of the blue to fix the computer.
- The ID and password go only to you, over a phone number or chat you already use with each other.
- They can close the app window or unplug the network cable at any time during a session. It won't damage anything.
- One simple rule covers most scams: if a stranger calls and asks them to install an app, read out a code or share their screen, hang up and call you.

If the app can show a confirmation prompt on the controlled computer before each connection, turn it on so your relative always sees the request and clicks to accept it.

## How tech support and remote access scams work

Victoria Police in Australia describes the typical pattern. The caller says they are from an internet or phone company and that your device or connection has a technical problem they need to fix. They ask for remote access, and may also ask you to buy software to "fix" the issue or to give card details. Once connected, they can take account details, files and passwords.

Microsoft's support page on tech support scams gives a few facts you can check a caller against:

- Microsoft's error and warning messages don't include a phone number.
- Microsoft doesn't make unsolicited calls to offer tech support or ask for personal or financial information.
- Microsoft won't ask you to pay for support in cryptocurrency or gift cards.

The pretext changes with the season: a refund you're owed, a subscription about to renew, an account that will be locked. These signs together are a strong warning:

1. They contacted you, rather than you finding the support number yourself.
2. They push urgency, saying you'll be charged or lose access unless you act now.
3. They want you to install a remote app or share your screen and read out an ID, password or code.
4. A web pop-up or alarm sound tells you to call a number right away.

The response is simple. Hang up. Close the pop-up; if the mouse can't close it, press Alt+F4 to close the browser and restart if needed. Then contact the company through a number or app you find yourself. Recent incidents like the [DoorDash breach](/en/news/doordash-ai-data-breach/) and the [Foxconn breach claims](/en/news/foxconn-data-breach-whitearmor/) involved names and contact details, which is exactly the material scammers use to sound convincing. A caller who knows your name or a recent order is not proof they are genuine.

## What to do if you gave a scammer remote access

If someone you don't know has already been on your computer, act quickly and handle money first, then the device. These steps combine the advice from Victoria Police and Microsoft.

1. Disconnect. Close the remote app and take the computer offline (unplug the cable or turn off Wi-Fi) so they can't reconnect.
2. Call your bank and card provider. Tell them the computer was remotely accessed, and ask whether to freeze cards or change payment credentials. If you already paid, ask about disputing the charge.
3. Change passwords from a different, trusted device. Start with banking, payment apps and your main email, then any account you used during the session or saved in that browser. Turn on two-factor authentication wherever you can. Don't do this on the affected computer until it has been cleaned.
4. Clean up the computer. Uninstall anything the scammer had you install, look for extra remote access programs, and check your existing remote app for a new permanent password, an unfamiliar linked account or unattended access. Then run a full scan with your built-in security software and install pending updates.
5. Consider a reset. Microsoft suggests resetting the device if a scammer had remote access, especially if suspicious messages keep appearing. Victoria Police also suggests saving important files to external storage first, then doing a factory reset, or having an IT professional check the device. Copy documents and photos, not programs.
6. Report it. Contact local police if money was lost or the situation is urgent, and report it to your country's scam reporting service (Australia has Scamwatch, for example). Microsoft also asks people to report tech support scams to it, even when the caller didn't claim to be from Microsoft. Keep call logs, payment records and the name of any app you installed.

For a while afterwards, be wary of anyone offering to "recover" your lost money for a fee or asking you to install another app. That is a common follow-up approach.

## Common misunderstandings

"A VPN stops people from controlling my computer." A VPN encrypts the traffic between you and the network, which matters on shared Wi-Fi (see our [public Wi-Fi safety tips](/en/tips/public-wifi-safety/)). If you give out your ID and password, you approved the connection. A VPN can't block it, and it can't fix bugs in the remote app either.

"My antivirus didn't flag anything, so it's fine." Scammers usually have you install legitimate remote access software, which isn't malware. Security software has no reason to warn you. The decision about who to let in is yours.

"They only looked at my screen." One-time codes, chats and autofilled logins that appeared on screen should be treated as exposed.

"The temporary password expires, so I'm safe once they disconnect." During the session they could install a second remote tool or set a permanent password on yours. Go through the clean-up steps above.

Remote access is a useful tool. The risk comes down to who holds the key and how long the door stays open. If a stranger is the one offering to hold it, the answer is no.
