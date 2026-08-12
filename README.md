# Cybersecurity Posture Evaluation: Marks & Spencer (2025 Incident)

![License](https://img.shields.io/badge/type-security%20case%20study-blue.svg)
![Frameworks](https://img.shields.io/badge/frameworks-ISO%2027001%20%C2%B7%20UK%20GDPR%20%C2%B7%20MITRE%20ATT%26CK-orange.svg)

A structured cybersecurity posture evaluation of the April 2025 ransomware attack on Marks & Spencer, written for a Security Management module (BSc Cyber Security, University of Derby). This isn't an incident summary — it's a root-cause and governance analysis: why the attack succeeded, what specific controls and policies were missing, and what a comparable retailer did differently against the *same* attacker in the *same* week.

> **Full report:** [`report/MS_2025_Incident_Cybersecurity_Posture_Evaluation.pdf`](report/MS_2025_Incident_Cybersecurity_Posture_Evaluation.pdf)

## The core argument

M&S was not security-naive — it had documented policies, had tripled cybersecurity headcount in preceding years, and responded to the incident with timely regulatory disclosure and external support. The attack succeeded anyway because of a specific, identifiable governance failure: **the organisation did not operationalise threat intelligence it already had.**

CISA and the FBI published Advisory AA23-320A in November 2023 — over a year before the attack — explicitly documenting Scattered Spider's use of helpdesk social engineering against large enterprises. The same group had already used the identical technique against MGM Resorts in August 2023, at a cost exceeding $100 million. M&S implemented no compensating control against a threat that was named, attributed, and precedented. That gap — not attacker sophistication — is the central finding of this report.

## Key findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **Initial access via unverified helpdesk credential reset** | Attackers impersonated an M&S employee to TCS (the outsourced IT helpdesk) and had a domain password reset with no secondary verification |
| 2 | **Credential theft via NTDS.dit exfiltration** | The Windows domain controller's NTDS.dit file was exfiltrated and password hashes cracked offline, enabling broad lateral movement |
| 3 | **Undetected lateral movement via Living-off-the-Land (LotL) techniques** | Attackers used legitimate Windows admin tools rather than malware, evading signature-based detection for weeks — a technique explicitly named in the same CISA advisory |
| 4 | **Insufficient network segmentation** | Online ordering, click-and-collect, and in-store payment systems were all disrupted simultaneously, indicating a lack of zone isolation |
| 5 | **No tested ransomware-specific incident response plan** | 48-hour detection latency, full VPN shutdown as the only containment option, and a 46-day recovery timeline are inconsistent with a rehearsed playbook |
| 6 | **Comparable peer contained the same attack within an hour** | Co-op, targeted by the same threat actor using the same techniques in the same week, detected and contained the intrusion within an hour — the differentiator was interior defensive architecture and rehearsed procedures, not budget |

## Framework mapping

**MITRE ATT&CK — Scattered Spider (Group G1015)**

| Tactic | Technique | How it applied here |
|---|---|---|
| Initial Access | Social Engineering (helpdesk impersonation) | Unverified credential reset via TCS |
| Credential Access | OS Credential Dumping (NTDS.dit) | Domain controller database exfiltrated and cracked offline |
| Defense Evasion / Lateral Movement | Living-off-the-Land (legitimate admin tools) | Undetected multi-week lateral movement |
| Impact | Data Encrypted for Impact (Ransomware) | DragonForce ransomware, double-extortion |

**Regulatory & standards gaps**

| Framework | Clause | Gap identified |
|---|---|---|
| UK GDPR | Article 32 | Technical/organisational measures inadequate to prevent confirmed exfiltration of personal data |
| UK GDPR | Article 34 | Customer notification delayed well beyond the incident timeline |
| UK GDPR | Article 28 | M&S remained fully liable for TCS's security failure — outsourcing does not transfer accountability |
| ISO/IEC 27001:2022 | Annex A 5.19–5.22 | No enforced supplier security requirements or compliance monitoring for TCS |
| ISO/IEC 27001:2022 | Annex A 8.2 | Absence of least-privilege access allowed a single reset to cascade into full domain compromise |
| ISO/IEC 27001:2022 | Annex A 5.26 | No evidenced, tested incident response procedure |

## Recommendations (prioritised)

1. **Identity Verification Protocol** — mandatory multi-step, out-of-band verification (callback to a pre-registered number + line-manager approval) for all helpdesk-initiated credential changes, contractually imposed on third parties with quarterly audits.
2. **24/7 SOC with behavioural-analytics SIEM** — tuned specifically to detect Living-off-the-Land patterns and NTDS.dit access events, since signature-based tools cannot catch this attack class.
3. **Zero Trust Architecture with micro-segmentation** — to confine a compromised credential to a single zone rather than allowing cascading lateral movement across business-critical systems.
4. **3-2-1-1 immutable backup strategy** — three copies, two media types, one offsite, one air-gapped, with quarterly restoration tests under simulated ransomware conditions.
5. **Ransomware-specific IR playbooks tested twice yearly**, modelled explicitly on Scattered Spider's documented TTPs rather than generic exercises.
6. **Mandatory DPIAs and rolling supplier security reviews** for all third-party integrations handling personal data, closing the accountability gap Article 28 makes clear M&S could never actually outsource.

## Conclusion

The M&S case is ultimately a translation failure, not a capability failure. Every technical and procedural gap identified here — the missing helpdesk verification step, the absence of behavioural detection, the lack of segmentation, the untested recovery plan — maps back to intelligence or standards guidance that already existed in the public domain before the attack occurred. CISA had named the threat actor. The FBI had named the method. A peer in the same sector had already paid the price for the same gap at MGM Resorts twenty months earlier. None of that intelligence changed M&S's operational posture.

The Co-op comparison is what makes this more than a hypothetical argument: it demonstrates, in the same week, against the same adversary, that the outcome was not predetermined by attacker skill or organisational size. It was determined by whether security investment had been converted into rehearsed, enforced, and tested operational readiness. That is a solvable problem, not an unavoidable one — which is precisely why the report frames every recommendation as an implementation gap rather than a strategic unknown. The regulatory exposure (up to £17.5m or 4% of global turnover under UK GDPR, on top of the reported £300m operating profit impact) makes closing that gap a board-level financial priority, not just a technical one.

## Methodology

This report is built on OSINT (industry incident reporting, vendor threat intelligence), primary UK government data (Cyber Security Breaches Survey 2025), and official advisories (CISA/FBI AA23-320A, MITRE ATT&CK). Where internal M&S evidence was unavailable, explicit, clearly labelled assumptions were made and justified against baseline industry practice (e.g. NCSC/CISA/ISO 27001 MFA guidance) — see the full report for the complete assumption set and reasoning (Section 1.4).

## References

Full Harvard-style reference list (30 sources spanning incident reporting, UK government data, peer-reviewed research, and official threat advisories) is included in the [full report](report/MS_2025_Incident_Cybersecurity_Posture_Evaluation.pdf).

---
Written by Leeyush Firosh for the Security Management module (6CM508), University of Derby, 2026.
