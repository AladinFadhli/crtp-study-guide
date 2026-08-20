# Phase 2 — Enumeration

The heart of CRTP. In Active Directory, the attack path is almost always an enumeration finding — a misconfiguration, an excessive right, a delegation, a trust. Thorough enumeration *is* the skill the certification tests.

> For authorised testing only, in the official lab or your own. See [ETHICS.md](../ETHICS.md).

---

## Why enumeration dominates

Because the environment is patched and attacks are feature abuse, there's no scanner that hands you the answer. You compromise AD by **understanding the environment better than its administrators do** — finding the misconfigured permission or forgotten delegation that creates a path. That understanding comes entirely from enumeration.

The CRTP maxim: **enumerate, then enumerate again.** When you're stuck, you haven't found the path yet — go deeper.

## What to enumerate

CRTP enumeration is systematic. From any domain context (even a low-privileged user), gather:

### Users and groups
- All domain users and their attributes
- Group memberships, especially high-value groups (Domain Admins, Enterprise Admins)
- Users with interesting attributes (SPNs, "does not require pre-auth", descriptions containing secrets)
- Nested group memberships

### Computers
- All domain computers and their roles
- Operating systems (older ones may be weaker)
- Domain Controllers
- Servers running interesting services

### Access and permissions
- **ACLs** on users, groups, computers, and the domain object — looking for dangerous rights (GenericAll, WriteDACL, etc.)
- Local admin access on machines
- **Group Policy** and who can edit which GPOs

### Kerberos-relevant findings
- **SPNs** — accounts with Service Principal Names are Kerberoastable
- **Accounts without Kerberos pre-authentication** — AS-REP roastable
- **Delegation settings** — unconstrained, constrained, and resource-based constrained delegation

### Trusts
- Domain trusts (within the forest)
- Forest trusts (to other forests)
- Trust direction and type — this defines cross-domain and cross-forest attack paths

## Enumeration approaches

- **PowerView** — the primary CRTP enumeration tool; a PowerShell toolkit for querying AD (users, groups, ACLs, trusts, sessions, delegation). Learn it thoroughly.
- **Native tools** — AD PowerShell module, `net` commands, LDAP queries. Useful when you want to blend in or PowerView isn't available.
- **BloodHound / SharpHound** — collects AD data and **graphs attack paths** to high-value targets, turning enumeration into a visual map. Extremely powerful for spotting non-obvious paths.
- **LDAP queries** — direct directory queries.

## Turning enumeration into paths

The goal isn't data for its own sake — it's finding the **path**. Look for:
- A user you control with a dangerous ACL right over a privileged object
- An SPN account whose ticket you can crack
- A delegation misconfiguration you can abuse
- Local admin access that yields credentials for the next hop
- A trust that lets you move to another domain or forest

**BloodHound's value** is exactly this: it computes the shortest path from what you control to what you want (e.g. Domain Admin), across ACLs, sessions, and group memberships that would take enormous effort to correlate by hand.

## Session enumeration

Finding **where privileged users are logged in** is crucial — if a Domain Admin has a session on a machine you can compromise, you can potentially steal their credentials or tickets. Enumerating sessions across the domain reveals these opportunities.

## The discipline

Take structured notes of everything: every user, group, ACL finding, SPN, delegation, trust, and session. In a multi-domain, multi-forest environment you cannot hold it in your head, and the path often emerges from correlating findings you gathered at different times.

## Tools

See [tools/enumeration.md](../tools/enumeration.md) for PowerView, BloodHound, and native enumeration.

---

## Phase checklist

- [ ] All users, groups, and high-value group memberships enumerated
- [ ] Computers and DCs identified
- [ ] ACLs checked for dangerous rights over objects you can reach
- [ ] SPNs and AS-REP-roastable accounts found
- [ ] Delegation settings enumerated
- [ ] Trusts mapped (direction and type)
- [ ] Sessions of privileged users located
- [ ] BloodHound run and attack paths reviewed
- [ ] Everything recorded

➡️ Next: [Phase 3 — Local Privilege Escalation](03-local-privilege-escalation.md)
