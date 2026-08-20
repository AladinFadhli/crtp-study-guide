# Phase 5 — Domain Privilege Escalation

Escalating from a normal domain user to domain-level privilege (Domain Admin or equivalent). This is the core of CRTP — the Kerberos and ACL feature-abuse techniques that define the certification.

> Conceptual and methodological, in the official lab or your own. See [ETHICS.md](../ETHICS.md).

---

## The CRTP heart

This phase is where CRTP's signature techniques live. All are **abuse of legitimate Kerberos and AD features** — none are exploits. Understanding each is understanding both the attack and its defence.

## Kerberos-based escalation

### Kerberoasting
**The feature:** any authenticated user can request a service ticket (TGS) for any account with an SPN. The ticket is encrypted with the service account's password hash.
**The abuse:** request tickets for SPN accounts, then crack them **offline** to recover the service account's password. Service accounts are often over-privileged, making this a common escalation route.
**Defence:** strong, long service account passwords (or gMSAs), least privilege for service accounts, monitoring for abnormal ticket requests.

### AS-REP Roasting
**The feature:** accounts with "do not require Kerberos pre-authentication" set will return crackable material in the AS-REP.
**The abuse:** request that material for such accounts and crack it offline.
**Defence:** require pre-authentication (avoid disabling it); strong passwords.

## Delegation abuse

Delegation lets a service act on behalf of a user — a legitimate feature that's dangerous when misconfigured. A major CRTP topic.

| Delegation type | The abuse (conceptually) |
|---|---|
| **Unconstrained delegation** | A machine/account with unconstrained delegation stores the TGTs of users who authenticate to it. Compromise it, and you can capture privileged TGTs — including, in the right conditions, a Domain Admin's or a DC's |
| **Constrained delegation** | An account configured to delegate to specific services can be abused to impersonate users to those services (including impersonating privileged users) |
| **Resource-Based Constrained Delegation (RBCD)** | If you can write to a computer object's delegation attribute, you can configure delegation that lets you impersonate any user to that machine |

Delegation is one of the richest CRTP escalation surfaces because the features are powerful and often misconfigured. Understanding *what each delegation type permits* is the key.

## ACL-based escalation

Misconfigured Active Directory permissions create direct escalation paths. If a principal you control has a dangerous right over a privileged object, you can abuse it:

| Right | The abuse |
|---|---|
| **GenericAll / GenericWrite** | Full or broad control over the target object |
| **WriteDACL** | Modify the object's permissions to grant yourself more |
| **WriteOwner** | Take ownership, then grant yourself rights |
| **ForceChangePassword** | Reset a target user's password |
| **AllExtendedRights** | Includes rights like password reset and DCSync-relevant rights |

**Example path (conceptual):** you control user A → A has WriteDACL over group B → you add yourself to B → B has GenericAll over user C (a Domain Admin) → you reset C's password or take control. BloodHound excels at finding exactly these chains.

## Other escalation avenues

- **GPO abuse** — if you can edit a GPO, you can affect every object it applies to (e.g. adding a local admin, running a scheduled task)
- **DnsAdmins** — historically abusable for code execution on a DC
- **Privileged group abuse** — the specific rights of Account Operators, Backup Operators, Server Operators each enable escalation in particular ways

## The unifying principle

Every technique here is a **legitimate capability used the way an attacker would**: Kerberos issuing tickets, delegation allowing impersonation, ACLs granting rights, GPOs applying configuration. There are no CVEs. This is precisely why understanding them makes you able to *defend* AD — you learn to spot the misconfiguration before an attacker abuses it.

## Reaching Domain Admin

The escalation chain typically ends by reaching an account or capability equivalent to Domain Admin, often via one of:
- Kerberoasting a privileged service account
- Abusing delegation to impersonate a DA
- An ACL chain culminating in control of a privileged object
- Capturing a privileged TGT via unconstrained delegation

From there you can move to [domain persistence](06-domain-persistence.md).

## Tools

See [tools/exploitation-tooling.md](../tools/exploitation-tooling.md) for Rubeus (Kerberos), PowerView (ACLs and delegation), and BloodHound (path analysis).

---

## Phase checklist

- [ ] Kerberoastable SPN accounts identified and assessed
- [ ] AS-REP-roastable accounts identified
- [ ] Delegation misconfigurations (unconstrained/constrained/RBCD) enumerated and understood
- [ ] Dangerous ACLs over privileged objects mapped (BloodHound)
- [ ] GPO edit rights checked
- [ ] An escalation path to domain privilege identified and understood
- [ ] Each technique recorded with its defence for the report

➡️ Next: [Phase 6 — Domain Persistence and Dominance](06-domain-persistence.md)
