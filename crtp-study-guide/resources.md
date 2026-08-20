# Resources

## Official

- [CRTP course page (Attacking and Defending Active Directory)](https://www.alteredsecurity.com/adlab) — the authoritative source; buy the course and lab here
- [CRTP FAQ / info post](https://www.alteredsecurity.com/post/certified-red-team-professional-crtp) — official details on the cert and exam
- [Altered Security certifications](https://www.alteredsecurity.com/certifications) — the broader red team certification path (CRTP → CRTE → CARTP and beyond)
- The **official course material and lab** are your primary resource — this repo supplements, not replaces, them

## Exam facts (verify on Altered Security's site)

- 24-hour hands-on exam
- Fully-patched enterprise AD, multiple domains and forests
- Foothold machine + 5 target servers; goal is OS command execution on all 5
- 3-year validity, free renewal
- Lab is Windows Server 2022

## Active Directory security learning

- [The Hacker Recipes — Active Directory](https://www.thehacker.recipes/) — excellent AD attack methodology reference
- [BloodHound documentation](https://bloodhound.readthedocs.io/) — attack path analysis
- [HackTricks — Active Directory Methodology](https://book.hacktricks.xyz/) — broad AD technique reference
- [ired.team](https://www.ired.team/) — detailed AD attack notes
- [adsecurity.org](https://adsecurity.org/) — deep AD security research (Sean Metcalf)
- [Microsoft's AD security documentation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory) — the defender's view

## Tools (documentation)

- **PowerView** — part of the PowerSploit-derived toolset; AD enumeration
- **BloodHound / SharpHound** — attack path graphing
- **Mimikatz** — credential and ticket manipulation
- **Rubeus** — Kerberos abuse toolkit
- **Impacket** — Python AD tooling (useful cross-platform)

## Free AD practice (supplementary)

- Build your [own AD lab](labs/building-your-own-lab.md) — the best supplement
- **Hack The Box** — has Active Directory machines and Pro Labs-style AD environments
- **TryHackMe** — AD-focused learning paths
- Vulnerable-AD lab projects — open-source deliberately-misconfigured AD labs for practice

## On ethics and legality

CRTP is about assessing AD you're authorised to test. AD tooling here is largely indistinguishable from real attacker tooling — the authorisation rule is absolute. Practise only in the official lab or a lab you own. See [ETHICS.md](ETHICS.md).

## On exam integrity

The CRTP exam is under Altered Security's agreement. Don't seek or share actual exam content. Master the techniques in the lab — that's what passes it, and there are no shortcuts around genuine hands-on skill.

## The certification path beyond CRTP

CRTP is the entry point to Altered Security's red team track. Once comfortable, the path continues to more advanced certifications (CRTE for enterprise-scale AD, CARTP for Azure/cloud red teaming, and others). CRTP builds the foundation the rest depend on.
