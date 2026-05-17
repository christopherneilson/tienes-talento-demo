# 06 — Power and Sample Size

This chapter quantifies the minimum detectable effects (MDEs) under
reasonable assumptions and translates them into the sample-size
requirements that the implementation must hit.

## 6.0 Enrollment and analytic-sample flow

The CONSORT-style funnel below summarizes the projected attrition from
the source cohort down to the analytic samples for the RCT and the RD.
All numbers are pre-trial projections under the assumptions stated in
the subsequent sections; the realized funnel will be reported in the
endline paper.

![CONSORT-style enrollment and analysis flow with projected sample sizes per stage](../research/pruebas-nacionales-consort-flow.svg)

The key projections:

- **Cohort** — ~140,000 students sit Pruebas Nacionales 2026.
- **Eligible** — ~56,000 with `maxPercentile ≥ 80` (working assumption: 40%).
- **Link distributed** — ~16,800 reached (30% coverage assumption).
- **Randomized** — ~13,566 after link-opening and consent attrition.
- **Analyzed for primary outcome** — ~5,766 per arm after mid-flow attrition; MDE 2.9 pp on P1.
- **RD effective sample** — ~11,200 within MSE-optimal bandwidth at $p = 80$; MDE 2.5–3.5 pp.

The rest of this chapter derives these numbers.

## 6.1 RCT — primary outcome (P1, binary)

### Assumptions

Let $p_C$ be the application-intention rate in the eligible-control arm,
$p_T$ the corresponding rate in the treated arm, and $\delta = p_T - p_C$
the treatment effect. We assume:

- $p_C \in [0.30, 0.40]$ — educated guess for the share of eligible
  control students who name a specific institution in the coach.
- Target $\delta = 0.03$ (3 percentage points).
- Two-sided test at α = 0.05, power 1 − β = 0.80.
- Equal allocation between T and C (50/50).
- Effective compliance (link open rate × completion-to-coach rate) of
  ~70%, so the in-analysis sample is roughly 70% of the assigned sample.

### Sample-size formula

For a difference in two binomial proportions:

$$
n_{\text{per arm}} = \frac{(z_{\alpha/2} + z_{\beta})^2 \, \bigl[p_T(1-p_T) + p_C(1-p_C)\bigr]}{\delta^2}
$$

With $z_{\alpha/2} = 1.96$, $z_{\beta} = 0.84$, $p_C = 0.35$,
$p_T = 0.38$, $\delta = 0.03$:

$$
n_{\text{per arm}} \approx \frac{(2.80)^2 \cdot (0.2356 + 0.2275)}{0.0009} \approx \frac{7.84 \cdot 0.4631}{0.0009} \approx 4{,}033
$$

Inflating for ~30% attrition (non-completion to coach):
$4{,}033 / 0.70 \approx 5{,}762$ assigned per arm. Round up to
**6,000 per arm = 12,000 eligibles in the RCT**.

### MDE table

For reference, the MDE at various sample sizes (with $p_C = 0.35$,
attrition 30%, 80% power, α=0.05 two-sided):

| Assigned per arm | Effective per arm | MDE on P1 |
|---|---|---|
| 2,000 | 1,400 | 5.1 pp |
| 4,000 | 2,800 | 3.6 pp |
| 6,000 | 4,200 | 2.9 pp |
| 8,000 | 5,600 | 2.5 pp |
| 10,000 | 7,000 | 2.2 pp |

For policy interpretation: a 3 pp lift on $p_C = 0.35$ corresponds to a
relative effect of ~8.6% — within the range of effect sizes documented
in comparable information-and-affirmation interventions (e.g., Bobba
and Frisancho 2022 report effects of 5–10 pp in Peru; Yeager et al. 2019
report 2–4 pp in growth-mindset trials).

## 6.2 RCT — primary outcome (P2, continuous)

### Assumptions

P2 is a 0–10 Likert with assumed $\mu_C = 6.5, \sigma = 2.5$. Treatment
effect target $\delta = 0.30$ (~12% of a standard deviation, in the
small-but-meaningful range for behavioral interventions).

### Sample-size formula

$$
n_{\text{per arm}} = \frac{2(z_{\alpha/2} + z_{\beta})^2 \, \sigma^2}{\delta^2}
$$

= $\frac{2 \cdot 7.84 \cdot 6.25}{0.09} \approx 1{,}089$ per arm
(effective). With 30% attrition inflation: $\approx 1{,}556$ per arm
assigned.

P2 is therefore comfortably powered at the sample size required for P1;
P1 is the binding constraint.

## 6.3 RD — local-linear estimator at p = 80

### Sample-density assumptions

We expect the empirical distribution of `maxPercentile` to be
approximately uniform on the support `[0, 100]` for the cohort of
~140,000 students who take Pruebas Nacionales. Within any 1-percentile-
point bin, expected mass is therefore ~1,400 students. Within a ±10
bandwidth around the cutoff: ~28,000 students.

### Effective sample at MSE-optimal bandwidth

Past RD applications with comparable running-variable density typically
yield CCT-optimal bandwidths in the 4–8 percentile-point range. Taking
the midpoint $\hat h = 6$: effective sample within bandwidth
$\approx 16{,}800$ students. Under triangular-kernel weighting, the
effective sample for variance purposes is approximately
$\tfrac{2}{3}$ of nominal, so $n_{\text{eff}} \approx 11{,}200$.

### MDE on P1 in the RD

For the local-linear estimator with effective sample 11,200 and
expected $p$ at $c = 80$ of ~0.25 (lower than in-RCT because the
not-eligible arm sees no apply-guide):

$$
\text{MDE} \approx \frac{1}{\sqrt{n_{\text{eff}}}} \cdot \text{const}_{LL}
$$

For sharp RD with optimal bandwidth, Calonico-Cattaneo-Titiunik
asymptotic standard errors imply MDE on the order of 2.5–3.5 pp at
$n_{\text{eff}} \approx 11{,}200$, comparable to the RCT's MDE on P1.
The RD and RCT are therefore powered to detect effects of similar
magnitude.

## 6.4 Feasibility — cohort size

### Total cohort

Approximately 140,000 students sit Pruebas Nacionales annually in the
DR (MINERD figures, recent cohorts).

### Eligible share

Eligibility is defined as `maxPercentile ≥ 80` across six reference
groups, where four of the six are computed within a smaller reference
group (school-level percentiles over five years) and two over the
national cohort. The empirical eligibility rate will be substantially
higher than 20% because the maximum across six measures is
mechanically larger than each individual measure.

Rough estimate, assuming approximate independence (which overstates the
eligibility share since the six measures are correlated):

$$
P(\text{eligible}) = 1 - \prod_{k=1}^{6} P(p_{ik} < 80) \approx 1 - (0.8)^6 \approx 0.74
$$

The realized eligibility share is bounded above by 0.74 (independence
case) and below by 0.20 (perfect correlation among the six measures).
Empirically, the percentile measures are correlated 0.5–0.7, suggesting
an eligibility share in the 35–50% range. Conservative working
assumption: **40% of the cohort is eligible**, yielding ~56,000
eligibles in a full national rollout.

### Link-distribution coverage

The binding feasibility constraint is link distribution. Pessimistic
assumption: MESCyT/MINERD can reach 30% of eligibles via WhatsApp/SMS
in the launch cohort, yielding ~16,800 assigned. Even under this
conservative assumption, the trial is powered for the primary outcome.

Optimistic assumption: a partnership reaches 60% of eligibles
(~33,600 assigned), powering the secondary heterogeneity tests as well.

### Recommended minimum

The implementation should target a minimum of **12,000 assigned
participants** (6,000 per arm) before unblinding the primary outcome.
Assignment continues through 2026-07-31 (see README chronology).

## 6.5 Power for heterogeneity tests

The three pre-specified heterogeneity tests (H4 tier × T, H5 gender × T,
H6 belief-update × T) require larger sample sizes per cell. With four
tiers, the per-tier sample is ~1,500 per arm at the 12,000 target —
adequate to detect a 5 pp tier-by-tier difference at 80% power but not
the 3 pp effect on the primary outcome at the tier level.

We therefore pre-specify that tier-level tests should be interpreted
as exploratory unless the recruited sample exceeds 20,000 assigned, in
which case they become confirmatory.

The gender × T test is similarly underpowered for a 3 pp effect within
gender cell unless N ≥ 16,000 assigned. The H5 test is therefore also
exploratory under the minimum target.

## 6.6 Adaptive enrollment

At 25% of target enrollment (~3,000 assigned), we will perform a
single, pre-specified interim power re-estimation using the realized
$p_C$ in the eligible-control arm. If the realized $p_C$ differs from
the planned 0.35 by more than ±0.05, we re-compute the MDE and may
extend enrollment by up to 50% of the original target to maintain 80%
power on the primary outcome.

This interim look is the only data-driven adjustment to enrollment
permitted by the PAP. It is restricted to the eligible-control arm and
does not unblind treatment-arm outcomes.

The next chapter specifies the full statistical analysis plan.
