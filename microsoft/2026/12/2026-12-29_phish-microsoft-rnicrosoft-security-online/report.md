# Fukuro Triage Report

- **Indicator:** `rnicrosoft-security[.]online` (domain)
- **Verdict:** SUSPICIOUS (score -6)
- **Generated:** 2026-12-29 01:06 UTC
- **Analysed and published by:** L
- **Sharing:** TLP:CLEAR (published publicly)
- **Impersonates:** Microsoft

## Why this verdict

- Analyst confirmed this is a suspected phishing domain impersonating Microsoft. This was a human decision, not detected automatically
- VirusTotal: clean across 52 engines
- RDAP: domain registered only 2 day(s) ago
- .online is a TLD commonly used for throwaway phishing domains
- Impersonation: rnicrosoft-security[.]online spells "microsoft" with look-alike characters (such as rn for m, 0 for o) but is not an official Microsoft domain (microsoft.com).
- No website was up when this was checked: the name has no address yet

The score is a transparent rule-based sum of the findings above, not an analyst judgment.

## Where the link goes

| Hop | URL | Result | Server IP |
| --- | --- | --- | --- |
| 1 | `hxxps://rnicrosoft-security[.]online/` | Error: the name has no address |  |


## Seen elsewhere

- **VirusTotal** already has a record of it (seen or scanned before). No engine flagged it as malicious at the time of this check.

## TTPs

Tactics, techniques and procedures, mapped to MITRE ATT&CK. Each row is backed by something that was observed.

| Tactic | Technique | ID | Procedure |
| --- | --- | --- | --- |
| Resource Development | Acquire Infrastructure: Domains | T1583.001 | A domain that imitates Microsoft |

## Intrusion analysis

Event: Suspected phishing domain impersonating Microsoft (rnicrosoft-security[.]online, 2026-12-29).

Confidence is High when the finding was observed directly, and Medium or Low when it is an assessment. Unknown means it could not be determined.

![Diamond model](diamond.svg)

| Feature | Aspect | Finding | Confidence |
| --- | --- | --- | --- |
| Adversary | Identity | Unattributed | Unknown |
| Adversary | Operator or customer | Unknown. Nothing shows whether the operator built the kit or bought it | Unknown |
| Adversary | Likely motivation | Unknown. No website was up, so nothing shows what the name will be used for | Unknown |
| Capability | Lure | Suspected phishing domain impersonating Microsoft | Medium |
| Capability | ATT&CK techniques | T1583.001 | Medium (assessed) |
| Infrastructure | Lure domain | rnicrosoft-security[.]online, registered 2 days ago | High |
| Infrastructure | Infrastructure type | Type 1 (likely): newly registered, so probably bought by the adversary | Medium (assessed) |
| Victim | Persona | Likely users of Microsoft. No victim and no delivery was observed | Low (assessed) |
| Victim | Target assets | Unknown. No password or code form was observed | Unknown |
| Victim | Real individuals | None identified or recorded here | Unknown |

| Meta-feature | Value |
| --- | --- |
| Timestamp | Analysed 2026-12-29. The domain was registered about 2026-12-27 |
| Phase | Resource development: a lookalike domain was registered (observed). No website and no delivery to a victim was observed |
| Result | Unknown. The page could not be loaded, and this tool cannot see whether anyone was deceived |
| Direction | None observed yet |
| Methodology | Suspected phishing domain, prepared but not in use when checked, using a lookalike domain |
| Resources | A recently registered domain |
| Social-political axis | An unknown actor who registered a name that copies Microsoft (intent assessed, not observed) |
| Technology axis | A lookalike domain with no website behind it yet |

Where to pivot next:

- Look for other lookalikes of Microsoft registered recently (certificate transparency: search crt.sh for the brand name)
- Check rnicrosoft-security[.]online on urlscan.io and VirusTotal for sibling domains and related pages

What is not known:

- Who the adversary is
- Whether anyone was deceived, and how many
- What the page does. It could not be loaded, so capability details are limited
- Which phishing kit or toolset was used

## Indicators (defanged)

| Type | Value | Use |
| --- | --- | --- |
| domain | `rnicrosoft-security[.]online` | Block |
| url | `hxxps://rnicrosoft-security[.]online/` | Context, review first |

## Recommended actions

1. Block the domain at the mail gateway, DNS and proxy. It has no website yet, so blocking it now costs nothing.
2. Search mail logs for messages from or linking to this domain, and keep an alert on it.
3. Check it again: this report is an early warning and will change when a website appears.
