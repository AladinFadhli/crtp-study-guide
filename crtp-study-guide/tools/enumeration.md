# Enumeration Tools

For [Phase 2 — Enumeration](../methodology/02-enumeration.md) and trust mapping in [Phase 7](../methodology/07-cross-trust-attacks.md).

> Use only against the official lab or AD you own/are authorised to test.

## PowerView — the primary CRTP enumeration tool

A PowerShell toolkit for querying Active Directory. Learn it thoroughly — it's central to the course. What it enumerates:

| Capability | What you get |
|---|---|
| Users and groups | Domain users, group memberships, high-value groups |
| Computers | Domain computers, DCs, operating systems |
| ACLs | Object permissions — finding dangerous rights |
| Trusts | Domain and forest trusts, direction, type |
| Sessions | Where users (especially privileged ones) are logged in |
| Delegation | Unconstrained, constrained, and RBCD settings |
| SPNs | Kerberoastable accounts |
| GPOs | Group policy and who can edit them |

PowerView is the workhorse — most enumeration questions and lab tasks route through it. Know how to query each of the above.

## BloodHound / SharpHound

**SharpHound** collects AD data; **BloodHound** graphs it into **attack paths**.

- Turns exhaustive enumeration into a visual map from what you control to what you want (e.g. Domain Admin)
- Reveals non-obvious paths through ACLs, sessions, and group memberships that would be enormous effort to correlate by hand
- **Also a defensive tool** — defenders run it to find and prune the same paths

BloodHound's core value: **AD compromise is usually a path someone found, not an exploit someone ran** — and BloodHound finds the paths.

## Native and built-in enumeration

Useful when you want to blend in or PowerView isn't available:

| Tool | Purpose |
|---|---|
| **AD PowerShell module** | Native AD queries (Get-ADUser, Get-ADComputer, etc.) |
| **net commands** | net user, net group, net view — basic enumeration |
| **LDAP queries** | Direct directory queries |
| **setspn** | Enumerate SPNs natively |
| **nltest** | Enumerate trusts and DCs natively |

Knowing the native equivalents matters because they're always available and generate less unusual activity than dropping tooling.

## The discipline

Enumeration tools gather data; *you* build the picture that reveals the path. PowerView and BloodHound accelerate the work, but the skill CRTP tests is recognising the misconfiguration or path in what they return — and that's understanding, not tool operation.
