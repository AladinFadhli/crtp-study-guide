# Phase 4 — Lateral Movement

Moving from one compromised machine to others across the domain, using credentials and tickets rather than exploits. This is how a single foothold becomes control of many machines — and eventually the domain.

> Conceptual and methodological, in the official lab or your own. See [ETHICS.md](../ETHICS.md).

---

## The core idea

Lateral movement in AD is about **reusing authentication material** — passwords, hashes, and Kerberos tickets — to access other machines where those credentials are valid. It's an identity problem, not an exploitation problem. This is pure feature abuse: you're using Windows authentication exactly as designed, just with credentials you shouldn't have.

## Credential and ticket theft

Lateral movement starts with obtaining authentication material, typically after gaining local admin ([Phase 3](03-local-privilege-escalation.md)):

- **Password hashes** — from the local SAM or from memory
- **Kerberos tickets** — TGTs and service tickets in memory
- **Plaintext credentials** — from memory, files, or configuration
- **Cached credentials** — from previous logons

**Mimikatz** (and its PowerShell forms) is the central tool for extracting these from memory on a machine where you have admin — a defining CRTP tool.

## Lateral movement techniques

| Technique | The idea (feature being abused) |
|---|---|
| **Pass-the-Hash (PtH)** | Authenticate with an NTLM hash without the plaintext — NTLM accepts the hash |
| **Pass-the-Ticket (PtT)** | Inject a stolen Kerberos ticket and use it — Kerberos accepts a valid ticket |
| **Overpass-the-Hash / Pass-the-Key** | Use an NTLM hash or key to obtain Kerberos tickets |
| **Credential reuse** | The same local admin password across many machines lets you sweep the network |
| **Remote execution** | Using valid credentials to execute on remote hosts (PowerShell Remoting/WinRM, WMI, PsExec-style, scheduled tasks) |

**The recurring theme:** each technique reuses legitimate authentication material through legitimate mechanisms. There's no exploit — the "vulnerability" is that you obtained credentials you shouldn't have, and AD trusts them.

## PowerShell Remoting

CRTP leans heavily on **PowerShell Remoting (WinRM)** for moving between machines — it's a legitimate administrative feature, which is exactly why it's useful to an attacker who has credentials. Understand how to use it to run commands and establish sessions on remote hosts.

## Finding where to move

Lateral movement is directed by enumeration ([Phase 2](02-enumeration.md)):
- **Where are your credentials valid?** (local admin access enumeration)
- **Where are privileged users logged in?** (session enumeration — a Domain Admin's session is a target)
- **What's the path to higher privilege?** (BloodHound)

The pattern: harvest credentials on machine A → find where they're valid or find a privileged user's session → move to machine B → harvest more → repeat, climbing toward domain privilege.

## Keeping track

In a multi-domain environment, maintain a living map: which machines you control, which credentials/tickets you hold, and where each is valid. Lateral movement confusion — losing track of what works where — is a major time sink on the exam.

## Defence and detection

- **Credential Guard** and **LSASS protection** — make credential theft from memory harder
- **Least privilege** — don't make users local admin unnecessarily; unique local admin passwords (LAPS)
- **Restrict lateral movement** — network segmentation, restricting who can use remote management
- **Monitoring** — detect PtH/PtT patterns, unusual remote executions, and Mimikatz-like behaviour
- **Tiered administration** — keep privileged accounts off lower-tier machines so their credentials aren't there to steal

## Tools

See [tools/exploitation-tooling.md](../tools/exploitation-tooling.md) for Mimikatz, Rubeus, and remote execution tooling.

---

## Phase checklist

- [ ] Harvested credentials/tickets from a compromised machine
- [ ] Identified where those credentials are valid
- [ ] Located privileged user sessions worth targeting
- [ ] Moved laterally using PtH/PtT/credential reuse via legitimate mechanisms
- [ ] Updated the map of controlled machines and valid credentials
- [ ] Recorded each technique and its defence for the report

➡️ Next: [Phase 5 — Domain Privilege Escalation](05-domain-privilege-escalation.md)
