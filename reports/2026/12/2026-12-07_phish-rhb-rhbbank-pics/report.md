# Fukuro Triage Report

- **Indicator:** `hxxps://rhbbank[.]pics/` (url)
- **Verdict:** MALICIOUS (score -5)
- **Generated:** 2026-12-07 00:15 UTC, rebuilt 2026-12-29 from a new check
- **Corrected:** 2026-12-29, after an AI-assisted review. Earlier versions called this a phishing page that probably steals account credentials. No login form was ever seen, so that claim was removed: this is a fake company site using RHB's name. The score changed from -7 to -5 because the domain is older now. On 2026-12-28 a wrong Spamhaus line was also removed.
- **Sharing:** TLP:CLEAR (published publicly)
- **Impersonates:** RHB
- **Resolves to:** `104[.]21[.]79[.]30`

## Why this verdict

- Analyst confirmed this is a fake company site impersonating RHB. This was a human decision, not detected automatically
- VirusTotal: 1 engine(s) flag this as malicious
- LeakIX: 600 exposed service(s) and 141 leak(s) indexed on this IP. Context, not a verdict on this indicator
- AbuseIPDB: no abuse reports on record
- RDAP: domain registered 49 days ago (fairly new)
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

## Analyst notes

- The site calls itself "RHB BANK BHD", but describes a construction and building materials business in Pasir Gudang, Johor. It has a contact form and an email address on its own domain. No login, password or code form was found on any page that was read, on desktop or on a phone.
- At least four other .pics sites use the same page template and the same registrar, each under a different company name: prcresources[.]pics, dataflash[.]pics, srikasaautomobile[.]pics and biaskarisma[.]pics. Those four were registered within four seconds of each other on 2026-09-20. This suggests one operator making company sites in bulk (assessed, medium confidence).
- What these sites are for is not known. The names on them may belong to real companies that have nothing to do with the sites, so this is not a finding against any company of that name.

## Seen elsewhere

- **VirusTotal** already has a record of it (seen or scanned before). 1 engine flagged it as malicious at the time of this check.

## TTPs

Tactics, techniques and procedures, mapped to MITRE ATT&CK. Each row is backed by something that was observed.

| Tactic | Technique | ID | Procedure |
| --- | --- | --- | --- |
| Resource Development | Acquire Infrastructure: Domains | T1583.001 | A domain that imitates RHB |

## Intrusion analysis

Event: Fake company site impersonating RHB (rhbbank[.]pics, 2026-12-29).

Confidence is High when the finding was observed directly, and Medium or Low when it is an assessment. Unknown means it could not be determined.

![Diamond model](diamond.svg)

| Feature | Aspect | Finding | Confidence |
| --- | --- | --- | --- |
| Adversary | Identity | Unattributed | Unknown |
| Adversary | Operator or customer | Unknown. Nothing shows whether the operator built the kit or bought it | Unknown |
| Adversary | Likely motivation | Unknown. Sites like this can back up fake invoices, emails or business checks, but no use was observed | Unknown |
| Capability | Lure | Fake company site impersonating RHB | Medium |
| Capability | ATT&CK techniques | T1583.001 | Medium (assessed) |
| Infrastructure | Lure domain | rhbbank[.]pics, registered 49 days ago | High |
| Infrastructure | Infrastructure type | Type 1 (likely): newly registered, so probably bought by the adversary | Medium (assessed) |
| Infrastructure | Hosting | 104[.]21[.]79[.]30 (AS13335 Cloudflare, Inc., US) | High |
| Victim | Persona | RHB, whose name is used, and anyone who takes the site for a real company | Medium (assessed) |
| Victim | Target assets | Unknown. No password or code form was observed | Unknown |
| Victim | Real individuals | None identified or recorded here | Unknown |

| Meta-feature | Value |
| --- | --- |
| Timestamp | Analysed 2026-12-29. The domain was registered about 2026-11-09 |
| Phase | Resource development: a site set up under a borrowed name (observed). No delivery to a victim was observed |
| Result | Unknown. This tool cannot see whether anyone was deceived |
| Direction | Adversary to victim |
| Methodology | Fake company site, using a lookalike domain |
| Resources | A recently registered domain, hosting at AS13335 Cloudflare |
| Social-political axis | An unknown actor borrowing the name of a Malaysian brand |
| Technology axis | A link leading to a fake company site hosted at AS13335 Cloudflare on a newly registered domain |

Where to pivot next:

- Find other domains on 104[.]21[.]79[.]30 (reverse IP: Censys, Shodan, VirusTotal relations)
- Look for other lookalikes of RHB registered recently (certificate transparency: search crt.sh for the brand name)
- Check rhbbank[.]pics on urlscan.io and VirusTotal for sibling domains and related pages

What is not known:

- Who the adversary is
- Whether anyone was deceived, and how many
- What the site is used for

## Indicators (defanged)

| Type | Value | Use |
| --- | --- | --- |
| url | `hxxps://rhbbank[.]pics/` | Block |
| ipv4 | `104[.]21[.]79[.]30` | Context, review first |
| domain | `rhbbank[.]pics` | Block |
| ipv4 | `172[.]67[.]168[.]237` | Context, review first |
| url | `hxxps://rhbbank[.]pics/index[.]html` | Block |

## Recommended actions

1. Block the indicators marked for blocking at the gateway, proxy and EDR.
2. Search mail logs for messages to or from this domain.
3. Treat invoices, quotations, job offers or bank details that point to this site as fraudulent until checked with the real organisation, using contact details from its official site.
4. Report the page to RHB's abuse or fraud team and to MyCERT (Cyber999) for takedown.
5. Submit the URL to Google Safe Browsing and VirusTotal so browsers and scanners start blocking it.
