# Tienes Talento — Standalone Clickable Demo + PAP

A standalone, public copy of the **"Tienes Talento"** RCT package — a personalized
post-Pruebas-Nacionales digital intervention combining a predict-then-reveal of
six reference-group percentiles with an identity-affirmation message and a four-step
scholarship-application guide.

This repo is self-contained and independent of any other infrastructure — it exists
so the demo and the pre-analysis plan have a permanent, publicly-linkable home.

---

## What's here

| Path | What it is |
|---|---|
| [`index.html`](./index.html) | Single-file clickable demo of the student journey. Five pre-baked profiles (María top-1%, Luis top-10%, Yelitza top-20%, Carlos eligible-control, Ana not-eligible). Toggle arms via the dev panel at the bottom-right. |
| [`pap/`](./pap/) | The locked Pre-Analysis Plan — 8 chapters, ~10,700 words, prepared on 2026-05-17. |
| [`research/`](./research/) | The two flow diagrams referenced from the PAP — student journey and CONSORT-style enrollment + analysis. |

## Live URLs

- **Demo:** [https://www.christopher-neilson.com/tienes-talento-demo/](https://www.christopher-neilson.com/tienes-talento-demo/)
- **PAP index:** [https://www.christopher-neilson.com/tienes-talento-demo/pap/](https://www.christopher-neilson.com/tienes-talento-demo/pap/)
- **Student-journey diagram:** [https://www.christopher-neilson.com/tienes-talento-demo/research/pruebas-nacionales-student-flow.svg](https://www.christopher-neilson.com/tienes-talento-demo/research/pruebas-nacionales-student-flow.svg)
- **CONSORT flow diagram:** [https://www.christopher-neilson.com/tienes-talento-demo/research/pruebas-nacionales-consort-flow.svg](https://www.christopher-neilson.com/tienes-talento-demo/research/pruebas-nacionales-consort-flow.svg)

## The trial in one paragraph

We test whether a brief, mobile-delivered intervention — a personalized reveal
of a student's relative performance on the Pruebas Nacionales paired with an
explicit identity-affirmation message ("Tienes Talento") and a concrete how-to-apply
guide — increases the probability that high-performing Dominican students apply
to selective higher-education programs and scholarships. We combine two designs:
(i) an **RCT** among eligible students that randomly assigns them to a treatment
arm (identity affirmation + tier-matched motivational video) or a control arm
(apply-guide only), and (ii) a **sharp regression discontinuity** at the eligibility
cutoff that identifies the effect of the eligible-arm bundle on students just
above the percentile threshold versus those just below it. Together they decompose
the marginal contributions of three mechanisms: information (reveal), identity
(affirmation), and frictions (apply-guide).

See the [PAP index](./pap/README.md) for the full design, estimands, and analysis plan.

## Repository origin

This repo is a public mirror prepared for stakeholder review. The canonical
implementation lives in the private `module-flow-engine` repository under
the TetherEducation organization; the workflow JSON, build infrastructure,
and engineering history are there.
