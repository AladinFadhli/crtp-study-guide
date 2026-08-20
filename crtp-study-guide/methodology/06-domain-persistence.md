# Phase 6 — Domain Persistence and Dominance

Once you have domain-level privilege, persistence techniques maintain that control. CRTP covers these so you understand what full compromise looks like — and, critically, how defenders detect and recover from it.

> Conceptual and methodological, in the official lab or your own. These represent total domain compromise and must be understood carefully and used only in authorised environments. See [ETHICS.md](../ETHICS.md).

---

## What domain dominance means

After reaching Domain Admin (or equivalent), an attacker can establish **persistence** that survives password resets and remediation. These techniques represent the deepest level of compromise, which is exactly why defenders fear them and why understanding them matters for detection and recovery.

## The signature persistence techniques (conceptual)

### Golden Ticket
**The feature abused:** the **krbtgt** account's hash signs all TGTs. The KDC trusts any TGT signed with it.
**What it represents:** with the krbtgt hash, an attacker can forge TGTs for any user with any privileges — effectively a master key to the domain that persists until krbtgt is rotated (twice).
**Detection/defence:** rotate the krbtgt password twice on compromise; monitor for anomalous TGTs (unusual lifetimes, users that don't exist).

### Silver Ticket
**The feature abused:** a **service account's** hash signs service tickets for that service.
**What it represents:** with a service account's hash, an attacker can forge service tickets for that specific service without contacting the DC — quieter but narrower than a Golden Ticket.
**Detection/defence:** strong service account passwords, monitoring, and encouraging PAC validation.

### DCSync
**The feature abused:** domain replication. Domain Controllers replicate directory data, including password hashes, using replication rights (**DS-Replication-Get-Changes** and related).
**What it represents:** an account with these rights can *ask* a DC to replicate password data — including the krbtgt hash and any user's hash — without running code on the DC. It looks like legitimate replication.
**Detection/defence:** restrict who has replication rights; monitor for replication requests from non-DC hosts.

### Other persistence techniques (conceptual awareness)
CRTP covers additional dominance and persistence concepts, including:
- **Skeleton Key** — a master password patched into the DC's LSASS (in-memory)
- **DSRM** — abusing the Directory Services Restore Mode account
- **Custom SSP** — a malicious security support provider
- **ACL-based persistence** — planting rights (e.g. AdminSDHolder abuse) that re-grant access
- **AdminSDHolder** — abusing the template that protects privileged accounts to maintain access

You should understand *what each represents* (a way to retain control) and *how it's detected and remediated*, rather than treating them as buttons to press.

## The defender's imperative

Domain persistence is why **full AD compromise requires careful, thorough remediation** — not just resetting the obvious accounts. Recovering from a Golden Ticket means rotating krbtgt (twice); recovering from ACL persistence means auditing and cleaning permissions; recovering from DCSync rights means auditing replication permissions. CRTP's coverage of these teaches defenders what to look for and how to recover, which is a core part of the "and Defending" in the course title.

## Why this is the end of the chain

These techniques represent the attacker having "won" the domain. In a real assessment, demonstrating them (within scope) proves maximum impact; in the exam, reaching this level shows full compromise. In defence, understanding them is what lets an organisation detect a compromise that has reached this depth and recover completely.

## Tools

See [tools/exploitation-tooling.md](../tools/exploitation-tooling.md) for Mimikatz and Rubeus, which implement these techniques for authorised testing.

---

## Phase checklist

- [ ] Understand what Golden and Silver tickets represent and how they persist
- [ ] Understand DCSync and the replication rights it abuses
- [ ] Aware of other persistence techniques (Skeleton Key, DSRM, AdminSDHolder, custom SSP)
- [ ] Understand the detection and remediation for each
- [ ] Recorded findings and, importantly, recovery guidance for the report

➡️ Next: [Phase 7 — Cross-Trust Attacks](07-cross-trust-attacks.md)
