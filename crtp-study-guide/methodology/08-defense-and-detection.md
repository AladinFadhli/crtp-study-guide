# Phase 8 — Defence and Detection

The "and Defending" half of the course. CRTP isn't only about attacking AD — understanding how to detect and prevent each technique is integral, and it's what makes the certification genuinely valuable to defenders and red teamers alike.

---

## Why defence is part of CRTP

The course is called **Attacking *and Defending* Active Directory** for a reason. Because every CRTP technique is the abuse of a legitimate feature, understanding the attack *is* understanding what to monitor and harden. A red teamer who can only attack is half as useful as one who can also tell the organisation how to detect and stop what they did.

## The defensive principles

### Least privilege and tiered administration
The single most impactful defence. Most CRTP attacks depend on over-privileged accounts, excessive ACLs, or privileged credentials being present where they can be stolen.
- **Administrative tiering** — keep Domain Admin credentials off lower-tier machines so they can't be harvested during lateral movement
- **Least privilege** — grant only necessary rights; review group memberships and ACLs
- **Separate admin accounts** — distinct from daily-use accounts, with dedicated privileged workstations

### Credential protection
Lateral movement depends on stealing credentials and tickets:
- **Credential Guard** — isolates secrets from LSASS
- **LAPS** — unique local admin passwords per machine, defeating credential reuse
- **Protected Users group** and **authentication policies** — restrict how privileged accounts can be used

### Kerberos hygiene
- **Strong service account passwords** or **gMSAs** — defeat Kerberoasting
- **Require pre-authentication** — defeat AS-REP roasting
- **Rotate krbtgt** regularly and twice on compromise — limits Golden Tickets
- **Audit and constrain delegation** — unconstrained delegation especially is high-risk

### ACL and configuration hygiene
- **Audit ACLs** — find and remove dangerous rights over privileged objects (the paths BloodHound finds)
- **Secure GPOs** — restrict who can edit them
- **Enforce SID filtering** on trusts

## Detection

Because attacks use legitimate features, detection focuses on **anomalous use** of those features:

| Technique | What to detect |
|---|---|
| **Kerberoasting** | Unusual volume of service ticket requests, especially for RC4 |
| **AS-REP roasting** | AS-REP requests for accounts without pre-auth |
| **Pass-the-Hash/Ticket** | Anomalous logons, tickets used from unexpected hosts |
| **DCSync** | Replication requests from non-DC hosts |
| **Golden/Silver tickets** | Tickets with anomalous lifetimes or for non-existent users; PAC anomalies |
| **Unconstrained delegation abuse** | Unexpected TGTs captured/used |
| **Enumeration** | Abnormal LDAP query volumes, BloodHound-like collection patterns |

Key data sources: **Windows event logs** (authentication, Kerberos, replication events), and a **SIEM** to correlate them. CRTP teaches you what these events look like when an attack is underway.

## The BloodHound dual-use

BloodHound is an attacker's path-finding tool — and a **defender's audit tool**. Defenders run it to find and eliminate the same attack paths before an attacker does. Using it defensively to prune dangerous ACLs and reduce paths to Domain Admin is one of the most effective hardening exercises available.

## Recovery from compromise

Because of persistence techniques ([Phase 6](06-domain-persistence.md)), recovery must be thorough:
- Rotate **krbtgt** twice
- Audit and clean **ACLs** and privileged group memberships
- Review **delegation** and **trust** configurations
- Reset compromised credentials
- Assume persistence may exist and hunt for it

## The value of the dual perspective

This is what makes CRTP knowledge durable: you finish able to both **assess** an AD environment (find the paths) and **advise** on fixing it (close them). For a report, findings paired with concrete detection and remediation are far more valuable than attack narratives alone — see [reporting](../reporting/README.md).

---

## Phase checklist

- [ ] Understand least privilege and tiered administration as primary defences
- [ ] Know credential protections (Credential Guard, LAPS, Protected Users)
- [ ] Know Kerberos hygiene (gMSAs, pre-auth, krbtgt rotation, delegation audit)
- [ ] Understand ACL/GPO/trust hardening
- [ ] Know the detection signal for each attack technique
- [ ] Understand BloodHound as a defensive audit tool
- [ ] Understand thorough recovery from full compromise

⬅️ Back to [README](../README.md) · Next: [tools](../tools/README.md)
