# How to Write an Active Directory Assessment Report

A practical guide to documenting an AD red team assessment, tuned to CRTP's feature-abuse focus.

## Who reads it

- **Technical staff** — need the detail to reproduce, understand, and fix each finding
- **Management** — need the impact and the priorities in business terms

Good reports serve both, layered from an executive summary down to technical detail.

## Structure

### 1. Executive summary
Plain-language overview: what was assessed, the overall security posture of the AD environment, the most significant findings, and the headline recommendations. State the impact in business terms — "an attacker starting from a standard user account could achieve full control of the domain" is clearer than a list of Kerberos techniques.

### 2. Scope and methodology
What was in scope (domains, forests, systems), the timeframe, and the approach. For AD, note that the assessment focused on misconfigurations and feature abuse (as CRTP does).

### 3. Attack path narrative
**The heart of an AD report.** Tell the story of the compromise as a path: initial foothold → enumeration findings → each escalation and lateral move → domain compromise → cross-trust movement. This shows how individually-modest misconfigurations chained into full compromise, which is exactly how AD attacks work and what defenders most need to understand.

### 4. Findings
Each finding documented with:

| Element | Purpose |
|---|---|
| **Title** | The specific misconfiguration (e.g. "Kerberoastable service account with weak password") |
| **Severity** | Risk rating |
| **Description** | The misconfiguration and the feature being abused |
| **Impact** | What it allowed in the attack path |
| **Evidence** | Commands and output demonstrating it (from the authorised environment) |
| **Remediation** | The specific fix |
| **Detection** | How to detect this abuse — valuable because these are legitimate features |

The **detection** element is distinctive to AD/feature-abuse reporting: since the techniques use legitimate functionality, telling defenders what the abuse looks like in their logs is as valuable as telling them how to prevent it.

### 5. Remediation roadmap
Prioritised fixes: quick wins (reset a weak service account password) through structural changes (implement tiered administration, audit ACLs). Map to the defences in [Phase 8](../methodology/08-defense-and-detection.md).

### 6. Appendices
Full command logs, enumeration output, trust diagrams.

## What makes an AD report good

- **The path narrative is clear** — a reader understands how a low-privileged foothold became domain compromise
- **Findings pair attack with defence** — each misconfiguration has both a fix and a detection method
- **Impact is in business terms** — "full control of the domain and all its data" not just "obtained krbtgt hash"
- **Remediation is specific and actionable** — "rotate this service account's password and make it 25+ characters or convert to a gMSA," not "improve Kerberos security"
- **A trust diagram is included** for multi-domain/forest environments — it's the clearest way to convey the topology and the cross-trust path

## The CRTP-specific angle

Because everything is feature abuse, the report's most useful message is often: **"nothing here is a software vulnerability — it's all configuration."** That reframes remediation from "patch these systems" to "fix these misconfigurations and monitor for this abuse," which is both accurate and actionable. It's the essence of what the certification teaches.
