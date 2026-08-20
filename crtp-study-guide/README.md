# CRTP — Certified Red Team Professional Study Guide

Free, open study material for Altered Security's **Certified Red Team Professional (CRTP)** certification: methodology notes, tool reference, lab guidance, and reporting templates for enterprise Active Directory red teaming.

> **Legal and ethical use only.** CRTP is about assessing Active Directory environments you are **authorised** to test. Only ever test systems you own or have written permission to test — including the official lab and your own AD lab. Read [ETHICS.md](ETHICS.md) first.

> **No exam content.** Written from the published course scope and general AD methodology, never from actual exam tasks (the exam is under Altered Security's agreement). See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## About the certification

CRTP is Altered Security's **beginner-friendly, hands-on red team certification**, and one of the most popular entry points into Active Directory red teaming. It validates that you can understand and assess the security of an enterprise Active Directory environment.

| | |
|---|---|
| **Provider** | Altered Security (formerly offered with Pentester Academy until Jan 2023) |
| **Course** | Attacking and Defending Active Directory |
| **Level** | Beginner-friendly red team (assumes basic security familiarity) |
| **Exam** | 24-hour hands-on, in a fully-patched enterprise AD environment |
| **Exam environment** | Multiple domains and forests; a foothold machine plus **5 target servers** |
| **Exam goal** | Achieve **OS-level command execution on all 5 targets** |
| **Lab** | Windows Server 2022, mimicking a real enterprise |
| **Validity** | 3 years, free renewal |

> Confirm current price, format, and policy on the [official CRTP page](https://www.alteredsecurity.com/adlab) — Altered Security updates the course and lab.

## The defining philosophy: feature abuse, not exploits

This is the single most important thing to understand about CRTP, and it shapes this entire guide:

**CRTP is about abusing legitimate Active Directory features and misconfigurations — not running exploits or CVEs.**

The exam environment is **fully patched**. There are no vulnerable services to exploit in the traditional sense. Instead, you compromise the environment by abusing:
- Misconfigured permissions and delegated rights
- Overly-permissive access controls (ACLs)
- Kerberos features (delegation, ticket handling)
- Trust relationships between domains and forests
- Legitimate administrative functionality used the way an attacker would

Because these are *legitimate features used maliciously*, understanding them is inseparable from understanding how to **defend** Active Directory — which is exactly what makes this knowledge valuable and why the course is called "Attacking **and Defending** Active Directory."

## What this guide covers

The methodology follows the CRTP kill chain through an enterprise AD environment:

| Phase | Covered in |
|---|---|
| Active Directory fundamentals | [methodology/01](methodology/01-active-directory-fundamentals.md) |
| Enumeration | [methodology/02](methodology/02-enumeration.md) |
| Local privilege escalation | [methodology/03](methodology/03-local-privilege-escalation.md) |
| Lateral movement | [methodology/04](methodology/04-lateral-movement.md) |
| Domain privilege escalation | [methodology/05](methodology/05-domain-privilege-escalation.md) |
| Domain persistence and dominance | [methodology/06](methodology/06-domain-persistence.md) |
| Cross-trust attacks (forests and trusts) | [methodology/07](methodology/07-cross-trust-attacks.md) |
| Defence and detection | [methodology/08](methodology/08-defense-and-detection.md) |

## Repository layout

```
methodology/   The CRTP attack chain, phase by phase (concepts and feature abuse)
tools/         The PowerShell and red team tooling CRTP uses, and what each is for
labs/          Building an AD lab to practise in, and using the official lab
reporting/     How to document an AD assessment, with a template
study-plan/    A structured plan and progress tracker
resources.md   Curated learning resources
```

## How this differs from the other certs in this series

- **It's pure Active Directory.** No web, no wireless, no general network pentesting — just enterprise AD, in depth. If you've done the eCPPT AD module, this goes far deeper.
- **It's feature abuse, not exploitation.** There are no payloads here because CRTP isn't about them. Every technique is the misuse of a legitimate Windows/AD feature — which is why this guide describes them conceptually and always pairs them with detection and defence.
- **It's PowerShell-heavy.** CRTP is built around PowerShell tooling (PowerView, and the PowerShell-based offensive toolkit). Comfort with PowerShell is essential.
- **The exam is a marathon.** 24 hours to get command execution on 5 servers across multiple domains and forests. It rewards methodical enumeration and clear note-taking over speed.

## The CRTP mindset

- **Enumerate relentlessly.** In AD, the attack path is almost always an enumeration finding — a misconfigured ACL, a delegation right, a trust. The path exists; you have to find it.
- **Think in features, not vulnerabilities.** Ask "what does this legitimate capability let me do that I shouldn't be able to?"
- **Map the environment.** Multiple domains and forests mean you must track where you are, what you control, and what trusts what. Diagram it.
- **Understand to defend.** Every technique here has a detection and a mitigation. Knowing both is the point of the certification.

## Disclaimer

Community project, not affiliated with or endorsed by Altered Security. "CRTP" and "Certified Red Team Professional" are trademarks of Altered Security. For education; use it legally and ethically. The [official CRTP page](https://www.alteredsecurity.com/adlab) is authoritative.

## License

[MIT](LICENSE) for structure; study content under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
