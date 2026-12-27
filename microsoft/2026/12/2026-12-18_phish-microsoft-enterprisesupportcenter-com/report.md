# Fukuro Triage Report

- **Indicator:** `hxxps://microsoft[.]enterprisesupportcenter[.]com/?k=pQTn2VZ` (url)
- **Verdict:** MALICIOUS (score -35)
- **Generated:** 2026-12-18 00:14 UTC
- **Corrected:** 2026-12-28. An earlier version said Spamhaus lists the server's IP address. That was a refused lookup, not a listing, so the line was removed and the score changed from -37 to -35. The verdict is the same.
- **Sharing:** TLP:CLEAR (published publicly)
- **Impersonates:** Microsoft
- **Resolves to:** `13[.]249[.]96[.]43`

## Why this verdict

- Analyst confirmed this is a phishing page impersonating Microsoft. This was a human decision, not detected automatically
- VirusTotal: 18 engine(s) flag this as malicious
- OpenPhish: this exact URL is on the live phishing feed
- AbuseIPDB: no abuse reports on record
- urlscan.io: publicly scanned 4 time(s) before
- urlscan.io: this hostname is only ~0 day(s) old, despite enterprisesupportcenter[.]com being 6+ years old — possible subdomain abuse
- Impersonation: enterprisesupportcenter[.]com contains "microsoft" but is not an official Microsoft domain (microsoft.com).
- Landing page asks for a password while imitating Microsoft

The score is a transparent rule-based sum of the findings above, not an analyst judgment.

## Where the link goes

| Hop | URL | Result | Server IP |
| --- | --- | --- | --- |
| 1 | `hxxps://microsoft[.]enterprisesupportcenter[.]com/?k=pQTn2VZ` | HTTP 200 | `52[.]85[.]118[.]110` |

Final destination: `hxxps://microsoft[.]enterprisesupportcenter[.]com/?k=pQTn2VZ`

## Landing page

- **Title:** Sign in to your account
- **Title:** Sign in to your account
- **Password field:** Yes

## Evidence

![Evidence 1](evidence-1.png)

## Seen elsewhere

- **VirusTotal** already has a record of it (seen or scanned before). 18 engines flagged it as malicious at the time of this check.

## TTPs

Tactics, techniques and procedures, mapped to MITRE ATT&CK. Each row is backed by something that was observed.

| Tactic | Technique | ID | Procedure |
| --- | --- | --- | --- |
| Initial Access | Phishing: Spearphishing Link | T1566.002 | A phishing link |
| Resource Development | Acquire Infrastructure: Domains | T1583.001 | A domain that imitates Microsoft |
| Reconnaissance | Phishing for Information: Spearphishing Link | T1598.003 | The page asks for a password |

## Intrusion analysis

Event: Phishing impersonating Microsoft (enterprisesupportcenter[.]com, 2026-12-18).

Confidence is High when the finding was observed directly, and Medium or Low when it is an assessment. Unknown means it could not be determined.

![Diamond model](diamond.svg)

| Feature | Aspect | Finding | Confidence |
| --- | --- | --- | --- |
| Adversary | Identity | Unattributed | Unknown |
| Adversary | Operator or customer | Unknown. Nothing shows whether the operator built the kit or bought it | Unknown |
| Adversary | Likely motivation | Financial: theft of account credentials | Medium (assessed) |
| Capability | Lure | Credential-harvesting page impersonating Microsoft | High |
| Capability | ATT&CK techniques | T1566.002, T1583.001, T1598.003 | Medium (assessed) |
| Infrastructure | Lure domain | enterprisesupportcenter[.]com | High |
| Infrastructure | Infrastructure type | Type not determined: adversary-owned or compromised, this cannot be told apart | Unknown |
| Infrastructure | Hosting | 13[.]249[.]96[.]43 (AS16509 Amazon.com, Inc., US) | High |
| Infrastructure | Independently flagged by | OpenPhish | High |
| Victim | Persona | Customers of Microsoft in Malaysia | High |
| Victim | Target assets | Online account credentials (a login form was observed) | High |
| Victim | Target assets | Account credentials, assessed from the impersonated login. No form was observed | Low (assessed) |
| Victim | Real individuals | None identified or recorded here | Unknown |

| Meta-feature | Value |
| --- | --- |
| Timestamp | Analysed 2026-12-18 |
| Phase | Delivery: the link is presented to the victim; Exploitation: the victim is asked to type credentials into the fake page (login form observed); Actions on objectives: credential theft for fraud or account takeover (assessed) |
| Result | Unknown. This tool cannot see whether anyone was deceived |
| Direction | Adversary to victim |
| Methodology | Phishing: credential harvesting, using a lookalike domain |
| Resources | A domain, hosting at AS16509 Amazon.com |
| Social-political axis | A financially motivated actor targeting users of a Malaysian brand (assessed, low confidence) |
| Technology axis | A link lure leading to a credential page hosted at AS16509 Amazon.com |

Where to pivot next:

- Find other domains on 13[.]249[.]96[.]43 (reverse IP: Censys, Shodan, VirusTotal relations)
- Look for other lookalikes of Microsoft registered recently (certificate transparency: search crt.sh for the brand name)
- Check enterprisesupportcenter[.]com on urlscan.io and VirusTotal for sibling domains and related pages

What is not known:

- Who the adversary is
- Whether anyone was deceived, and how many
- Which phishing kit or toolset was used

## Indicators (defanged)

| Type | Value | Use |
| --- | --- | --- |
| url | `hxxps://microsoft[.]enterprisesupportcenter[.]com/?k=pQTn2VZ` | Block |
| ipv4 | `13[.]249[.]96[.]43` | Context, review first |
| domain | `microsoft[.]enterprisesupportcenter[.]com` | Block |
| ipv4 | `52[.]85[.]118[.]110` | Context, review first |

## Recommended actions

1. Keep the message and attachment quarantined. Do not release.
2. Search mail logs for other recipients of the same sender, subject or hash.
3. Block the indicators marked for blocking at the gateway, proxy and EDR.
4. If anyone opened it, isolate that host and reset their credentials.
5. Share the indicators to MISP or OpenCTI using the exports.
6. Report the page to Microsoft's abuse or fraud team and to MyCERT (Cyber999) for takedown.
7. Submit the URL to Google Safe Browsing and VirusTotal so browsers and scanners start blocking it.
