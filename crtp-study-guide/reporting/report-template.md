# Active Directory Assessment Report — Template

> A reusable skeleton. Use **lab/fictional data only** when practising. Replace bracketed placeholders.

---

# Active Directory Security Assessment

**Client/Environment:** [Name]
**Assessment type:** Active Directory Red Team Assessment
**Date:** [Date range]
**Author:** [Your name]
**Version:** [1.0]
**Classification:** Confidential

---

## 1. Executive Summary

[2–4 short paragraphs in plain language: what was assessed, the overall AD security posture, the most significant findings, and the key recommendations. State whether full domain/forest compromise was achievable and from what starting point.]

**Summary of findings:**

| Severity | Count |
|---|---|
| Critical | [n] |
| High | [n] |
| Medium | [n] |
| Low | [n] |

**Key outcome:** [e.g. "Starting from a standard domain user, full Domain Admin and forest-level compromise was achieved through misconfigurations and feature abuse — no software vulnerabilities were required."]

---

## 2. Scope and Methodology

**In scope:** [Domains, forests, systems]
**Timeframe:** [Dates]
**Approach:** Assessment of the Active Directory environment focusing on misconfigurations, excessive permissions, and feature abuse (Kerberos, delegation, ACLs, trusts).

---

## 3. Attack Path Narrative

[The story of the compromise as a path:]

1. **Initial foothold:** [Where you started]
2. **Enumeration findings:** [Key misconfigurations discovered]
3. **Local privilege escalation:** [How, if needed]
4. **Lateral movement:** [How you moved and to where]
5. **Domain privilege escalation:** [The technique that reached domain privilege]
6. **Domain compromise:** [Reaching DA/equivalent]
7. **Cross-trust movement:** [Reaching other domains/forests]

[Include a trust/topology diagram.]

---

## 4. Findings

### 4.1 [Finding Title]

| | |
|---|---|
| **Severity** | [Critical/High/Medium/Low] |
| **Feature abused** | [Kerberos / delegation / ACL / trust / etc.] |
| **Affected objects** | [Accounts / systems] |

**Description**
[The misconfiguration and the legitimate feature being abused.]

**Impact**
[What it allowed in the attack path, in business terms.]

**Evidence**
[Commands and output from the authorised environment.]

**Remediation**
[The specific fix.]

**Detection**
[How to detect this abuse in logs — since it uses legitimate features.]

---

*(Repeat 4.x for each finding, ordered by severity.)*

---

## 5. Remediation Roadmap

**Immediate (Critical/High):**
- [Quick, high-impact fixes]

**Short-term (Medium):**
- [Configuration improvements]

**Strategic:**
- [Tiered administration, ACL audit programme, credential protection, monitoring]

---

## 6. Appendices

**Appendix A — Trust and topology diagram**
[The environment map.]

**Appendix B — Command log**
[Detailed commands and output.]

**Appendix C — Enumeration data**
[Supporting output.]
