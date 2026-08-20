# Phase 3 — Local Privilege Escalation

Escalating from a standard user to local administrator on a machine. Local admin is the stepping stone to credential theft and lateral movement, so it's a recurring need throughout the CRTP chain.

> Conceptual and methodological, in the official lab or your own. See [ETHICS.md](../ETHICS.md).

---

## Why local admin matters in AD

Local administrator on a machine lets you:
- Dump credentials cached on that machine (feeding lateral movement)
- Steal Kerberos tickets in memory
- Access sensitive files and configuration
- Run tooling that requires elevation

In the AD kill chain, local privilege escalation is often the bridge between "I have a foothold" and "I have credentials for the next hop."

## Local escalation categories (Windows)

CRTP covers the standard Windows privilege escalation surface, checked through enumeration:

| Category | The idea |
|---|---|
| **Unquoted service paths** | A service path with spaces and no quotes lets you place a binary that runs with the service's privileges |
| **Weak service permissions** | A service you can reconfigure or whose binary you can replace |
| **Weak registry permissions** | Modifiable service configuration in the registry |
| **AlwaysInstallElevated** | A policy misconfiguration allowing installs as SYSTEM |
| **DLL hijacking** | A program loading a DLL from a location you can write to |
| **Scheduled tasks** | Tasks running with higher privileges that you can influence |
| **Stored credentials** | Credentials in files, registry, or the credential manager |
| **Token privileges** | Certain assigned privileges (e.g. SeImpersonate) enable escalation |
| **Unpatched local issues** | (Less relevant in a fully-patched CRTP lab, but conceptually part of the surface) |

## The feature-abuse framing

Consistent with the CRTP philosophy, the emphasis is on **misconfigurations** — a service the vendor or admin set up insecurely, a permission granted too broadly — rather than memory-corruption exploits. In a fully-patched environment, the escalation path is almost always a configuration issue that enumeration reveals.

## Enumeration for local escalation

Automated enumeration tools check these categories quickly:
- **PowerUp** (PowerShell) — checks for common Windows privilege escalation misconfigurations
- **WinPEAS** — comprehensive Windows privilege escalation enumeration
- **Seatbelt** — security-relevant host survey

Read their output for the flagged misconfiguration, then understand *why* it's exploitable before acting — the same discipline as all AD work.

## After local admin

Once you have local admin on a machine, the immediate goals are:
1. **Harvest credentials** — dump what's cached or in memory (feeds [lateral movement](04-lateral-movement.md))
2. **Steal tickets** — Kerberos tickets in memory can be reused
3. **Establish your position** — understand what this machine gives you access to

## Defence and detection

The CRTP dual perspective — every technique has a defence:
- **Fix the misconfigurations** — quote service paths, tighten service and registry permissions, remove AlwaysInstallElevated
- **Least privilege** — don't run services as SYSTEM unnecessarily
- **Credential Guard** — protects credentials in memory
- **Monitoring** — detect service changes, unusual process creation, and known privilege-escalation tool behaviour

## Tools

See [tools/exploitation-tooling.md](../tools/exploitation-tooling.md) for PowerUp, WinPEAS, and credential-access tooling.

---

## Phase checklist

- [ ] Ran local privilege escalation enumeration
- [ ] Identified the misconfiguration providing a path
- [ ] Understood why it's exploitable before acting
- [ ] Achieved local admin
- [ ] Harvested credentials and tickets from the machine
- [ ] Noted what the new access enables
- [ ] Recorded the finding and its defence for the report

➡️ Next: [Phase 4 — Lateral Movement](04-lateral-movement.md)
