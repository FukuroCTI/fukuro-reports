# Fukuro Triage Report

- **Indicator:** `jtexpressepa[.]vip` (domain)
- **Verdict:** SUSPICIOUS (score -34)
- **Generated:** 2026-12-29 21:21 UTC
- **Analysed and published by:** L
- **Sharing:** TLP:CLEAR (published publicly)
- **Impersonates:** J&T Express
- **Resolves to:** `104[.]21[.]79[.]118`

## Why this verdict

- Analyst confirmed this is a suspected phishing domain impersonating J&T Express. This was a human decision, not detected automatically
- VirusTotal: 18 engine(s) flag this as malicious
- Google Safe Browsing: flagged (SOCIAL_ENGINEERING)
- Cloudflare security DNS blocks this domain (malware or phishing category)
- LeakIX: 600 exposed service(s) and 128 leak(s) indexed on this IP. Context, not a verdict on this indicator
- AbuseIPDB: no abuse reports on record
- RDAP: domain registered 31 days ago (fairly new)
- .vip is a TLD commonly used for throwaway phishing domains
- Impersonation: jtexpressepa[.]vip contains "jtexpress" but is not an official J&T Express domain (jtexpress.my).
- The server answered only "not found" (HTTP 404), so no page was seen. Such pages are often shown only to people who open the full link they were sent
- It is one of at least 13 names of the form jtexpresse??.vip that share the same pair of Cloudflare name servers. Google Safe Browsing flagged all 13 when they were checked on 2026-12-30
- Other names of this group were scanned on urlscan.io with the path /phbg/, which also answered "not found"
- It was opened from the sandbox as a phone too, with seven different paths. Every one answered "not found"

The score is a transparent rule-based sum of the findings above, not an analyst judgment.

## Where the link goes

| Hop | URL | Result | Server IP |
| --- | --- | --- | --- |
| 1 | `hxxps://jtexpressepa[.]vip/` | HTTP 404 | `172[.]67[.]170[.]134` |

Final destination: `hxxps://jtexpressepa[.]vip/`

## Evidence

![Evidence 1](evidence-1.png)

## Seen elsewhere

- **VirusTotal** already has a record of it (seen or scanned before). 18 engines flagged it as malicious at the time of this check.

## TTPs

Tactics, techniques and procedures, mapped to MITRE ATT&CK. Each row is backed by something that was observed.

| Tactic | Technique | ID | Procedure |
| --- | --- | --- | --- |
| Resource Development | Acquire Infrastructure: Domains | T1583.001 | A domain that imitates J&T Express |

## Intrusion analysis

Event: Suspected phishing domain impersonating J&T Express (jtexpressepa[.]vip, 2026-12-29).

Confidence is High when the finding was observed directly, and Medium or Low when it is an assessment. Unknown means it could not be determined.

![Diamond model](diamond.svg)

| Feature | Aspect | Finding | Confidence |
| --- | --- | --- | --- |
| Adversary | Identity | Unattributed | Unknown |
| Adversary | Operator or customer | Unknown. Nothing shows whether the operator built the kit or bought it | Unknown |
| Adversary | Likely motivation | Unknown. The server only answered "not found", so no page was seen | Unknown |
| Capability | Lure | Suspected phishing domain impersonating J&T Express | Medium |
| Capability | ATT&CK techniques | T1583.001 | Medium (assessed) |
| Infrastructure | Lure domain | jtexpressepa[.]vip, registered 31 days ago | High |
| Infrastructure | Infrastructure type | Type 1 (likely): newly registered, so probably bought by the adversary | Medium (assessed) |
| Infrastructure | Hosting | 104[.]21[.]79[.]118 (AS13335 Cloudflare, Inc., US) | High |
| Infrastructure | Independently flagged by | Google Safe Browsing, Cloudflare security DNS | High |
| Victim | Persona | Likely users of J&T Express. No victim and no delivery was observed | Low (assessed) |
| Victim | Target assets | Unknown. No password or code form was observed | Unknown |
| Victim | Real individuals | None identified or recorded here | Unknown |

| Meta-feature | Value |
| --- | --- |
| Timestamp | Analysed 2026-12-29. The domain was registered about 2026-11-28 |
| Phase | Resource development: a lookalike domain was registered (observed). The server answers, but no page and no delivery to a victim was observed |
| Result | Unknown. This tool cannot see whether anyone was deceived |
| Direction | None observed yet |
| Methodology | Suspected phishing domain, its page hidden or removed when checked, using a lookalike domain |
| Resources | A recently registered domain, hosting at AS13335 Cloudflare |
| Social-political axis | An unknown actor who registered a name that copies J&T Express (intent assessed, not observed) |
| Technology axis | A lookalike domain whose server only answers "not found" |

Where to pivot next:

- Find other domains on 104[.]21[.]79[.]118 (reverse IP: Censys, Shodan, VirusTotal relations)
- Look for other lookalikes of J&T Express registered recently (certificate transparency: search crt.sh for the brand name)
- Check jtexpressepa[.]vip on urlscan.io and VirusTotal for sibling domains and related pages

What is not known:

- Who the adversary is
- Whether anyone was deceived, and how many
- What the page does. It could not be loaded, so capability details are limited
- Which phishing kit or toolset was used

## Indicators (defanged)

| Type | Value | Use |
| --- | --- | --- |
| domain | `jtexpressepa[.]vip` | Block |
| ipv4 | `104[.]21[.]79[.]118` | Context, review first |
| url | `hxxps://jtexpressepa[.]vip/` | Block |
| ipv4 | `172[.]67[.]170[.]134` | Context, review first |

## Recommended actions

1. Block the domain at the mail gateway, DNS and proxy.
2. Search mail, SMS and proxy logs for links to this domain, including longer paths: the front page only answers "not found".
3. Tell users to check parcels only in the official app or site.
