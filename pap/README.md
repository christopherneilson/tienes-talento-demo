# "Tienes Talento" — RCT + RD Test of an Identity-Affirmation Intervention

**Setting:** Dominican Republic — students who took the Pruebas Nacionales (national high-school exit exam), cohort 2026.
**Sponsor / partners:** Tether Education, ConsiliumBots, MESCyT (proposed), MINERD (data partner).
**Status:** Pre-analysis plan v1 — locked to commit prior to first treatment assignment.
**Registration:** AEA RCT Registry (pending), AsPredicted (mirror).
**Delivery:** Personalized share-link (WhatsApp/SMS), ~10-minute mobile-first digital flow.
**Implementation:** `pruebas-nacionales-dr-2026.json` (in the private `module-flow-engine` repo).
**Live demo:** [https://www.christopher-neilson.com/tienes-talento-demo/](https://www.christopher-neilson.com/tienes-talento-demo/) — clickable walkthrough with five pre-baked student profiles.

---

## Abstract

We test whether a brief, mobile-delivered intervention — a personalized reveal
of a student's relative performance on the Pruebas Nacionales paired with an
explicit identity-affirmation message ("Tienes Talento") and a concrete
how-to-apply guide — increases the probability that high-performing Dominican
students apply to selective higher-education programs and scholarships. We
combine two designs: (i) a randomized controlled trial (RCT) among
eligible students (those whose best percentile across six reference groups
is ≥ 80) that randomly assigns them to a treatment arm (identity affirmation
+ tier-matched motivational video) or a control arm (apply-guide only), and
(ii) a sharp regression discontinuity (RD) at the eligibility cutoff that
identifies the effect of the eligible-arm bundle on students just above
the percentile threshold versus those just below it. The two designs jointly
decompose the marginal contributions of three mechanisms: information
(reveal), identity (affirmation), and frictions (apply-guide).

---

## Document index

| File | Contents |
|---|---|
| [01-background-and-motivation.md](01-background-and-motivation.md) | DR setting, undermatching evidence, policy stakes, gap in the literature |
| [02-theory-of-change.md](02-theory-of-change.md) | Logic model — information, identity, frictions; mapping mechanisms to estimands |
| [03-intervention-design.md](03-intervention-design.md) | What treated and control students see, mapped to module IDs in the workflow |
| [04-identification-strategy.md](04-identification-strategy.md) | RCT design + RD design + joint identification |
| [05-outcomes-and-hypotheses.md](05-outcomes-and-hypotheses.md) | Primary, secondary, long-term outcomes; pre-specified hypotheses |
| [06-power-and-sample-size.md](06-power-and-sample-size.md) | MDE calculations, RD bandwidth power, cohort feasibility |
| [07-analysis-plan.md](07-analysis-plan.md) | ITT specification, RD estimator, heterogeneity, robustness, multiple testing |
| [08-ethics-and-limitations.md](08-ethics-and-limitations.md) | IRB, consent, spillovers, attrition, generalizability |

---

## Quick-reference design summary

|  | Treatment (T) | Eligible Control (C) | Not Eligible |
|---|---|---|---|
| Eligibility | max percentile ≥ 80 | max percentile ≥ 80 | max percentile < 80 |
| Random assignment | Yes (50%) | Yes (50%) | n/a |
| Reveal of own percentiles | Yes | Yes | Yes |
| "Tienes Talento" affirmation | **Yes** | No | No |
| Tier-matched motivational video | **Yes** | No | No |
| Apply-steps guide | Yes | Yes | No |
| AI coach | Yes | Yes | Yes |
| Certificate of completion | Yes | Yes | Yes |
| Identifies | Identity-affirmation effect (vs. C) | Reference for RCT | RD comparison group |

**RCT contrast (T vs. C among eligibles):** isolates the effect of the
identity-affirmation layer, holding the information reveal and the
apply-guide constant.

**RD contrast (eligible vs. not-eligible at p = 80):** isolates the effect
of the eligible-arm bundle (apply-steps + half of students also receiving
affirmation) at the threshold.

---

## Key dates

| Milestone | Date |
|---|---|
| PAP locked | 2026-05-17 |
| First assignment | 2026-05-25 (target) |
| Final assignment | 2026-07-31 |
| Short-term outcome collection | continuous through 2026-08-31 |
| 6-month admin-data follow-up | 2027-02-28 |
| Higher-ed enrollment outcome | 2027-09-30 |

---

## Authoring

- Principal Investigator: Christopher Neilson
- Implementation: Tether Education engineering
- Statistical design / pre-analysis plan: this document

For questions about the implementation, see
[pruebas-nacionales-HANDOFF.md](../../../pruebas-nacionales-HANDOFF.md).
For the asset/content pipeline, see
[pruebas-nacionales-AI-PROMPTS.md](../../../pruebas-nacionales-AI-PROMPTS.md).
