# Tienes Talento — Standalone Clickable Demo

A standalone, public copy of the **"Tienes Talento"** clickable
walk-through — a personalized post-Pruebas-Nacionales digital
intervention combining a predict-then-reveal of six reference-group
percentiles with an identity-affirmation message and a four-step
scholarship-application guide.

This repo exists so the demo has a permanent, public link that is
independent of any other Tether infrastructure. It is the demo only;
the formal research design and analysis plan live elsewhere.

---

## Live URL

- Demo: [https://www.christopher-neilson.com/tienes-talento-demo/](https://www.christopher-neilson.com/tienes-talento-demo/)

## The Pre-Analysis Plan

The locked Pre-Analysis Plan (PAP) for the "Tienes Talento" RCT
no longer lives in this repo. It has been moved to the project's
official home — the Pruebas Nacionales platform site — where it is
maintained as a properly-typeset PDF and a long-form HTML page.

- **PDF** (36 pp, v1.0 — locked 2026-05-17):
  [tienes-talento.pdf](https://github.com/TetherEducation/pruebas-nacionales-homepage/blob/main/papers/tienes-talento.pdf)
- **HTML version**: `/tienes-talento` on the project site
  (`pruebasnacionales.do` once the domain is configured;
  preview at [TetherEducation/pruebas-nacionales-homepage](https://github.com/TetherEducation/pruebas-nacionales-homepage))
- **LaTeX source**:
  [papers/tienes-talento.tex](https://github.com/TetherEducation/pruebas-nacionales-homepage/blob/main/papers/tienes-talento.tex)

## What's in this repo

| Path | What it is |
|---|---|
| [`index.html`](./index.html) | Single-file clickable demo of the student journey. Five pre-baked profiles (María top-1%, Luis top-10%, Yelitza top-20%, Carlos eligible-control, Ana not-eligible). Toggle arms via the dev panel at the bottom-right. |
| `research/` | Static flow-diagram SVGs referenced from the demo and the PAP. |

## The trial in one paragraph

We test whether a brief, mobile-delivered intervention — a personalized
reveal of a student's relative performance on the Pruebas Nacionales
paired with an explicit identity-affirmation message ("Tienes Talento")
and a concrete how-to-apply guide — increases the probability that
high-performing Dominican students apply to selective higher-education
programs and scholarships. The design combines an RCT (random
assignment of the identity-affirmation layer among eligible students)
with a sharp regression discontinuity at the eligibility threshold
(p = 80). Together the contrasts decompose three mechanism channels:
information, identity, and frictions.

See the [PAP PDF](https://github.com/TetherEducation/pruebas-nacionales-homepage/blob/main/papers/tienes-talento.pdf)
for the full design, estimands, and analysis plan.
