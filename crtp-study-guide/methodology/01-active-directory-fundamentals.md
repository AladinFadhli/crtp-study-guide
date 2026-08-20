# Phase 1 — Active Directory Fundamentals

Before attacking Active Directory you must understand how it works. CRTP attacks are abuse of legitimate AD features, so the features *are* the attack surface. This foundation makes every later phase make sense.

---

## What Active Directory is

**Active Directory (AD)** is Microsoft's directory service for managing identity and access across an enterprise Windows network. It's a single, interconnected system holding users, computers, groups, and policies — which is exactly what makes it both central to organisations and rich in attack paths.

## Core structural concepts

| Concept | What it is |
|---|---|
| **Domain** | An administrative boundary containing objects (users, computers, groups) |
| **Domain Controller (DC)** | A server running AD DS; holds the domain database (NTDS.dit) |
| **Forest** | One or more domains sharing a schema and global catalog; the top-level security boundary |
| **Tree** | A hierarchy of domains sharing a contiguous namespace |
| **Organizational Unit (OU)** | A container for organising objects and delegating administration |
| **Global Catalog** | A partial replica of all objects across the forest |
| **Schema** | The definition of object types and attributes |
| **Trust** | A relationship allowing authentication across domains/forests |

**The security boundary is the forest, not the domain** — a critical CRTP concept. Domains within a forest trust each other, so compromising one domain can lead to the whole forest.

## Objects and identifiers

- **SID (Security Identifier)** — uniquely identifies a security principal
- **RID (Relative Identifier)** — the last part of a SID; well-known RIDs matter (e.g. 500 = Administrator)
- **GUID** — globally unique identifier for objects
- **distinguishedName (DN)** — an object's full path in the directory
- **SPN (Service Principal Name)** — links a service to an account; central to Kerberoasting

## Authentication protocols

CRTP is built on understanding these deeply:

### NTLM
A challenge-response protocol, legacy but still widely present. Uses password hashes. Relevant to Pass-the-Hash.

### Kerberos
The primary AD authentication protocol. **Most CRTP attacks are Kerberos feature abuse**, so understand the flow:

1. **AS-REQ / AS-REP** — the client authenticates to the Key Distribution Center (KDC) and receives a **Ticket Granting Ticket (TGT)**
2. **TGS-REQ / TGS-REP** — the client presents the TGT to request a **Service Ticket (TGS)** for a specific service
3. **AP-REQ** — the client presents the service ticket to the service

Key components:
- **KDC** — the Key Distribution Center, running on the DC
- **TGT** — proves you authenticated; used to request service tickets
- **TGS (service ticket)** — grants access to a specific service
- **krbtgt account** — its hash signs all TGTs; compromising it enables Golden Tickets

Understanding *what each ticket is and how it's validated* is the foundation for AS-REP roasting, Kerberoasting, delegation attacks, and Golden/Silver tickets — the heart of CRTP.

## Groups and privileges

High-value groups to know:
- **Domain Admins** — full control of the domain
- **Enterprise Admins** — full control of the forest
- **Administrators**, **Account Operators**, **Server Operators**, **Backup Operators** — privileged built-in groups, each abusable in specific ways
- **DnsAdmins** — historically abusable for code execution

## Group Policy

**Group Policy Objects (GPOs)** centrally configure users and computers. Misconfigured GPO permissions are an attack path — if you can edit a GPO, you can affect every object it applies to.

## Access control

- **ACLs (Access Control Lists)** and **ACEs (Access Control Entries)** define who can do what to an object
- Dangerous rights: **GenericAll, GenericWrite, WriteDACL, WriteOwner, WriteProperty, AllExtendedRights, ForceChangePassword**
- **Misconfigured ACLs are one of the richest CRTP attack surfaces** — excessive rights on users, groups, or the domain object itself create escalation paths

## Why this matters for CRTP

Every attack in the following phases is the abuse of something defined here — a Kerberos ticket, a delegation setting, an ACL, a trust, a group membership. There are no exploits because the environment is patched. **The features are the attack surface**, so knowing them cold is the prerequisite for everything.

---

## Key terms to know cold

- Domain, forest (the security boundary), DC, OU, trust
- SID/RID (RID 500 = Administrator), SPN
- Kerberos flow: TGT, TGS, KDC, krbtgt
- NTLM vs Kerberos
- High-value groups (Domain Admins, Enterprise Admins)
- Dangerous ACL rights (GenericAll, WriteDACL, etc.)
- GPOs as an attack surface

➡️ Next: [Phase 2 — Enumeration](02-enumeration.md)
