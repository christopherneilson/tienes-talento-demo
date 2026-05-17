# 04 — Identification Strategy

The study combines two distinct research designs that jointly identify
three policy-relevant estimands. This chapter describes each design,
the assumptions it relies on, and the way the two are integrated.

The CONSORT-style funnel in [chapter 6 §6.0](06-power-and-sample-size.md#60-enrollment-and-analytic-sample-flow)
shows how the source cohort flows into the two analytic samples
referenced below: $S_{RCT}$ (eligibles randomized to T or C, used for
$\beta_{RCT}$) and $S_{RD}$ (students within the MSE-optimal bandwidth
of $p = 80$, used for $\tau_{RD}$).

## 4.1 Design A — Randomized controlled trial among eligibles

### Population

All students who took the 2026 Pruebas Nacionales whose
`maxPercentile` ≥ 80 across the six reference-group percentiles defined
in chapter 3, and whose participant record was created in the project's
Supabase schema (`public.participants`) with `workspace_id` matching
the Pruebas Nacionales RD workspace.

### Random assignment mechanism

For each eligible record, a treatment-arm label $T_i \in \{T, C\}$ is
drawn at participant-record creation, prior to share-link generation
and prior to any contact with the student. The draw is implemented as a
balanced random permutation within stratification cells (described
below), with permutation seeded by a verifiable pseudo-random source
(commit hash of the PAP × project UUID).

The label is written to `participants.metadata.treatment_arm` and is
immutable after share-link issuance.

**Why pre-link assignment matters.** Assignment must occur before any
substantive contact with the student to rule out (a) endogenous
selection into the study (the student's behavior cannot affect arm
assignment) and (b) differential measurement (the student's pre-flow
state is identical across arms in expectation).

### Stratification

Stratification is performed on the cross-product of:

1. **Region** — 18 administrative regions, collapsed to ~10 cells of
   roughly equal mass.
2. **Gender** — F / M / not-reported.
3. **Score band** — four bands of `maxPercentile`: 80–89, 90–94, 95–98,
   ≥ 99.

This generates approximately 120 stratification cells. Within each cell,
balanced random permutation (block size 4) is applied. The design is
therefore a blocked randomization with block size 4 and approximate
cell-level balance.

### Estimand

The intent-to-treat (ITT) average treatment effect:

$$
\beta_{RCT} = E\bigl[Y_i(T) - Y_i(C) \,\bigm|\, p_i \geq 80\bigr]
$$

where $Y_i$ is the primary outcome (defined in chapter 5) and
$Y_i(T), Y_i(C)$ are the corresponding potential outcomes.

### Identifying assumptions

1. **SUTVA** — no spillover from T to C within stratification cell.
   *Threat:* school-level spillover if T and C students from the same
   school share information. *Mitigation:* discussed in chapter 8.
2. **Random assignment** — $T_i \perp \!\!\! \perp (Y_i(T), Y_i(C)) \mid \text{stratum}_i$.
   By construction.
3. **Compliance** — the assignment label is bindingly tied to the share
   link. A student assigned to T cannot see the C-arm content (and vice
   versa). Non-compliance is therefore zero conditional on link
   opening; ITT and ATE coincide for openers. Non-openers are an ITT
   non-issue (estimand is intent-to-treat by definition) but generate
   attrition that we address in chapters 7–8.

### Power

See chapter 6 — MDE of approximately 3 percentage points on a primary
outcome with baseline ~35% requires approximately 4,000–4,800 students
per arm.

## 4.2 Design B — Sharp regression discontinuity at p = 80

### Running variable

`maxPercentile`, the maximum of the six reference-group percentiles. We
take this as the running variable rather than any single percentile
because (a) the eligibility rule operationalized in the flow uses the
maximum, and (b) a single-percentile RD would be subject to manipulation
concerns at multiple cutoffs simultaneously; the max-rule is the
sharp implementation.

### Cutoff and treatment indicator

Cutoff $c = 80$. The eligibility indicator $D_i = 1[p_i \geq 80]$ maps
each student to one of two regimes:

- $D_i = 1$: eligible regime → receives reveal + apply-guide + coach;
  conditional on $D_i = 1$, receives affirmation w.p. 1/2.
- $D_i = 0$: not-eligible regime → receives reveal + coach only.

This is a **sharp** RD on $D_i$ because $D_i$ is a deterministic
function of $p_i$.

### Estimand

The reduced-form RD parameter:

$$
\tau_{RD} = \lim_{p \downarrow 80} E[Y_i \mid p_i = p] \;-\; \lim_{p \uparrow 80} E[Y_i \mid p_i = p]
$$

interpretable, under the decomposition in chapter 2, as

$$
\tau_{RD} = \tfrac{1}{2} \bigl(E[Y_i(T) - Y_i(N) \mid p_i = 80]\bigr) + \tfrac{1}{2} \bigl(E[Y_i(C) - Y_i(N) \mid p_i = 80]\bigr)
$$

where $Y_i(N)$ is the not-eligible (reveal-only) potential outcome.

### Identifying assumptions

1. **Continuity of potential outcomes.** $E[Y_i(s) \mid p_i = p]$ is
   continuous in $p$ at $p = 80$ for $s \in \{T, C, N\}$.
   *Threat:* none plausible — the cutoff is administrative and known
   only to MINERD ex-post, not to students.
2. **No manipulation of the running variable.** Students cannot
   strategically place themselves above or below $p = 80$, because
   percentiles are computed by MINERD after exam scoring.
   *Test:* McCrary (2008) density test on the empirical distribution
   of $p_i$ within ±10 of the cutoff.
3. **Sharpness.** All eligibles see the apply-guide + coach; no
   non-eligible does. By construction of the flow's routing.

### Estimator

Local-linear regression with triangular kernel, optimal bandwidth $\hat h$
via Calonico, Cattaneo, and Titiunik (2014); bias-corrected with robust
inference (Calonico, Cattaneo, Farrell, Titiunik 2017; the `rdrobust`
package). Specification:

$$
y_i = \alpha + \tau D_i + \gamma_1 (p_i - 80) + \gamma_2 D_i (p_i - 80) + \varepsilon_i, \quad |p_i - 80| \leq \hat h
$$

The reported $\tau$ is the MSE-optimal bias-corrected estimate, with
robust 95% confidence intervals.

### Robustness specifications

1. **Polynomial order.** Local quadratic and local cubic alternatives.
2. **Bandwidth sensitivity.** Half, full, and double the
   MSE-optimal bandwidth.
3. **Donut RD.** Drop $|p_i - 80| < 1$ to address any local-rounding
   concern in MINERD percentile reporting.
4. **Covariate balance.** Test continuity of pre-treatment covariates
   (gender, region, school type, score in math, score in language)
   across the threshold.
5. **Placebo cutoffs.** Estimate $\tau$ at $p = 70$ and $p = 90$, expect
   null effects.

### Power

See chapter 6 — within ±10 percentile bandwidth, we expect roughly
30,000 students with a roughly uniform empirical density. Optimal CCT
bandwidths in past studies have ranged 4–8 percentile points; effective
sample for the local-linear estimator is on the order of 10,000–15,000.

## 4.3 Joint identification

The two estimands $\beta_{RCT}$ and $\tau_{RD}$ are estimated on
overlapping samples — all eligibles for the RCT, students within
bandwidth $\hat h$ of $p = 80$ for the RD. The RCT identifies the
identity-affirmation effect over the entire eligible support. The RD
identifies a bundle effect at the cutoff. Combining them allows us to
back out the friction-reduction effect at the cutoff:

$$
\widehat{\tau}_{\text{friction}} \;=\; 2\,\widehat{\tau}_{RD} - \widehat{\beta}_{RCT}\bigl|_{p_i = 80}
$$

where the RCT estimate is evaluated at the cutoff (we estimate a
local-linear projection of $\widehat{\beta}_{RCT}$ on $p_i$ to identify
the slope-with-percentile dimension; the value at $p_i = 80$ is the
relevant quantity here).

This three-estimand decomposition — affirmation, friction, RD bundle —
is the central methodological contribution of the design.

## 4.4 Randomization integrity checks

Before unblinding the primary outcome, we run a battery of integrity
checks:

1. **Balance.** Test for differences in 12 pre-treatment covariates
   (`score_math`, `score_lang`, six percentiles, gender, region,
   school type, `scholarship_eligible`) across T and C. Expect <
   one of twelve significant at α=0.05 by chance.
2. **Attrition equality.** Test for differential dropout at each module
   between T and C arms.
3. **Stratum-level balance.** Within each stratification cell, the
   share of T should be exactly 50% (block size 4 is divisible, so
   even-numbered cells have exact balance; odd-numbered cells have
   one-record imbalance that randomizes across cells).
4. **Permutation test.** Generate 1,000 alternative random
   permutations under the same seed family; compute the distribution
   of $\widehat\beta_{RCT}$ under the null; the actual point estimate
   should fall in the appropriate tail.

The next chapter defines the outcomes and the formal hypotheses.
