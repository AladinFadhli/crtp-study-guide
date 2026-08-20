# Phase 7 — Cross-Trust Attacks (Domains and Forests)

The CRTP exam environment has **multiple domains and forests**, so moving across trust boundaries is essential. This phase covers abusing trust relationships to expand from one domain to others and across forests.

> Conceptual and methodological, in the official lab or your own. See [ETHICS.md](../ETHICS.md).

---

## Why trusts matter for CRTP

The exam explicitly spans multiple domains and forests. Compromising one domain is often just the start — the goal (command execution on all target servers) requires moving across trust boundaries. Understanding trusts is therefore not optional for CRTP.

## Trust fundamentals

A **trust** allows authentication between domains or forests. Key properties:

- **Direction** — one-way or two-way. A trusts B doesn't necessarily mean B trusts A. Direction determines who can access what.
- **Transitivity** — transitive trusts extend to further trusted domains; non-transitive don't.
- **Type** — parent-child (automatic within a forest), tree-root, external, forest, and shortcut trusts.

**Within a forest**, all domains trust each other transitively — which is why **the forest, not the domain, is the security boundary**. Compromising one domain in a forest can lead to the others.

## Intra-forest escalation (child to parent)

Within a single forest, domains trust each other, and this can be abused to move from a child domain to the forest root:

- **SID History abuse** — the SID History attribute lets an account carry SIDs from another domain. Abusing it (e.g. injecting the Enterprise Admins SID) can grant forest-level privilege.
- **Cross-domain Golden Tickets** — a forged ticket can include a SID History claiming privileged group membership in the parent domain.

**The key concept:** because intra-forest trust is inherent and transitive, compromising a child domain's krbtgt can be leveraged (via SID History in a forged ticket) toward Enterprise Admin in the forest root. This is why **domain compromise within a forest tends toward forest compromise** — a central CRTP lesson.

## Inter-forest attacks (across forests)

Forest trusts are a genuine security boundary, but attacks still exist where trust relationships and configurations allow:

- **Trust account abuse** — the trust relationship itself involves accounts whose keys can be relevant.
- **Kerberoasting across trusts** — requesting service tickets for accounts in a trusted forest.
- **Abusing trust direction** — where a two-way trust or specific configuration permits access.
- **SID filtering** — a defence that, when relaxed or misconfigured, can allow SID History-based attacks across a forest boundary. Understanding whether SID filtering is enforced is key to whether cross-forest SID abuse is possible.

Cross-forest attacks are more constrained than intra-forest ones, and often depend on specific misconfigurations or trust settings — which is exactly what enumeration must uncover.

## The methodology across trusts

1. **Enumerate all trusts** — direction, type, transitivity ([Phase 2](02-enumeration.md))
2. **Map the trust topology** — draw which domains and forests trust which, and in which direction
3. **Identify the path** — how a compromise in your current domain can reach the target across trusts
4. **Move across the boundary** — using SID History, cross-domain tickets, or trust-account abuse as the configuration allows
5. **Repeat the kill chain** in the new domain (enumerate → escalate → move)

## Keeping the map

With multiple domains and forests, a **trust diagram is essential**. Track: which domains/forests exist, the trust relationships and their direction, what you control in each, and your path toward the remaining targets. This is the single most valuable artefact for staying oriented in a multi-domain exam.

## Defence and detection

- **SID filtering** — enforce it on trusts to prevent SID History abuse across boundaries
- **Selective authentication** on forest trusts — restrict what trusted principals can access
- **Minimise and audit trusts** — remove unnecessary trusts; understand what each permits
- **Monitor cross-domain authentication** for anomalies
- **Tiered administration** across the forest

## Tools

See [tools/enumeration.md](../tools/enumeration.md) for trust enumeration (PowerView, BloodHound) and [tools/exploitation-tooling.md](../tools/exploitation-tooling.md) for the ticket-based techniques.

---

## Phase checklist

- [ ] All trusts enumerated (direction, type, transitivity)
- [ ] Trust topology diagrammed
- [ ] Intra-forest escalation path (child→parent via SID History) understood
- [ ] Cross-forest possibilities assessed against SID filtering/trust config
- [ ] Path to remaining targets across trusts identified
- [ ] Movement across boundaries achieved as configuration allows
- [ ] Trust abuse recorded with defences (SID filtering, selective auth) for the report

➡️ Next: [Phase 8 — Defence and Detection](08-defense-and-detection.md)
