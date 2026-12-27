# Fukuro Triage Report

- **Indicator:** `hxxps://tng-pocket-claim[.]vxm-my[.]com/` (url)
- **Verdict:** MALICIOUS (score -7)
- **Generated:** 2026-12-03 11:45 UTC
- **Corrected:** 2026-12-28. An earlier version said Spamhaus lists the server's IP address. That was a refused lookup, not a listing, so the line was removed and the score changed from -9 to -7. The verdict is the same.
- **Sharing:** TLP:CLEAR (published publicly)
- **Impersonates:** Touch 'n Go
- **Resolves to:** `172[.]67[.]216[.]152`

## Why this verdict

- Analyst confirmed this is a phishing page impersonating Touch 'n Go. This was a human decision, not detected automatically
- LeakIX: 600 exposed service(s) and 125 leak(s) indexed on this IP. Context, not a verdict on this indicator
- urlscan.io: publicly scanned 1 time(s) before
- Unusually many hyphens in the hostname
- Impersonation: vxm-my[.]com contains "tng" but is not an official Touch 'n Go domain (touchngo.com.my).
- Followed the page's continue link to hxxps://tng-pocket-claim[.]vxm-my[.]com/login[.]php
- The next page asks for a phone number to send a Telegram login code while imitating Touch 'n Go

The score is a transparent rule-based sum of the findings above, not an analyst judgment.

## Where the link goes

| Hop | URL | Result | Server IP |
| --- | --- | --- | --- |
| 1 | `hxxps://tng-pocket-claim[.]vxm-my[.]com/` | HTTP 200 | `104[.]21[.]75[.]71` |

Final destination: `hxxps://tng-pocket-claim[.]vxm-my[.]com/`

## Landing page

- **Title:** Touch 'n Go Rewards
- **Title:** Touch 'n Go Rewards
- **Password field:** No

## Page after continue

- **How it was found:** a continue link on the landing page
- **URL:** `hxxps://tng-pocket-claim[.]vxm-my[.]com/login[.]php`
- **Title:** Touch 'n Go Rewards
- **Password field:** No
- **Phone number field:** Yes (the page mentions Telegram)
- **Asks for a phone number and a one-time code:** Yes

## Evidence

![Evidence 1](evidence-1.png)

## TTPs

Tactics, techniques and procedures, mapped to MITRE ATT&CK. Each row is backed by something that was observed.

| Tactic | Technique | ID | Procedure |
| --- | --- | --- | --- |
| Initial Access | Phishing: Spearphishing Link | T1566.002 | A phishing link |
| Resource Development | Acquire Infrastructure: Domains | T1583.001 | A domain that imitates Touch 'n Go |
| Reconnaissance | Phishing for Information: Spearphishing Link | T1598.003 | The page asks for a Telegram phone number (on the page after continue) |

## Intrusion analysis

Event: Phishing impersonating Touch 'n Go (vxm-my[.]com, 2026-12-03).

Confidence is High when the finding was observed directly, and Medium or Low when it is an assessment. Unknown means it could not be determined.

![Diamond model](diamond.svg)

| Feature | Aspect | Finding | Confidence |
| --- | --- | --- | --- |
| Adversary | Identity | Unattributed | Unknown |
| Adversary | Operator or customer | Unknown. Nothing shows whether the operator built the kit or bought it | Unknown |
| Adversary | Likely motivation | Financial: theft of account credentials | Medium (assessed) |
| Capability | Lure | Page that asks for a Telegram phone number impersonating Touch 'n Go | High |
| Capability | ATT&CK techniques | T1566.002, T1583.001, T1598.003 | Medium (assessed) |
| Infrastructure | Lure domain | vxm-my[.]com | High |
| Infrastructure | Infrastructure type | Type not determined: adversary-owned or compromised, this cannot be told apart | Unknown |
| Infrastructure | Hosting | 172[.]67[.]216[.]152 (AS13335 Cloudflare, Inc., US) | High |
| Victim | Persona | Customers of Touch 'n Go in Malaysia | High |
| Victim | Target assets | Telegram account access: the page asks for a phone number, and a login code is the usual next step | Medium (assessed) |
| Victim | Real individuals | None identified or recorded here | Unknown |

| Meta-feature | Value |
| --- | --- |
| Timestamp | Analysed 2026-12-03 |
| Phase | Delivery: the link is presented to the victim; Exploitation: the victim is asked for a Telegram phone number (form observed, on the page after continue); Actions on objectives: credential theft for fraud or account takeover (assessed) |
| Result | Unknown. This tool cannot see whether anyone was deceived |
| Direction | Adversary to victim |
| Methodology | Phishing: phone number and one-time code capture, using a lookalike domain |
| Resources | A domain, hosting at AS13335 Cloudflare |
| Social-political axis | A financially motivated actor targeting users of a Malaysian brand (assessed, low confidence) |
| Technology axis | A link lure leading to a phone and code capture page hosted at AS13335 Cloudflare |

Where to pivot next:

- Find other domains on 172[.]67[.]216[.]152 (reverse IP: Censys, Shodan, VirusTotal relations)
- Look for other lookalikes of Touch 'n Go registered recently (certificate transparency: search crt.sh for the brand name)
- Check vxm-my[.]com on urlscan.io and VirusTotal for sibling domains and related pages

What is not known:

- Who the adversary is
- Whether anyone was deceived, and how many
- Which phishing kit or toolset was used

## Indicators (defanged)

| Type | Value | Use |
| --- | --- | --- |
| url | `hxxps://tng-pocket-claim[.]vxm-my[.]com/` | Block |
| ipv4 | `172[.]67[.]216[.]152` | Context, review first |
| domain | `tng-pocket-claim[.]vxm-my[.]com` | Block |
| ipv4 | `104[.]21[.]75[.]71` | Context, review first |
| url | `hxxps://tng-pocket-claim[.]vxm-my[.]com/login[.]php` | Block |

## Recommended actions

1. Keep the message and attachment quarantined. Do not release.
2. Search mail logs for other recipients of the same sender, subject or hash.
3. Block the indicators marked for blocking at the gateway, proxy and EDR.
4. If anyone opened it, isolate that host and reset their credentials.
5. Share the indicators to MISP or OpenCTI using the exports.
6. Report the page to Touch 'n Go's abuse or fraud team and to MyCERT (Cyber999) for takedown.
7. Submit the URL to Google Safe Browsing and VirusTotal so browsers and scanners start blocking it.
