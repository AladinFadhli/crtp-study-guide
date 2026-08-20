# Building Your Own AD Lab

A personal Active Directory lab supplements the official one, letting you practise specific techniques freely on an environment you fully control.

> Everything runs on an isolated network you own. Never point AD tooling at anything you don't own or aren't authorised to test.

## What to build

A minimal enterprise-like AD environment:
- **A Domain Controller** (Windows Server) running AD DS and DNS
- **One or more member servers/workstations** joined to the domain
- **An attacker machine** (or use a domain-joined machine as your foothold)
- Deliberately introduced **misconfigurations** to practise against

For trust practice, add a **second domain or forest** with a trust relationship.

## Requirements

AD labs are RAM-hungry. A DC plus a couple of members plus your attacker context realistically wants **32 GB** to be comfortable; you can economise with fewer/smaller VMs. Windows Server and Windows evaluation editions are available from Microsoft for time-limited lab use.

## Approaches

**Manual build** — install Windows Server, promote a DC, create users/groups/SPNs, configure delegation and ACLs, and introduce the misconfigurations yourself. Slow, but you learn an enormous amount about how AD actually works — which is exactly the understanding CRTP tests.

**Automated build** — several well-known open-source projects stand up a deliberately-vulnerable AD lab with common misconfigurations preconfigured (roastable accounts, dangerous ACLs, delegation issues, trust misconfigurations). Faster to a practising state; excellent for drilling specific techniques.

## What to practise

Introduce and then abuse each CRTP technique:
- **Kerberoasting** — create service accounts with SPNs and weak passwords
- **AS-REP roasting** — set accounts to not require pre-authentication
- **ACL abuse** — grant dangerous rights (GenericAll, WriteDACL) and practise the chains
- **Delegation** — configure unconstrained, constrained, and RBCD, and abuse each
- **Lateral movement** — practise PtH/PtT and PowerShell Remoting between machines
- **Persistence** — practise Golden/Silver tickets and DCSync (then practise *detecting* them)
- **Trusts** — build a multi-domain forest and practise cross-trust movement

## The defensive dimension

Because CRTP is "attacking *and defending*," use your lab to practise **detection** too:
- Enable AD auditing and watch what each attack looks like in the event logs
- Run BloodHound defensively to find the paths you created
- Practise the hardening from [Phase 8](../methodology/08-defense-and-detection.md) and confirm it closes the paths

This dual practice — attack, then detect and defend — is what makes the knowledge durable and matches the course's intent.

## Reset discipline

Snapshot the DC and members before each attack run so you can roll back. AD state breaks easily; snapshots keep you practising instead of rebuilding.
