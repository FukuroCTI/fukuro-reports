# Fukuro Triage Report

- **Indicator:** `hxxps://cimb-learning-prototype[.]vercel[.]app/` (url)
- **Verdict:** MALICIOUS (score -8)
- **Generated:** 2026-12-01 23:29 UTC
- **Sharing:** TLP:CLEAR (published publicly)
- **Impersonates:** CIMB
- **Resolves to:** `64[.]29[.]17[.]131`

## Why this verdict

- Analyst confirmed this is a phishing page impersonating CIMB. This was a human decision, not detected automatically
- LeakIX: 600 exposed service(s) and 32 leak(s) indexed on this IP. Context, not a verdict on this indicator
- Spamhaus: listed (127[.]255[.]255[.]254)
- urlscan.io: publicly scanned 1 time(s) before
- Impersonation: vercel[.]app contains "cimb" but is not an official CIMB domain (cimbclicks.com.my).
- Followed the page's continue link to hxxps://cimb-learning-prototype[.]vercel[.]app/signup
- The next page asks for a password while imitating CIMB

The score is a transparent rule-based sum of the findings above, not an analyst judgment.

## Where the link goes

| Hop | URL | Result | Server IP |
| --- | --- | --- | --- |
| 1 | `hxxps://cimb-learning-prototype[.]vercel[.]app/` | HTTP 200 | `216[.]198[.]79[.]3` |

Final destination: `hxxps://cimb-learning-prototype[.]vercel[.]app/`

## Landing page

- **Title:** CIMB Financial Literacy (Prototype)
- **Title:** CIMB Financial Literacy (Prototype)
- **Password field:** No

## Page after continue

- **How it was found:** a continue link on the landing page
- **URL:** `hxxps://cimb-learning-prototype[.]vercel[.]app/signup`
- **Title:** Sign up · CIMB Financial Literacy
- **Password field:** Yes

## Evidence

![Evidence 1](evidence-1.png)

## TTPs

Tactics, techniques and procedures, mapped to MITRE ATT&CK. Each row is backed by something that was observed.

| Tactic | Technique | ID | Procedure |
| --- | --- | --- | --- |
| Initial Access | Phishing: Spearphishing Link | T1566.002 | A phishing link |
| Resource Development | Acquire Infrastructure: Domains | T1583.001 | A domain that imitates CIMB |
| Reconnaissance | Phishing for Information: Spearphishing Link | T1598.003 | The page asks for a password (on the page after continue) |

## Intrusion analysis

Event: Phishing impersonating CIMB (cimb-learning-prototype[.]vercel[.]app, 2026-12-01).

Confidence is High when the finding was observed directly, and Medium or Low when it is an assessment. Unknown means it could not be determined.

![Diamond model](diamond.svg)

| Feature | Aspect | Finding | Confidence |
| --- | --- | --- | --- |
| Adversary | Identity | Unattributed | Unknown |
| Adversary | Operator or customer | Unknown. Nothing shows whether the operator built the kit or bought it | Unknown |
| Adversary | Likely motivation | Financial: theft of account credentials | Medium (assessed) |
| Capability | Lure | Credential-harvesting page impersonating CIMB | High |
| Capability | ATT&CK techniques | T1566.002, T1583.001, T1598.003 | Medium (assessed) |
| Infrastructure | Lure domain | cimb-learning-prototype[.]vercel[.]app | High |
| Infrastructure | Infrastructure type | Type 2: a shared platform the adversary uses, not one they own | High (assessed) |
| Infrastructure | Hosting | 64[.]29[.]17[.]131 (AS16509 Amazon.com, Inc., US) | High |
| Victim | Persona | Customers of CIMB in Malaysia | High |
| Victim | Target assets | Online account credentials (a login form was observed) | High |
| Victim | Target assets | Account credentials, assessed from the impersonated login. No form was observed | Low (assessed) |
| Victim | Real individuals | None identified or recorded here | Unknown |

| Meta-feature | Value |
| --- | --- |
| Timestamp | Analysed 2026-12-01 |
| Phase | Delivery: the link is presented to the victim; Exploitation: the victim is asked to type credentials into the fake page (login form observed); Actions on objectives: credential theft for fraud or account takeover (assessed) |
| Result | Unknown. This tool cannot see whether anyone was deceived |
| Direction | Adversary to victim |
| Methodology | Phishing: credential harvesting, using a lookalike domain |
| Resources | A domain, hosting at AS16509 Amazon.com |
| Social-political axis | A financially motivated actor targeting users of a Malaysian brand (assessed, low confidence) |
| Technology axis | A link lure leading to a credential page hosted at AS16509 Amazon.com |

Where to pivot next:

- Find other domains on 64[.]29[.]17[.]131 (reverse IP: Censys, Shodan, VirusTotal relations)
- Look for other lookalikes of CIMB registered recently (certificate transparency: search crt.sh for the brand name)

What is not known:

- Who the adversary is
- Whether anyone was deceived, and how many
- Which phishing kit or toolset was used

## Indicators (defanged)

| Type | Value | Use |
| --- | --- | --- |
| url | `hxxps://cimb-learning-prototype[.]vercel[.]app/` | Block |
| ipv4 | `64[.]29[.]17[.]131` | Context, review first |
| domain | `cimb-learning-prototype[.]vercel[.]app` | Block |
| ipv4 | `216[.]198[.]79[.]3` | Context, review first |
| url | `hxxps://cimb-learning-prototype[.]vercel[.]app/signup` | Block |

## Recommended actions

1. Keep the message and attachment quarantined. Do not release.
2. Search mail logs for other recipients of the same sender, subject or hash.
3. Block the indicators marked for blocking at the gateway, proxy and EDR.
4. If anyone opened it, isolate that host and reset their credentials.
5. Share the indicators to MISP or OpenCTI using the exports.
6. Report the page to CIMB's abuse or fraud team and to MyCERT (Cyber999) for takedown.
7. Submit the URL to Google Safe Browsing and VirusTotal so browsers and scanners start blocking it.
