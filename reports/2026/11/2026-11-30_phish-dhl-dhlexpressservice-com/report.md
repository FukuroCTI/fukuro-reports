# Fukuro Triage Report

- **Indicator:** `dhlexpressservice[.]com` (domain)
- **Verdict:** MALICIOUS (score -33)
- **Generated:** 2026-11-30 13:34 UTC, rebuilt 2026-12-29 from a new check
- **Corrected:** 2026-12-29, after an AI-assisted review. Earlier versions said this site probably steals account credentials. No login form for visitors was seen, so that claim was removed: it is a fake tracking site with DHL's name in its address. The score changed from -35 to -33 with the new check.
- **Corrected:** 2026-12-28. An earlier version said Spamhaus lists the server's IP address. That was a refused lookup, not a listing, so the line was removed and the score changed from -37 to -35. The verdict is the same.
- **Sharing:** TLP:CLEAR (published publicly)
- **Impersonates:** DHL
- **Resolves to:** `74[.]50[.]90[.]187`

## Why this verdict

- Analyst confirmed this is a fake company site impersonating DHL. This was a human decision, not detected automatically
- VirusTotal: 17 engine(s) flag this as malicious
- Google Safe Browsing: flagged (SOCIAL_ENGINEERING)
- Cloudflare security DNS blocks this domain (malware or phishing category)
- LeakIX: 514 exposed service(s) and 10 leak(s) indexed on this IP. Context, not a verdict on this indicator
- AbuseIPDB: no abuse reports on record
- RDAP: domain registered 32 days ago (fairly new)
- urlscan.io: publicly scanned 7 time(s) before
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

## Analyst notes

- Only the domain name uses DHL. The page itself calls the service "Express Service" and shows no DHL sign-in.
- The site asks for a tracking code and says it shows where "the person" is, with their latest country and route. It follows people, not parcels.
- Fake tracking pages like this are typically used to back up a story told to the victim elsewhere, for example about somebody travelling to them. That use is assessed with low confidence and was not observed here.
- No password, phone or one-time code form was found for visitors. The page has a link to an administrator login, which was not opened.

## Seen elsewhere

- **VirusTotal** already has a record of it (seen or scanned before). 17 engines flagged it as malicious at the time of this check.

## TTPs

Tactics, techniques and procedures, mapped to MITRE ATT&CK. Each row is backed by something that was observed.

| Tactic | Technique | ID | Procedure |
| --- | --- | --- | --- |
| Resource Development | Acquire Infrastructure: Domains | T1583.001 | A domain that imitates DHL |

## Intrusion analysis

Event: Fake company site impersonating DHL (dhlexpressservice[.]com, 2026-12-29).

Confidence is High when the finding was observed directly, and Medium or Low when it is an assessment. Unknown means it could not be determined.

![Diamond model](diamond.svg)

| Feature | Aspect | Finding | Confidence |
| --- | --- | --- | --- |
| Adversary | Identity | Unattributed | Unknown |
| Adversary | Operator or customer | Unknown. Nothing shows whether the operator built the kit or bought it | Unknown |
| Adversary | Likely motivation | Unknown. Sites like this can back up fake invoices, emails or business checks, but no use was observed | Unknown |
| Capability | Lure | Fake company site impersonating DHL | Medium |
| Capability | ATT&CK techniques | T1583.001 | Medium (assessed) |
| Infrastructure | Lure domain | dhlexpressservice[.]com, registered 32 days ago | High |
| Infrastructure | Infrastructure type | Type 1 (likely): newly registered, so probably bought by the adversary | Medium (assessed) |
| Infrastructure | Hosting | 74[.]50[.]90[.]187 (AS19318 Interserver, Inc, US) | High |
| Infrastructure | Independently flagged by | Google Safe Browsing, Cloudflare security DNS | High |
| Victim | Persona | DHL, whose name is used, and anyone who takes the site for a real company | Medium (assessed) |
| Victim | Target assets | Unknown. No password or code form was observed | Unknown |
| Victim | Real individuals | None identified or recorded here | Unknown |

| Meta-feature | Value |
| --- | --- |
| Timestamp | Analysed 2026-12-29. The domain was registered about 2026-11-26 |
| Phase | Resource development: a site set up under a borrowed name (observed). No delivery to a victim was observed |
| Result | Unknown. This tool cannot see whether anyone was deceived |
| Direction | Adversary to victim |
| Methodology | Fake company site, using a lookalike domain |
| Resources | A recently registered domain, hosting at AS19318 Interserver |
| Social-political axis | An unknown actor borrowing the name of DHL |
| Technology axis | A link leading to a fake company site hosted at AS19318 Interserver on a newly registered domain |

Where to pivot next:

- Find other domains on 74[.]50[.]90[.]187 (reverse IP: Censys, Shodan, VirusTotal relations)
- Look for other lookalikes of DHL registered recently (certificate transparency: search crt.sh for the brand name)
- Check dhlexpressservice[.]com on urlscan.io and VirusTotal for sibling domains and related pages

What is not known:

- Who the adversary is
- Whether anyone was deceived, and how many
- What the site is used for

## Indicators (defanged)

| Type | Value | Use |
| --- | --- | --- |
| domain | `dhlexpressservice[.]com` | Block |
| ipv4 | `74[.]50[.]90[.]187` | Context, review first |
| url | `hxxps://dhlexpressservice[.]com/` | Block |
| url | `hxxps://dhlexpressservice[.]com/track` | Block |

## Recommended actions

1. Block the indicators marked for blocking at the gateway, proxy and EDR.
2. Search mail logs for messages to or from this domain.
3. Treat invoices, quotations, job offers or bank details that point to this site as fraudulent until checked with the real organisation, using contact details from its official site.
4. Report the page to DHL's abuse or fraud team and to MyCERT (Cyber999) for takedown.
5. Submit the URL to Google Safe Browsing and VirusTotal so browsers and scanners start blocking it.
