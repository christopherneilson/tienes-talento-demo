# 02 — Theory of Change

## 2.1 Logic model

The "Tienes Talento" intervention is hypothesized to operate through three
distinct channels, each of which is partially identified by the study
design. Letting $A_i$ denote the binary outcome "applies to a selective
program or scholarship," we conceptualize:

$$
A_i = f(B_i, I_i, C_i, \varepsilon_i)
$$

where $B_i$ is the student's belief about her own academic standing,
$I_i$ is the strength of her academic-identity self-image (the extent to
which she sees herself as a "high-talent" student), and $C_i$ is the
perceived application cost (paperwork, deadlines, the cognitive cost of
choosing among institutions). The flow's components map onto each of these
three arguments:

| Component | Channel | Manipulated for |
|---|---|---|
| Predict-then-reveal of percentiles | $B_i$ — belief about own standing | All eligibles + non-eligibles |
| "Tienes Talento" affirmation + tier video | $I_i$ — identity self-image | T-arm eligibles only |
| Four-step apply guide + AI coach | $C_i$ — application cost | All eligibles (T + C) |

This logic implies that the **RCT contrast (T vs. C among eligibles)
identifies the partial effect of $I_i$**, holding $B_i$ and $C_i$ constant
(since both arms see the reveal and both arms see the apply-guide). The
**RD contrast (eligible vs. not-eligible at p = 80) identifies the joint
effect of $C_i$ plus the part of $I_i$ that is induced by being labeled
"eligible"**, since non-eligibles see neither the apply guide nor the
affirmation but do see the reveal of their own percentiles.

## 2.2 Channel 1 — Information

Predict-then-reveal pedagogy makes the information shock more salient.
In the flow's stages 2 and 3, the student first commits to a guess of
her own percentile in six reference groups before the actual values are
shown (stage 4). This generates two effects:

1. **Salience.** The contrast between the prediction and the truth is
   foregrounded, which the cognitive-psychology literature (Frederick
   et al. 2002, Lerner et al. 2015) suggests increases the probability
   that the new information is encoded in memory and updates
   downstream beliefs.
2. **Implicit calibration.** Students whose priors are systematically
   pessimistic see the largest positive update; students with accurate
   priors see no update. This generates within-sample heterogeneity that
   we exploit in section 7 (analysis plan, heterogeneity tests).

The expected sign of belief updating on application behavior is
positive: higher subjective probability of "being in the top X%" raises
the expected return from applying to selective programs.

## 2.3 Channel 2 — Identity

The "Tienes Talento" affirmation is the active manipulation that the RCT
isolates. The page (module ID `pn-tienes-talento`) does three things
that the literature identifies as identity-shifting:

1. **Direct labeling.** "Tienes Talento, {first_name}" — a personalized,
   second-person labeling claim. Direct labeling has been documented to
   shift academic self-concept in adolescents (Walton and Cohen 2007,
   2011; Aronson and Steele 1995).
2. **Statistical anchoring.** "You are in the top X% of your reference
   group" — converts the abstract identity claim into a verifiable
   statistic, which the persuasion literature (Petty and Cacioppo 1986)
   suggests increases attitude change among more analytical recipients.
3. **Counterfactual framing.** "Esto no es algo común" — explicitly
   contrasts the student's position with the modal student in her peer
   group. This activates a comparison frame that is hypothesized to
   reduce the "becas no son para gente como yo" type of identity-based
   self-exclusion documented in qualitative DR fieldwork.

The tier-matched motivational video (modules `pn-video-top-1` through
`-20`) reinforces channel 2 with a different sensory modality (audio
voiceover by a consistent Spanish-DR speaker) and an enforced viewing
delay (`enableButtonDelay: true`, 20–30 seconds). The literature on
video-based information interventions (Yeager et al. 2019) suggests this
modality combination is more effective than text alone.

Note that the tier itself is a function of the running variable
(`maxPercentile`), not of treatment assignment. Tier therefore introduces
heterogeneity within the T arm but is exogenous to T-vs-C assignment
conditional on `maxPercentile`. We pre-specify tier × T interactions in
the analysis plan.

## 2.4 Channel 3 — Frictions

The four-step apply guide (`pn-apply-steps`) operationalizes the
friction-reduction channel:

1. **Step 1** — identify 3–5 candidate institutions, with concrete
   examples by sector (public flagship, public technical, private
   technical).
2. **Step 2** — direct link to the MESCyT scholarship portal.
3. **Step 3** — document checklist (cédula, transcripts, photo,
   motivation letter).
4. **Step 4** — deadline awareness + AI-coach handoff.

The AI coach (`pn-coach`, profile = `general`) extends the
friction-reduction channel into personalized dialogue: the student can
ask about specific institutions and receive answers grounded in her own
scores and stated interests (the coach receives `includeWorkflowData: true`
and reads the full participant record).

Friction-reduction interventions have well-established positive effects
on application behavior in the literature (Bettinger et al. 2012,
Castleman et al. 2018). In this study, the friction channel is held
constant within the eligible population (both T and C arms see the
apply-steps and the coach), so the RCT does not identify it. It is
identified in part by the RD contrast, alongside the affirmation channel.

## 2.5 Mapping channels to estimands

Define potential outcomes:

- $Y_i(T)$: outcome if assigned to treatment (reveal + affirmation +
  apply guide).
- $Y_i(C)$: outcome if assigned to eligible control (reveal + apply guide).
- $Y_i(N)$: outcome if not eligible (reveal only).

The RCT estimand:

$$
\beta_{RCT} = E[Y_i(T) - Y_i(C) \mid p_i \geq 80] \quad = \quad \text{effect of identity affirmation}
$$

The sharp-RD estimand at $c = 80$:

$$
\tau_{RD} = \lim_{p \downarrow 80} E[Y_i \mid p_i = p] - \lim_{p \uparrow 80} E[Y_i \mid p_i = p]
$$

Under random assignment within eligibles, the RD limit from above is:

$$
\lim_{p \downarrow 80} E[Y_i \mid p_i = p] = \tfrac{1}{2}\, E[Y_i(T) \mid p_i = 80] + \tfrac{1}{2}\, E[Y_i(C) \mid p_i = 80]
$$

and from below:

$$
\lim_{p \uparrow 80} E[Y_i \mid p_i = p] = E[Y_i(N) \mid p_i = 80]
$$

so

$$
\tau_{RD} = \tfrac{1}{2}\, E[Y_i(T) - Y_i(N) \mid p_i = 80] + \tfrac{1}{2}\, E[Y_i(C) - Y_i(N) \mid p_i = 80]
$$

The two terms in $\tau_{RD}$ correspond respectively to the
"reveal + affirmation + apply" bundle effect and the "reveal + apply"
bundle effect (each net of the "reveal-only" counterfactual). Combining
with $\beta_{RCT}$ gives us the system:

$$
\beta_{RCT} = E[Y_i(T) - Y_i(C) \mid p_i = 80] \quad \text{(identity affirmation)}
$$

$$
2\tau_{RD} - \beta_{RCT} = 2 E[Y_i(C) - Y_i(N) \mid p_i = 80] \quad \text{(friction reduction)}
$$

so the RCT and RD jointly identify both the identity-affirmation effect
(directly) and the friction-reduction effect (as a function of $\tau_{RD}$
and $\beta_{RCT}$) at the eligibility margin. The information-only
channel — reveal in isolation — is not directly identified by this design,
but a triangulation argument with the existing literature provides bounds.

## 2.6 Why the RCT alone is not enough

A natural objection is: if the policy question is whether the bundle
works, why not test the bundle versus a true control (no intervention)?
We made two design choices that justify the layered design:

1. **Ethical equipoise.** Withholding the apply-guide from any group of
   eligible students is hard to defend given existing evidence that
   friction-reduction works. The eligible control arm therefore retains
   the apply-guide and the coach.
2. **Mechanistic interpretation.** A bundle-vs-nothing contrast cannot
   distinguish which component drives any effect — which is precisely
   the question MESCyT and MINERD will ask when deciding whether to
   scale a future implementation. The decomposition $\beta_{RCT}$ +
   $\tau_{RD}$ is the policy-relevant decomposition.

The next chapter describes the intervention design at the
module-by-module level.
