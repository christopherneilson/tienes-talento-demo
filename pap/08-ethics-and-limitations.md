# 08 — Ethics and Limitations

## 8.1 Ethics

### Review and approval

The trial is submitted for review by the IRB at the lead investigator's
home institution (Princeton University) and, separately, by the
Comisión Nacional de Bioética en Investigación in the Dominican Republic
under MESCyT's umbrella authority for educational research. IRB approval
is a precondition for the first assignment.

### Informed consent

Consent is captured in the flow itself via the `pn-consent` module,
which presents a Spanish-language informed-consent statement covering:

- The intervention's purpose (an educational journey through PN results).
- What data is collected (in-flow responses + linkage to MINERD/MESCyT
  records if data-sharing agreements are in place).
- Voluntary participation and the right to withdraw at any time.
- Confidentiality and the use of aggregated reporting only.
- Contact information for the research team and the IRB.

Students who decline consent are routed to a brief thank-you page and
their data is not analyzed. Students under the legal age of consent
(minors) receive a modified form that includes a parental-consent
mechanism — the practical instrument for which is currently delegated to
the school coordinator who distributes the share-link, per the protocol
already in use by MINERD for adolescent research participation.

### Minimal-risk classification

The intervention is informational and runs entirely within a digital
flow. There is no manipulation of administrative outcomes, no withholding
of services that students would otherwise receive (the not-eligible arm
sees the same flow that any student would see absent the trial; the
eligible control arm sees additional supportive content beyond what
status-quo MESCyT outreach provides). The trial qualifies for
minimal-risk classification under standard human-subjects review
criteria.

### Data security and privacy

- Participant records contain a `participant_id` slug used for
  link generation; the slug is a hashed identifier mapped to
  the MINERD student ID through a salted lookup table held
  separately by the partner ministry.
- All in-flow data is stored in the Supabase Postgres instance
  (`fofeazxnkndnkfgayqrv`) with row-level security configured per
  workspace.
- Coach transcripts are stored with timestamps and arm labels but
  with the student name redacted before any researcher access.
- Reporting is at the cohort/aggregate level; no individual-level
  results are published.
- Compliance with the Dominican Ley de Protección de Datos Personales
  (Ley 172-13) is the responsibility of the implementing partner
  (MESCyT or MINERD as agreed).

### Equipoise

The design preserves equipoise on three dimensions:

1. **Eligible control gets a useful intervention.** Both T and C arms
   receive the personalized percentile reveal, the apply-steps guide,
   and the AI coach. The T arm receives an additional identity-
   affirmation component whose effectiveness is the experimental
   question. Withholding the apply-steps from any eligible arm would
   be hard to defend given existing evidence; the design preserves
   this floor.
2. **Not-eligibles receive coach support.** Students below the cutoff
   still receive the AI-coach conversation focused on broader
   post-secondary pathways. The flow does not deliver discouraging
   content to non-eligibles.
3. **All arms can withdraw.** The consent page and every subsequent
   transition explicitly preserves the right to withdraw, and
   metadata is purged on request.

## 8.2 Threats to internal validity — RCT

### Differential attrition

The primary outcome (P1) is measured at the AI-coach module, near the
end of the flow. Differential dropout between arms before the coach
would bias the ITT estimate. Pre-specified mitigations:

1. **Tracking.** Attrition rates by arm reported at each module
   transition. The transition with the largest cross-arm gap is the
   diagnostic.
2. **Lee bounds.** Standard non-parametric bounds on the ATE under
   one-sided attrition (Lee 2009). If the bounds exclude zero in the
   hypothesized direction, robust to attrition.
3. **IPW.** Weighted estimate using inverse probability of completion,
   modeled as a function of baseline covariates within each arm.

A pre-specified diagnostic threshold: if completion-rate differs by
more than 5 percentage points between T and C arms, the primary
inference rests on the Lee bounds rather than the point estimate.

### Spillovers (SUTVA violations)

The most plausible spillover is within-school: a T student tells a C
student about the "Tienes Talento" page in conversation, causing the C
student's behavior to change. Two structural features of the design
limit this risk:

- Treatment delivery is in private (each student opens her own link
  from her own phone), not in classroom settings.
- The affirmation content is personalized — without the personalized
  framing ("you specifically are in the top X%"), the substantive
  bite of the message is attenuated when retold by a peer.

Mitigations:

1. **School-level cluster-robust SEs.** Reported alongside HC2 SEs in
   the primary table.
2. **Within-school imbalance test.** Schools with imbalanced T/C
   ratios (>2:1) are flagged and used for a sensitivity analysis
   restricted to balanced schools.
3. **Spillover-explicit analysis.** A school-level analysis correlates
   share of T-assigned students with average outcomes in C-assigned
   students. A positive correlation would indicate spillover and bias
   $\widehat\beta$ downward; a null correlation supports SUTVA.

### Non-compliance

By construction (the arm assignment is deterministic given the link),
within-flow non-compliance is zero conditional on link opening. The
ITT estimator is therefore exact for the population that opens the
link.

Students who never open the link are excluded from the analysis.
This is not non-compliance in the ITT sense (the ITT estimand
conditions on assignment, not on link-opening), but the realized
"effective ITT" is on the link-opening population. We report results
on both the full assigned sample and the link-opening sample.

## 8.3 Threats to internal validity — RD

### Manipulation of running variable

Implausible. Percentiles are computed by MINERD after raw-score
reporting; students cannot strategically place themselves above or
below $p = 80$ at the time of test-taking, and the cutoff is not
known to students in advance of receiving the share-link. The
McCrary density test in section 7.3 is a formal check.

### Discontinuity at other thresholds

Other administrative thresholds (e.g., the 70th percentile as
admission cut for certain UASD programs, or specific score
thresholds in the raw-score distribution that map to scholarship
tiers) could induce discontinuities in the outcome at points other
than $p = 80$. Pre-specified placebo tests at $p = 70$ and $p = 90$
address this by checking for non-zero $\tau$ at those placebo cutoffs.

### Local randomization vs. local linearity

The standard RD identification rests on continuity of potential
outcomes in $p$. A stronger assumption — local randomization in a
narrow neighborhood of $p = 80$ — provides exact small-sample
inference (Cattaneo, Frandsen, Titiunik 2015). We report both
local-linear (primary) and local-randomization (secondary)
estimators with bandwidth-by-bandwidth comparison.

## 8.4 External validity

### Generalizability across DR cohorts

The 2026 cohort is taking PN under the digital-administration regime
that has been in place since 2021. Treatment effects estimated on this
cohort generalize to subsequent cohorts so long as MINERD's percentile
computation and result-distribution practices remain stable. They
would not generalize cleanly to a cohort under a hypothetical reverted
paper administration with delayed scoring.

### Generalizability across LATAM contexts

The mechanism (information + identity + apply-guide) is theoretically
portable, but effect sizes are context-dependent. Specifically:

- **Scholarship landscape.** Countries with weaker scholarship
  systems would see attenuated effects on application behavior
  because the marginal return to applying is lower.
- **Mobile-internet penetration.** Countries with lower smartphone
  penetration would see lower link-open rates, attenuating the
  effective sample.
- **Stereotype-threat severity.** The identity-affirmation channel's
  effect is hypothesized to be larger in settings where high-
  achieving low-SES students face stronger stereotype threat.
  DR-specific results may not generalize to settings with weaker
  identity-based self-exclusion.

### Generalizability to non-pilot rollouts

The pilot will likely run with a subset of MESCyT-partnered schools.
Effects estimated on this sample may differ from a full national
rollout if the pilot sample is selected on unobservables (e.g., schools
with more engaged administrators). The pre-specified subsamples in
section 7.7 address some of this concern by reporting effects within
public/rural/low-income strata; a full sample of national scope would
require a Phase-2 study.

## 8.5 Other limitations

### Self-reported intent as proxy for behavior

P1 measures stated intention, not actual application. A treatment
that shifts stated intention without shifting actual application
would be a Hawthorne / social-desirability artifact. Three mitigations:

1. **Within-flow intent is a leading indicator.** Prior literature on
   the prediction-to-behavior link in education contexts (Bettinger
   et al. 2012, Castleman et al. 2018) suggests stated intent at
   the time of an information shock predicts subsequent behavior
   with $r \approx 0.4–0.6$.
2. **Long-term admin outcomes (L1, L2, L3).** These are the
   policy-relevant ultimate outcomes. The PAP commits to reporting
   them whether or not the within-flow primary outcomes are
   significant.
3. **Comparison across arms.** Both T and C are subject to the same
   social-desirability pressures; the contrast is more credible
   than the level.

### Tier-video confound within T arm

Within the T arm, students see one of four tier-matched videos
(top 1/5/10/20%). The videos differ in framing intensity. This is
a deliberate design choice — we cannot ethically show the
top-1% video to a student in the top 20% (it would be factually
false) — but it confounds the tier × T heterogeneity estimate in
H4. The H4 estimate identifies the joint effect of (a) being in a
higher tier and (b) seeing the corresponding tier video; we cannot
separate these without an additional design layer.

### Effect-size precision at low samples

The minimum target of 12,000 assigned participants powers the
primary outcome but leaves heterogeneity tests underpowered. If the
realized sample is at or below this minimum, heterogeneity results
should be interpreted as exploratory hypothesis-generating.

### Coach extraction reliability

Outcome P1 depends on offline NLP extraction of institution names and
intention language from coach transcripts. Pre-specified mitigations:

- The extraction code, regex list, and institutional taxonomy are
  committed alongside the PAP and locked.
- Two independent extractions are performed (automated + manual review
  on a 10% audit sample); inter-rater reliability is reported.
- Extraction is performed blinded to treatment arm where feasible
  (the analyst extracting from a transcript does not see the
  participant's `treatment_arm` field).

## 8.6 What the trial does not test

For clarity, the trial does **not** identify:

- The effect of the information-reveal in isolation (both T and C see
  the reveal; the not-eligible group sees a different reveal).
- The effect of the apply-guide in isolation (both T and C see the
  apply-guide).
- The long-run welfare effect on students who switch to selective
  programs (requires longitudinal data on labor-market outcomes,
  decades out).
- The general-equilibrium effect on the higher-education market
  (requires aggregate-supply-side data).

These are important questions but are outside the scope of this RCT.

## 8.7 Closing

The "Tienes Talento" design combines a clean RCT contrast (identity
affirmation isolated from information and friction-reduction) with a
sharp regression discontinuity (bundle effect at the eligibility
margin). Together they identify the three policy-relevant components
of a brief, scalable, mobile-first intervention. The design is feasible
within current MESCyT/MINERD data infrastructure, ethically defensible
under standard human-subjects criteria, and powered to detect effect
sizes in the range documented by comparable interventions in the
literature.

Upon launch (target 2026-05-25), this PAP is locked. Any subsequent
deviations will be documented in a public addendum to the AEA RCT
Registry entry, with full transparency about pre-registered vs.
post-hoc analyses in the eventual publication.
