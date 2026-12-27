# Fukuro Triage Report

- **Indicator:** `dhlexpressservice[.]com` (domain)
- **Verdict:** MALICIOUS (score -35)
- **Generated:** 2026-11-30 13:34 UTC
- **Corrected:** 2026-12-28. An earlier version said Spamhaus lists the server's IP address. That was a refused lookup, not a listing, so the line was removed and the score changed from -37 to -35. The verdict is the same.
- **Sharing:** TLP:CLEAR (published publicly)
- **Impersonates:** DHL
- **Resolves to:** `74[.]50[.]90[.]187`

## Why this verdict

- Analyst confirmed this is a phishing page impersonating DHL. This was a human decision, not detected automatically
- VirusTotal: 10 engine(s) flag this as malicious
- Google Safe Browsing: flagged (SOCIAL_ENGINEERING)
- Cloudflare security DNS blocks this domain (malware or phishing category)
- LeakIX: 516 exposed service(s) and 10 leak(s) indexed on this IP. Context, not a verdict on this indicator
- AbuseIPDB: no abuse reports on record
- RDAP: domain registered only 4 day(s) ago
- urlscan.io: publicly scanned 6 time(s) before
- Impersonation: dhlexpressservice[.]com contains "dhlexpress" but is not an official DHL domain (dhl.com).
- Followed the page's form target to hxxps://dhlexpressservice[.]com/track

The score is a transparent rule-based sum of the findings above, not an analyst judgment.

## Where the link goes

| Hop | URL | Result | Server IP |
| --- | --- | --- | --- |
| 1 | `hxxps://dhlexpressservice[.]com/` | HTTP 200 | `74[.]50[.]90[.]187` |

Final destination: `hxxps://dhlexpressservice[.]com/`

## Landing page

- **Title:** Track Your Journey | Express Service
- **Title:** Track Your Journey | Express Service
- **Password field:** No
- **Forms send data to:** `dhlexpressservice[.]com`

## Page after continue

- **How it was found:** the target of a form on the landing page
- **URL:** `hxxps://dhlexpressservice[.]com/track`
- **Title:** The GET method is not supported for route track. Supported methods: POST.
- **Password field:** No

## Evidence

![Evidence 1](evidence-1.png)

## Seen elsewhere

- **VirusTotal** already has a record of it (seen or scanned before). 10 engines flagged it as malicious at the time of this check.

## TTPs

Tactics, techniques and procedures, mapped to MITRE ATT&CK. Each row is backed by something that was observed.

| Tactic | Technique | ID | Procedure |
| --- | --- | --- | --- |
| Initial Access | Phishing: Spearphishing Link | T1566.002 | A phishing link |
| Resource Development | Acquire Infrastructure: Domains | T1583.001 | A domain that imitates DHL |

## Intrusion analysis

Event: Phishing impersonating DHL (dhlexpressservice[.]com, 2026-11-30).

Confidence is High when the finding was observed directly, and Medium or Low when it is an assessment. Unknown means it could not be determined.

![Diamond model](diamond.svg)

| Feature | Aspect | Finding | Confidence |
| --- | --- | --- | --- |
| Adversary | Identity | Unattributed | Unknown |
| Adversary | Operator or customer | Unknown. Nothing shows whether the operator built the kit or bought it | Unknown |
| Adversary | Likely motivation | Financial: theft of account credentials | Medium (assessed) |
| Capability | Lure | Phishing page impersonating DHL | Medium |
| Capability | ATT&CK techniques | T1566.002, T1583.001 | Medium (assessed) |
| Infrastructure | Lure domain | dhlexpressservice[.]com, registered 4 days ago | High |
| Infrastructure | Infrastructure type | Type 1 (likely): newly registered, so probably bought by the adversary | Medium (assessed) |
| Infrastructure | Hosting | 74[.]50[.]90[.]187 (AS19318 Interserver, Inc, US) | High |
| Infrastructure | Independently flagged by | Google Safe Browsing, Cloudflare security DNS | High |
| Victim | Persona | Customers of DHL in Malaysia | High |
| Victim | Target assets | Account credentials, assessed from the impersonated login. No form was observed | Low (assessed) |
| Victim | Real individuals | None identified or recorded here | Unknown |

| Meta-feature | Value |
| --- | --- |
| Timestamp | Analysed 2026-11-30. The domain was registered about 2026-11-26 |
| Phase | Delivery: the link is presented to the victim; Command and control: submitted data is sent to a collector (observed); Actions on objectives: credential theft for fraud or account takeover (assessed) |
| Result | Unknown. This tool cannot see whether anyone was deceived |
| Direction | Adversary to victim |
| Methodology | Phishing, using a lookalike domain |
| Resources | A recently registered domain, hosting at AS19318 Interserver, a data collection endpoint |
| Social-political axis | A financially motivated actor targeting users of a Malaysian brand (assessed, low confidence) |
| Technology axis | A link lure leading to a phishing page hosted at AS19318 Interserver on a newly registered domain |

Where to pivot next:

- Find other domains on 74[.]50[.]90[.]187 (reverse IP: Censys, Shodan, VirusTotal relations)
- Look for other lookalikes of DHL registered recently (certificate transparency: search crt.sh for the brand name)
- Search for other phishing pages that post to dhlexpressservice[.]com
- Check dhlexpressservice[.]com on urlscan.io and VirusTotal for sibling domains and related pages

What is not known:

- Who the adversary is
- Whether anyone was deceived, and how many
- Which phishing kit or toolset was used

## Indicators (defanged)

| Type | Value | Use |
| --- | --- | --- |
| domain | `dhlexpressservice[.]com` | Block |
| ipv4 | `74[.]50[.]90[.]187` | Context, review first |
| url | `hxxps://dhlexpressservice[.]com/` | Block |
| url | `hxxps://dhlexpressservice[.]com/track` | Block |

## Recommended actions

1. Keep the message and attachment quarantined. Do not release.
2. Search mail logs for other recipients of the same sender, subject or hash.
3. Block the indicators marked for blocking at the gateway, proxy and EDR.
4. If anyone opened it, isolate that host and reset their credentials.
5. Share the indicators to MISP or OpenCTI using the exports.
6. Report the page to DHL's abuse or fraud team and to MyCERT (Cyber999) for takedown.
7. Submit the URL to Google Safe Browsing and VirusTotal so browsers and scanners start blocking it.
