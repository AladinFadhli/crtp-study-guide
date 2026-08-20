# CRTP Study Plan

A structured path for the Certified Red Team Professional. Altered Security's own guidance is 1–3 months depending on experience; this plan assumes you have the course and lab access and want to use them well. Adjust the calendar to your lab time and background.

CRTP is entirely hands-on and PowerShell-heavy. This plan is built around **doing** each technique in the lab, not just reading — because that's what the 24-hour exam tests.

> Prerequisite: basic comfort with Windows and PowerShell. If you're new to PowerShell, spend a few days on the basics first — you'll use it constantly.

---

## Week 1 — Fundamentals and Enumeration

- [Active Directory fundamentals](../methodology/01-active-directory-fundamentals.md) — domains, forests, Kerberos, ACLs, trusts. **Get Kerberos solid** — most attacks build on it
- [Enumeration](../methodology/02-enumeration.md) — learn **PowerView** thoroughly
- Set up access to the [official lab](../labs/official-lab.md) (or [build your own](../labs/building-your-own-lab.md))
- Practise enumerating users, groups, ACLs, SPNs, delegation, and trusts
- Start **BloodHound** — collect and explore attack paths

**Goal:** enumerate an AD environment thoroughly and read the findings.

## Week 2 — Local Escalation and Lateral Movement

- [Local privilege escalation](../methodology/03-local-privilege-escalation.md) — the Windows misconfiguration surface
- [Lateral movement](../methodology/04-lateral-movement.md) — **Mimikatz** for credentials/tickets, PtH/PtT, PowerShell Remoting
- Practise: gain local admin, harvest credentials, move to another machine, repeat
- Get comfortable with credential/ticket theft and reuse

**Goal:** move fluently between machines using stolen authentication material.

## Weeks 3–4 — Domain Privilege Escalation (the core)

Budget the most time here — this is the heart of CRTP.

- [Domain privilege escalation](../methodology/05-domain-privilege-escalation.md)
- **Kerberoasting** and **AS-REP roasting** — request and crack offline
- **Delegation abuse** — unconstrained, constrained, RBCD; understand what each permits
- **ACL abuse** — the dangerous rights and the escalation chains (use BloodHound to find them)
- **Rubeus** for the Kerberos techniques
- Practise each technique in the lab until you understand *why* it works

**Goal:** reach domain privilege through feature abuse, understanding each path.

## Week 5 — Persistence and Cross-Trust

- [Domain persistence](../methodology/06-domain-persistence.md) — Golden/Silver tickets, DCSync, and what each represents
- [Cross-trust attacks](../methodology/07-cross-trust-attacks.md) — intra-forest (child→parent via SID History) and cross-forest
- Practise in a multi-domain lab setup
- **Map trusts and practise the diagramming discipline** you'll need in the exam

**Goal:** achieve and understand full domain/forest compromise and persistence.

## Week 6 — Defence, Detection, and Consolidation

- [Defence and detection](../methodology/08-defense-and-detection.md) — the "and defending" half; know the detection and mitigation for every technique
- Practise detecting your own attacks in the event logs
- Run BloodHound defensively
- **Practise the full chain end to end**, timed, taking notes as you go
- Build your **personal exam playbook** from your notes

**Goal:** run the whole methodology unaided, and know how to defend against each step.

## Exam preparation

- **Consolidate your notes** into a clear, ordered playbook — this is your most important exam asset
- **Practise the full kill chain** repeatedly until enumeration → escalation → movement → cross-trust is automatic
- **Practise note-taking and time management** — 24 hours across 5 targets in multiple domains rewards organisation
- **Practise the report** — document a full lab compromise as if it were the exam

---

## Readiness criteria

- [ ] Kerberos flow (TGT/TGS/KDC/krbtgt) understood cold
- [ ] Fluent with PowerView enumeration
- [ ] Comfortable reading BloodHound attack paths
- [ ] Can gain local admin and harvest credentials/tickets
- [ ] Can move laterally with PtH/PtT and PowerShell Remoting
- [ ] Can Kerberoast and AS-REP roast, and crack offline
- [ ] Understand and can abuse all three delegation types
- [ ] Can find and abuse dangerous ACL chains
- [ ] Understand Golden/Silver tickets and DCSync (and their detection)
- [ ] Can move across domains and forests (SID History, trusts)
- [ ] Know the defence and detection for every technique
- [ ] Have a personal playbook and can run the full chain unaided
- [ ] Have practised documenting a full compromise

Track progress in [progress-tracker.md](progress-tracker.md).

## Exam-day approach

- **Enumerate relentlessly.** The path is a misconfiguration you have to find. When stuck, enumerate more.
- **Take notes continuously** — every finding, command, and credential.
- **Diagram the environment** — domains, forests, trusts, what you control, and where you can reach.
- **Think in features** — "what does this legitimate capability let me do?"
- **Use the full 24 hours.** It's a marathon; methodical beats fast.
- **When stuck, go back to enumeration** — you missed something.
