# 05 — Outcomes and Hypotheses

This chapter pre-specifies the outcomes and the null hypotheses tested
by the analysis. Outcomes are grouped by tier (primary, secondary,
long-term) and by source (in-flow data versus follow-up admin data).
Multiple-testing corrections are described in chapter 7.

## 5.1 Primary outcomes

The trial pre-registers two primary outcomes. Both are measured at the
end of the in-flow experience (within the same session as treatment
assignment).

### P1 — Stated application intention

A binary indicator equal to 1 if, during the AI-coach conversation
(`pn-coach`), the student names at least one specific selective program
or scholarship that she intends to apply to. Operationally, we extract
this from the coach transcript using a pre-specified regex / NER pass
over the student's messages, looking for:

- Named institutions in a curated list (UASD, ISFODOSU, INTEC, PUCMM,
  ITLA, ITSC, INFOTEP, UNIBE, UNAPEC, etc.).
- Named scholarship programs (MESCyT, "Becas Nacionales", "Becas
  Internacionales", named foreign-government programs).
- Forward-looking modal language ("voy a aplicar", "pienso aplicar",
  "me gustaría aplicar a X") within the same conversational turn as a
  named institution or program.

The extraction is performed offline from logged transcripts, not in
real time. The extraction code, regex list, and institutional taxonomy
are committed alongside this PAP and locked.

**Why this outcome.** It is the most-proximate behavioral outcome
available within the flow itself, it is measured identically across
arms, and it is the proxy most directly linked to the policy-relevant
downstream behavior (actual application).

### P2 — Self-reported intent strength

Continuous, 0–10. Captured by a single Likert question appended to the
end of the coach conversation:

> "En una escala de 0 a 10, ¿qué tan probable es que apliques a una
> beca o programa selectivo este año?"

Note: this question must be added to the workflow JSON as a new
`question.block` between `pn-coach` and `pn-completion` before launch.
This is an implementation TODO that the research team has flagged for
the engineering team.

## 5.2 Secondary outcomes (in-flow)

### S1 — Number of distinct institutions named in coach (count)

The cardinality of the institution-name set extracted from the coach
transcript. Bounded above informally by the typical conversation
length (10 turns × ~1 institution per turn = 10).

### S2 — Time spent on apply-steps (continuous, seconds)

Measured from `execution_steps` table. Log-transformed for analysis to
reduce skew.

### S3 — Belief-updating magnitude

For each student, the average absolute difference between predicted
and actual percentile across the six reference-group questions:

$$
\Delta_i = \frac{1}{6} \sum_{k=1}^{6} \bigl| \text{actual}_{ik} - \text{predicted}_{ik} \bigr|
$$

This is **not** an outcome of treatment (predictions occur before T/C
divergence), but it is a moderator: students whose priors were
systematically pessimistic (i.e., $\Delta_i$ large with actual > predicted)
are predicted by theory (chapter 2) to show larger treatment effects.
Used in heterogeneity analyses.

### S4 — Completion of certificate (binary)

Indicator for whether the student reached `pn-certificate`. Proxy for
overall engagement.

### S5 — Aspirations shift (binary)

A pre/post-flow comparison of the student's stated aspirations:

- Pre: the response to `pn-aspirations` (knows / unsure).
- Post: the count of distinct institutions named in coach.

Coded as 1 if the student moved from "unsure" pre-flow to naming
≥ 1 institution post-flow.

## 5.3 Long-term outcomes (admin-data follow-up)

Conditional on data-sharing agreement with MESCyT and MINERD.

### L1 — Actual scholarship application within 6 months

Binary; sourced from MESCyT application records linked by `participant_id`
(which encodes the student's identifier per the project's data dictionary).
Target measurement window: 2026-08-01 to 2027-02-28.

### L2 — Higher-education enrollment in Aug 2027

Binary; sourced from MINERD post-secondary enrollment data. This is the
core policy-relevant outcome but is measurable only after a 15-month
lag from flow completion.

### L3 — Selectivity of program enrolled

Conditional on L2 = 1; a continuous index of the program's selectivity
(institution-level admit rate, MESCyT selectivity ranking, or composite
index — exact definition to be pre-specified by 2027-06).

## 5.4 Hypotheses

The trial pre-registers the following formal hypotheses, each tied to a
specific estimand from chapter 4.

### H1 — Primary, RCT

$$
H_0^{(1)}: \beta_{RCT}^{P1} = 0 \quad \text{vs.} \quad H_1^{(1)}: \beta_{RCT}^{P1} > 0
$$

The identity-affirmation treatment increases the probability of stated
application intention, measured on P1. One-sided test at α=0.025
(equivalent to two-sided at α=0.05 for this directional alternative).

### H2 — Primary, RCT, secondary outcome

$$
H_0^{(2)}: \beta_{RCT}^{P2} = 0 \quad \text{vs.} \quad H_1^{(2)}: \beta_{RCT}^{P2} > 0
$$

The identity-affirmation treatment increases self-reported intent
strength. One-sided test.

### H3 — Primary, RD

$$
H_0^{(3)}: \tau_{RD}^{P1} = 0 \quad \text{vs.} \quad H_1^{(3)}: \tau_{RD}^{P1} > 0
$$

The eligible-arm bundle (apply-guide + half-affirmation) increases
application intention at the eligibility cutoff, relative to the
not-eligible (reveal-only) regime.

### H4 — Heterogeneity by tier

For students in the T arm, the affirmation effect varies with
`maxPercentile` tier:

$$
H_0^{(4)}: \beta_{RCT}^{tier=1} = \beta_{RCT}^{tier=5} = \beta_{RCT}^{tier=10} = \beta_{RCT}^{tier=20}
$$

Tested via interaction-term joint F-test.

**Expected direction:** ambiguous a priori. One theory (counterfactual
salience) predicts the largest effect for tier 20 (where the affirmation
provides the most surprising information). Another (statistical anchor
strength) predicts the largest effect for tier 1. We report both
estimates and let the data adjudicate.

### H5 — Heterogeneity by gender

The affirmation effect is larger for female students than male students,
consistent with stereotype-threat theory under the assumption that
women in STEM-adjacent academic settings face more identity-relevant
threat:

$$
H_0^{(5)}: \beta_{RCT}^{F} = \beta_{RCT}^{M} \quad \text{vs.} \quad H_1^{(5)}: \beta_{RCT}^{F} > \beta_{RCT}^{M}
$$

### H6 — Heterogeneity by belief update

The affirmation effect is larger for students whose pre-flow priors
were more pessimistic (those for whom actual − predicted percentile
was positive and large):

$$
H_0^{(6)}: \beta_{RCT}^{pessimistic} = \beta_{RCT}^{accurate} \quad \text{vs.} \quad H_1^{(6)}: \beta_{RCT}^{pessimistic} > \beta_{RCT}^{accurate}
$$

where "pessimistic" is defined as students in the top quartile of
$\Delta_i$ (S3) with mean positive direction.

### H7 — Long-term

Conditional on L1 / L2 being measurable, replicate H1 / H3 with the
long-term application and enrollment outcomes. Pre-registered but
analyzed only after admin data is delivered (target 2027-02-28).

## 5.5 Multiplicity

- **Primary outcomes (H1, H3):** strictly pre-registered. No
  family-wise adjustment between H1 and H3 (they test different
  estimands on the same outcome).
- **Secondary outcomes (H2 + S1–S5 tests):** false-discovery-rate
  (Benjamini-Hochberg) correction across the secondary battery,
  reported at FDR α=0.10.
- **Heterogeneity (H4–H6):** family-wise correction (Holm-Bonferroni)
  across the three tests, reported at α=0.05.
- **Robustness specifications:** reported without adjustment, treated
  as sensitivity analyses rather than additional tests.

The next chapter quantifies the sample-size and power requirements
implied by these hypotheses.
