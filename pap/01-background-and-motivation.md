# 01 — Background and Motivation

## 1.1 The Pruebas Nacionales

The Pruebas Nacionales (PN) are the Dominican Republic's national
high-school exit examinations. Administered by the Ministerio de
Educación (MINERD) at the close of the 12th grade (sexto de bachillerato),
they cover four subject areas — Lengua Española, Matemática, Ciencias
Sociales, and Ciencias de la Naturaleza — and condition certification of
secondary completion. The cohort tested each year is approximately 140,000
students (public + private + adult-education systems combined). Since 2021
the exams are administered digitally, which has substantially improved the
speed and granularity of result reporting. Students receive both raw scores
and, increasingly, comparative information about how they performed
relative to their peers.

For the purpose of this study, we use six reference-group percentiles
computed by MINERD for each student × subject × cohort combination:

- `percentile_school_math_5y` — percentile within the student's school,
  pooled across the past five PN cohorts, on the math test.
- `percentile_region_math` — percentile within the student's region (one
  of approximately 18 administrative regions) on the math test, current
  cohort.
- `percentile_country_math` — national percentile on the math test,
  current cohort.
- Three analogous measures for Lengua Española.

The most-favorable percentile across these six measures, denoted
`maxPercentile` throughout this document, is the running variable for the
regression-discontinuity component of the study.

## 1.2 Higher education in the DR — the application gap

The Dominican higher-education system comprises public flagships
(Universidad Autónoma de Santo Domingo, ISFODOSU), public technical
institutes (ITLA, INFOTEP, ITSC), and a private sector that includes
selective institutions offering merit-based scholarships (INTEC, PUCMM,
UNIBE). The Ministerio de Educación Superior, Ciencia y Tecnología
(MESCyT) administers the country's principal scholarship programs —
Becas Nacionales for domestic study and Becas Internacionales for foreign
study — funded at the order of magnitude of several billion DR$ per year.

Despite this scale of public investment, take-up is uneven. A persistent
empirical finding across Latin American settings — Peru (Bobba and
Frisancho 2022), Mexico (Castleman, Long, and Mabel 2018; Avitabile and
Lavy 2018), Chile (Hastings, Neilson, and Zimmerman 2015) — is that a
non-trivial share of academically eligible students from low-SES households
do not apply to the most selective programs for which their scores qualify
them. This pattern is generally referred to as **academic undermatching**
(Hoxby and Avery 2012, 2013, in the U.S. context; subsequently extended to
LATAM and other middle-income settings).

The proximate causes in the DR mirror those documented elsewhere:

1. **Information asymmetry on own performance.** Students often receive
   their own absolute score but lack a clear sense of how that score
   ranks them within their school, region, or the country. Without this
   relative information, the perceived benefit of applying to a selective
   program is highly noisy.
2. **Biased priors on own ability.** Wiswall and Zafar (2015) document
   systematically pessimistic self-assessments among high-performing
   students from disadvantaged backgrounds — a pattern consistent with
   stereotype threat (Aronson and Steele 1995, Bursztyn et al. 2020) and
   with "place-based" identity effects (Cooley and Smith 2025).
3. **Identity-based self-exclusion.** Qualitative work in the DR and
   elsewhere finds that high-achieving students from rural or low-income
   backgrounds describe selective programs as "not for people like me,"
   even when objectively eligible.
4. **Application frictions.** Scholarship applications require document
   gathering (cédula, transcripts, motivation letters), navigation of
   bureaucratic portals, and adherence to short deadlines — a non-trivial
   marginal cost when the perceived benefit is uncertain.

The combined effect is that the marginal high-performing student, who
would benefit most from applying, is the least likely to do so.

## 1.3 What previous interventions have done

The relevant intervention literature can be grouped into three families:

**A. Information-only interventions.** Hoxby and Turner (2013), Dynarski
et al. (2021), and Bettinger et al. (2012) test variations of mailed or
digital information about institution quality, financial aid, or
application steps. Effects on application behavior are typically positive
but modest (1–4 pp).

**B. Information + simplification interventions.** Bettinger et al. (2012)
on FAFSA simplification and Castleman et al. (2018) on text-message
nudges show that reducing application friction compounds the effect of
information.

**C. Identity-based or "growth-mindset" interventions.** Yeager et al.
(2019), Walton and Cohen (2007), and Hoxby and Turner (2015) document
that brief value-affirmation or identity-affirmation messages can move
academic outcomes — particularly for students at the margin of a
stereotype-threatened group.

Interventions that combine **all three** layers — personalized relative
ranking, identity affirmation, and concrete how-to-apply scaffolding —
in a single, scalable, mobile-first format are rare. Bobba and Frisancho
(2022) come closest in Peru, but they vary information without an
explicit identity-affirmation component. To our knowledge, no rigorous
test of this combined design exists in the Dominican Republic.

## 1.4 What "Tienes Talento" contributes

This study contributes on three margins:

1. **Design.** A single 10-minute digital flow that bundles
   (a) predict-then-reveal of six personalized percentiles, (b) an
   identity-affirmation page explicitly framing the student as a high-
   talent member of their reference group, (c) a four-step apply guide
   with current MESCyT links, and (d) an AI coach that follows up with
   personalized institution suggestions. Bundling allows us to test the
   joint effect at policy-relevant scale.

2. **Identification.** A pre-specified combination of an RCT (T vs. C
   among eligibles) and a sharp regression discontinuity at the
   eligibility cutoff (p = 80). The RCT isolates the marginal contribution
   of identity affirmation holding information and frictions constant; the
   RD identifies the effect of the eligible-arm bundle at the threshold.
   The two estimands triangulate the mechanism decomposition.

3. **Setting.** A high-stakes, large-cohort national assessment in a
   middle-income LATAM country with an active scholarship system. Results
   inform whether brief, low-cost, post-exam digital interventions can
   measurably increase scholarship application and selective-program
   enrollment — a policy question of direct relevance to MESCyT, MINERD,
   and analogous ministries across the region.

## 1.5 Policy stakes

If even a modest treatment effect on application behavior translates to
incremental enrollment in funded programs, the cost-benefit comparison
against existing MESCyT outreach is favorable by orders of magnitude.
The intervention's marginal cost per treated student is essentially zero
once the digital flow is built — the binding constraint is link
distribution, which the MINERD-MESCyT data infrastructure already supports.

The decision-relevant magnitudes are:

- Number of MESCyT scholarships awarded annually: order of 10,000.
- Estimated marginal cost per scholarship-application increment: < RD$ 50
  (intervention cost amortized over treated cohort).
- Estimated marginal cost per scholarship awarded under existing
  recruitment: > RD$ 1,000.

A 2–3 percentage point lift on application probability among eligible
students, distributed across the ~28,000 eligible students in a typical
cohort, would yield ~600–900 additional applications. Even with the
conservative assumption that only one in ten incremental applications
converts to an award, the implied cost-effectiveness compares favorably
to most documented education-policy interventions in LATAM.

The next chapter formalizes the channels through which the intervention
is hypothesized to produce these effects.
