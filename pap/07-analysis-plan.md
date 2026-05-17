# 07 — Analysis Plan

This chapter specifies the regression specifications, the inference
procedures, the handling of missing data, and the robustness battery in
sufficient detail to be replicated from this document and the data alone.

## 7.1 Sample and unit of analysis

Unit: student × cohort (the participant record). The analysis sample
includes all students who:

1. Have a participant record in `public.participants` with
   `workspace_id` matching the Pruebas Nacionales RD workspace.
2. Have valid percentile data on all six reference-group measures.
3. Were issued a share-link prior to the assignment cutoff date.

Sub-samples:

- **RCT analysis sample (S_RCT):** all eligibles ($p_i \geq 80$) — ITT.
- **RCT compliance sample (S_RCT^c):** $S_{RCT} \cap \{\text{opened link}\}$
  — for sensitivity analysis (TOT).
- **RCT completion sample (S_RCT^complete):** $S_{RCT} \cap \{\text{reached coach}\}$
  — for outcome P1, since P1 is measured at coach.
- **RD analysis sample (S_RD):** $\{i : |p_i - 80| \leq \hat h\}$ for
  the MSE-optimal bandwidth $\hat h$.

## 7.2 Primary RCT specification (H1)

### Equation

For each student $i$ in $S_{RCT}^{complete}$:

$$
Y_i = \alpha + \beta T_i + \sum_{s} \lambda_s \mathbb{1}[\text{stratum}_i = s] + \gamma' X_i + \varepsilon_i
$$

where:

- $Y_i$ is the binary primary outcome (P1).
- $T_i \in \{0, 1\}$ indicates assignment to T.
- $\lambda_s$ are stratum fixed effects (~120 cells, with collinear
  cells dropped automatically).
- $X_i$ is a pre-specified vector of baseline covariates included for
  precision (not identification): `score_math`, `score_lang`, six
  percentiles, gender dummies, age, school type, region (already in
  stratum fixed effects but kept for completeness in alternative
  specifications). Continuous covariates are demeaned.
- $\varepsilon_i$ is the residual.

### Estimator and inference

OLS on the binary outcome (linear probability model) for the primary
spec, with HC2 robust standard errors. We additionally report:

- **Cluster-robust SEs at the school level** (since stratification is
  at the participant level, within-school correlations of unobserved
  determinants may inflate naive SEs).
- **Wild cluster bootstrap** with 999 replications, since the number
  of schools may be relatively small in a pilot rollout.
- **Logit alternative** as a robustness check; report average marginal
  effects.

### Reporting

We report $\widehat\beta$ with HC2 SE, robust 95% CI, and one-sided
p-value for $H_0: \beta = 0$ vs. $H_1: \beta > 0$ as specified in
chapter 5. We additionally report the two-sided p-value for transparency.

## 7.3 Primary RD specification (H3)

### Equation

For each student $i$ in $S_{RD}$:

$$
Y_i = \alpha + \tau D_i + \gamma_1 (p_i - 80) + \gamma_2 D_i (p_i - 80) + u_i
$$

estimated with triangular kernel weights $K\left(\frac{p_i - 80}{\hat h}\right)$
and bandwidth $\hat h$ selected by the MSE-optimal criterion of
Calonico, Cattaneo, and Titiunik (2014).

### Estimator and inference

`rdrobust` (Stata / R / Python). We report:

- The MSE-optimal point estimate $\widehat\tau^{\text{MSE}}$.
- The bias-corrected point estimate $\widehat\tau^{\text{BC}}$.
- The robust 95% CI from Calonico, Cattaneo, Farrell, Titiunik (2017).

### Bandwidth

MSE-optimal bandwidth $\hat h^{\text{MSE}}$ is the primary report. We
additionally report:

- $0.5 \cdot \hat h^{\text{MSE}}$ and $2 \cdot \hat h^{\text{MSE}}$ for
  sensitivity.
- Coverage-error-rate-optimal bandwidth from Calonico et al. (2018) for
  inference robustness.

### Manipulation test

McCrary (2008) density test on the empirical distribution of $p_i$ in
the ±15 window, with binwidth = 0.5 percentile points. Pre-specified
threshold: p-value < 0.05 triggers a discussion of manipulation
mechanism but does not invalidate the estimate.

### Covariate balance at the cutoff

For each pre-treatment covariate $X_k$ in the precision-control vector
of section 7.2, we estimate the RD specification with $X_k$ as the
outcome and report $\widehat\tau$ for each. Pre-specified threshold:
fewer than two of the twelve balance tests reject at α = 0.05 indicates
balance.

## 7.4 Secondary outcomes (H2, S1–S5)

### S1 — Number of institutions named (count)

Poisson regression with the same right-hand side as the primary
specification. Report incidence rate ratio and 95% CI.

### S2 — Time on apply-steps (log-continuous)

OLS on $\log(\text{seconds})$, same right-hand side. Restrict to
$\text{seconds} > 0$ (drop students who skipped the page — analyze
separately as completion outcome).

### S3 — Belief-updating magnitude (continuous moderator)

Not an outcome per se; appears as a moderator in the H6 heterogeneity
test (section 7.6).

### S4 — Certificate completion (binary)

LPM with same right-hand side as primary.

### S5 — Aspirations shift (binary)

LPM, restricted to students who answered "unsure" pre-flow. Same
right-hand side.

### Multiplicity for secondary battery

Benjamini-Hochberg FDR correction across the family {S1, S2, S4, S5, P2}
at FDR α = 0.10.

## 7.5 Pre-specified heterogeneity (H4, H5, H6)

### H4 — Tier × T

$$
Y_i = \alpha + \beta T_i + \sum_{t} \theta_t \text{tier}_i^t + \sum_{t} \pi_t T_i \times \text{tier}_i^t + \lambda_s + \gamma' X_i + \varepsilon_i
$$

where $\text{tier}_i^t$ is an indicator for $i$ being in tier $t \in
\{1, 5, 10, 20\}$. Joint F-test on $\{\pi_t\}$ for H4. Per-tier $\pi_t$
estimates reported for descriptive purposes.

### H5 — Gender × T

Same specification with `gender_F_i` × T_i interaction. Test
$\pi^{F} > 0$.

### H6 — Belief-update × T

Same specification with $\Delta_i$ (continuous) × $T_i$ interaction.
Test $\pi^{\Delta} > 0$.

### Family-wise correction

Holm-Bonferroni across {H4, H5, H6} at α = 0.05.

## 7.6 Missing data

### Outcome missingness

Students who do not reach the coach module are missing on P1.
Pre-specified handling:

1. **Primary:** ITT on $S_{RCT}^{complete}$ (complete-case for P1,
   acknowledging this is technically a complier-average effect with
   respect to coach completion).
2. **Lee bounds:** Lee (2009) bounds on the ITT, addressing
   potentially differential attrition between T and C. If the bounds
   exclude zero in the hypothesized direction, the finding is robust
   to attrition.
3. **Inverse-probability weighting:** Logistic regression of
   completion-to-coach on baseline covariates within each arm; IPW
   estimate as supplementary report.

### Covariate missingness

Continuous covariates with < 5% missingness: mean imputation with
missingness indicator. With ≥ 5% missingness: full-information
maximum-likelihood or multiple imputation.

## 7.7 Robustness battery

Reported as supplementary tables, not used for primary inference:

1. **Logit vs. LPM.** Re-estimate H1 with logistic regression.
2. **Cluster-robust SEs at school level.**
3. **Wild cluster bootstrap (999 reps).**
4. **Donut RD.** Drop $|p_i - 80| < 1$ for H3.
5. **Quadratic local polynomial** for H3.
6. **Permutation inference** for H1: 1,000 alternative permutations
   within strata, compare $|\widehat\beta|$ to the permutation
   distribution; report exact p-value.
7. **Pre-specified subsamples:** repeat H1 within (i) public-school
   students, (ii) rural region students, (iii) below-median household
   income proxy (if available).

## 7.8 Long-term outcome analyses (H7)

Conducted as a follow-up exercise after admin-data linkage. Same
specifications as H1 and H3 with outcomes L1, L2, L3 in place of P1.
The analyses are pre-registered but not powered by the primary sample-
size calculation, since attrition between flow completion and the
admin-data outcome window may be substantial.

## 7.9 Reporting standards

The final report will follow CONSORT-AI reporting guidelines for digital
behavioral interventions (Cruz Rivera et al. 2020) and the AEA RCT
Registry's pre-analysis-plan adherence template. Specifically:

- Pre-registered vs. exploratory analyses clearly distinguished.
- All pre-registered hypotheses reported regardless of result.
- Effect sizes reported in raw units, percentage points, and
  standardized effect sizes (Cohen's $d$ or odds ratio as appropriate).
- Sample sizes reported at every stage of attrition.
- Code committed to a public repository at the time of publication.

The final chapter discusses ethics, threats to validity, and known
limitations of the design.
