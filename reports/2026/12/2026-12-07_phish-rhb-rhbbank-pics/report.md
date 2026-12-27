# Fukuro Triage Report

- **Indicator:** `hxxps://rhbbank[.]pics/` (url)
- **Verdict:** MALICIOUS (score -7)
- **Generated:** 2026-12-07 00:15 UTC
- **Corrected:** 2026-12-28. An earlier version said Spamhaus lists the server's IP address. That was a refused lookup, not a listing, so the line was removed and the score changed from -9 to -7. The verdict is the same.
- **Sharing:** TLP:CLEAR (published publicly)
- **Impersonates:** RHB
- **Resolves to:** `104[.]21[.]79[.]30`

## Why this verdict

- Analyst confirmed this is a phishing page impersonating RHB. This was a human decision, not detected automatically
- VirusTotal: 1 engine(s) flag this as malicious
- LeakIX: 600 exposed service(s) and 138 leak(s) indexed on this IP. Context, not a verdict on this indicator
- AbuseIPDB: no abuse reports on record
- RDAP: domain registered only 27 day(s) ago
- urlscan.io: publicly scanned 1 time(s) before
- Impersonation: rhbbank[.]pics contains "rhbbank" but is not an official RHB domain (rhbgroup.com).
- Followed the page's continue link to hxxps://rhbbank[.]pics/index[.]html

The score is a transparent rule-based sum of the findings above, not an analyst judgment.

## Where the link goes

| Hop | URL | Result | Server IP |
| --- | --- | --- | --- |
| 1 | `hxxps://rhbbank[.]pics/` | HTTP 200 | `172[.]67[.]168[.]237` |

Final destination: `hxxps://rhbbank[.]pics/`

## Landing page

- **Title:** Home | RHB BANK BHD
- **Title:** Home | RHB BANK BHD
- **Password field:** No

## Page after continue

- **How it was found:** a continue link on the landing page
- **URL:** `hxxps://rhbbank[.]pics/index[.]html`
- **Title:** Home | RHB BANK BHD
- **Password field:** No

## Evidence

![Evidence 1](evidence-1.png)

## Seen elsewhere

- **VirusTotal** already has a record of it (seen or scanned before). 1 engine flagged it as malicious at the time of this check.

## TTPs

Tactics, techniques and procedures, mapped to MITRE ATT&CK. Each row is backed by something that was observed.

| Tactic | Technique | ID | Procedure |
| --- | --- | --- | --- |
| Initial Access | Phishing: Spearphishing Link | T1566.002 | A phishing link |
| Resource Development | Acquire Infrastructure: Domains | T1583.001 | A domain that imitates RHB |

## Intrusion analysis

Event: Phishing impersonating RHB (rhbbank[.]pics, 2026-12-07).

Confidence is High when the finding was observed directly, and Medium or Low when it is an assessment. Unknown means it could not be determined.

![Diamond model](diamond.svg)

| Feature | Aspect | Finding | Confidence |
| --- | --- | --- | --- |
| Adversary | Identity | Unattributed | Unknown |
| Adversary | Operator or customer | Unknown. Nothing shows whether the operator built the kit or bought it | Unknown |
| Adversary | Likely motivation | Financial: theft of account credentials | Medium (assessed) |
| Capability | Lure | Phishing page impersonating RHB | Medium |
| Capability | ATT&CK techniques | T1566.002, T1583.001 | Medium (assessed) |
| Infrastructure | Lure domain | rhbbank[.]pics, registered 27 days ago | High |
| Infrastructure | Infrastructure type | Type 1 (likely): newly registered, so probably bought by the adversary | Medium (assessed) |
| Infrastructure | Hosting | 104[.]21[.]79[.]30 (AS13335 Cloudflare, Inc., US) | High |
| Victim | Persona | Customers of RHB in Malaysia | High |
| Victim | Target assets | Account credentials, assessed from the impersonated login. No form was observed | Low (assessed) |
| Victim | Real individuals | None identified or recorded here | Unknown |

| Meta-feature | Value |
| --- | --- |
| Timestamp | Analysed 2026-12-07. The domain was registered about 2026-11-10 |
| Phase | Delivery: the link is presented to the victim; Actions on objectives: credential theft for fraud or account takeover (assessed) |
| Result | Unknown. This tool cannot see whether anyone was deceived |
| Direction | Adversary to victim |
| Methodology | Phishing, using a lookalike domain |
| Resources | A recently registered domain, hosting at AS13335 Cloudflare |
| Social-political axis | A financially motivated actor targeting users of a Malaysian brand (assessed, low confidence) |
| Technology axis | A link lure leading to a phishing page hosted at AS13335 Cloudflare on a newly registered domain |

Where to pivot next:

- Find other domains on 104[.]21[.]79[.]30 (reverse IP: Censys, Shodan, VirusTotal relations)
- Look for other lookalikes of RHB registered recently (certificate transparency: search crt.sh for the brand name)
- Check rhbbank[.]pics on urlscan.io and VirusTotal for sibling domains and related pages

What is not known:

- Who the adversary is
- Whether anyone was deceived, and how many
- Which phishing kit or toolset was used

## Indicators (defanged)

| Type | Value | Use |
| --- | --- | --- |
| url | `hxxps://rhbbank[.]pics/` | Block |
| ipv4 | `104[.]21[.]79[.]30` | Context, review first |
| domain | `rhbbank[.]pics` | Block |
| ipv4 | `172[.]67[.]168[.]237` | Context, review first |
| url | `hxxps://rhbbank[.]pics/index[.]html` | Block |

## Recommended actions

1. Keep the message and attachment quarantined. Do not release.
2. Search mail logs for other recipients of the same sender, subject or hash.
3. Block the indicators marked for blocking at the gateway, proxy and EDR.
4. If anyone opened it, isolate that host and reset their credentials.
5. Share the indicators to MISP or OpenCTI using the exports.
6. Report the page to RHB's abuse or fraud team and to MyCERT (Cyber999) for takedown.
7. Submit the URL to Google Safe Browsing and VirusTotal so browsers and scanners start blocking it.
