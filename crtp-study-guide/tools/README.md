# Tool Reference

CRTP is built around **PowerShell tooling** for Active Directory. Comfort with PowerShell is essential — the certification uses it throughout. This folder groups the key tools by purpose.

- [Enumeration](enumeration.md) — mapping the AD environment
- [Exploitation tooling](exploitation-tooling.md) — the feature-abuse toolkit

Every tool here is a standard, publicly-documented AD security tool. Use them only against the official lab or an AD environment you own or are authorised to test. Note that much of this tooling is indistinguishable from real attacker tooling — the [ethics](../ETHICS.md) rules are absolute.

> **On PowerShell and evasion:** CRTP's focus is understanding AD attacks, not evading defences (that's covered by more advanced Altered Security certs). But be aware that PowerShell logging, AMSI, and Defender exist and shape how tooling runs in real environments. The concepts matter more than any specific tool invocation.
