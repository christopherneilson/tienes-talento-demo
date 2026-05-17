# 03 — Intervention Design

This chapter documents what each arm of the trial actually experiences,
mapped to module IDs in
 (in the private module-flow-engine repo).
Total duration of the flow is approximately ten minutes; treated students
see roughly three additional minutes of content relative to eligible
controls.

## 3.0 The student journey at a glance

![Student journey through the Tienes Talento intervention — common prologue, three-way branching at the eligibility router, and re-merge at the AI coach](../research/pruebas-nacionales-student-flow.svg)

**Interactive demo.** A clickable mockup of the full student journey,
with a dev-panel toggle for switching among the three RCT branches
(treatment / eligible-control / not-eligible), is available at:

- **Live (standalone host):** [https://www.christopher-neilson.com/tienes-talento-demo/](https://www.christopher-neilson.com/tienes-talento-demo/)
- **Source (this repo):** [`index.html`](../index.html)

The demo pre-bakes three participant profiles — María (T arm, top 8% in
school math), Carlos (C arm, top 6% in school math), Ana (not eligible) —
and renders the flow inside a phone frame so reviewers can walk through
exactly what a student sees.

The flow chart below summarizes the same routing logic for the
analytical reader:

```mermaid
flowchart TD
  Welcome[Welcome · Identity · Consent<br/><sub>pn-welcome → pn-consent</sub>]
  Intro[Intro Video · Predict ×6<br/><sub>pn-intro-video → pn-predict-*</sub>]
  Interests[Aspirations · Interests Bot<br/><sub>pn-aspirations → pn-interests-bot</sub>]
  Reveal[Reveal · Math + Lang Percentiles<br/><sub>pn-reveal-math, pn-reveal-lang</sub>]
  Calc{pn-calc + router<br/>maxPercentile ≥ 80?<br/>treatment_arm = T or C?}
  TT["¡Tienes Talento, {name}!<br/><sub>pn-tienes-talento</sub>"]
  Video[Tier Video<br/><sub>pn-video-top-1/5/10/20</sub>]
  EC[Eligible Control<br/><sub>pn-eligible-control</sub>]
  NE[Not eligible<br/><sub>pn-not-eligible</sub>]
  Apply[Apply Steps Guide · 4 steps · MESCyT<br/><sub>pn-apply → pn-apply-steps</sub>]
  Coach[AI Coach · personalized suggestions<br/><sub>pn-coach</sub><br/>📍 Primary outcome captured]
  Cert[Certificate · Final<br/><sub>pn-certificate → pn-final</sub>]

  Welcome --> Intro --> Interests --> Reveal --> Calc
  Calc -->|eligible · T 50%| TT --> Video --> Apply
  Calc -->|eligible · C 50%| EC --> Apply
  Calc -->|not eligible| NE --> Coach
  Apply --> Coach --> Cert

  classDef common fill:#050933,stroke:#050933,color:#fff;
  classDef tarm fill:#557AFF,stroke:#557AFF,color:#fff;
  classDef carm fill:#8B96D9,stroke:#8B96D9,color:#fff;
  classDef nearm fill:#C8CFE5,stroke:#1F2B56,color:#050933;
  classDef router fill:#FF4D54,stroke:#FF4D54,color:#fff;
  class Welcome,Intro,Interests,Reveal,Apply,Coach,Cert common;
  class TT,Video tarm;
  class EC carm;
  class NE nearm;
  class Calc router;
```

The estimands derived from this routing structure are formalized in
chapter 4. Briefly: the **RCT contrast** is T vs. C among eligibles
(left and middle columns of the branched section); the **RD contrast**
is eligible vs. not-eligible at the percentile cutoff $p = 80$
(everything-above versus right column).

## 3.1 Common prologue — all arms

Every participant, regardless of arm, completes the following sequence:

1. **`pn-welcome`** — Hero page with personalized greeting
   ("¡Felicidades, {first_name}!") and a short framing of the
   ten-minute journey.
2. **`pn-identity-confirm`** — Identity-confirmation block. Displays the
   student's name, school, and region from the participant record.
   Students who answer "this is not me" are routed to `pn-identity-wrong`
   (a soft termination page directing them to their program coordinator)
   and are excluded from analysis.
3. **`pn-consent`** — Informed-consent module. Students who decline are
   routed to `pn-exit` and excluded.
4. **`pn-intro-video`** — A 30-second intro video framing the
   predict-then-reveal pedagogy. Voiceover script in
   [`pruebas-nacionales-AI-PROMPTS.md`](../../../pruebas-nacionales-AI-PROMPTS.md)
   §2.1.
5. **`pn-predict-intro`** through **`pn-predict-lang-country`** — Six
   prediction questions. The student commits to a guess of her own
   percentile in each of the six reference groups before any actual
   results are shown. Responses stored as
   `responses.q_pred_math_school`, etc.
6. **`pn-aspirations`** and **`pn-router-aspirations`** — One yes/unsure
   question on post-secondary plans, routing into a brief follow-up
   question block or directly to the interests bot.
7. **`pn-interests-bot`** — An open-ended AI conversation about academic
   interests (`botProfile: 'explorer'`, max 8 iterations). Captures
   stated areas of interest used downstream by the coach.
8. **`pn-reveal-intro`** → **`pn-reveal-math`** → **`pn-reveal-lang`** —
   Drum-roll transition, then per-subject reveal pages comparing the
   student's actual percentiles to her predictions in all six reference
   groups.

At the end of the common prologue the student has (a) committed to
priors, (b) seen the truth, and (c) stated her academic interests in her
own words. The next module routes by eligibility and arm.

## 3.2 Eligibility computation

Module **`pn-calc`** (a `calc` node) executes the following expression
over the participant's metadata:

```javascript
(() => {
  const a = participant.metadata.percentile_school_math_5y;
  const b = participant.metadata.percentile_region_math;
  const c = participant.metadata.percentile_country_math;
  const d = participant.metadata.percentile_school_lang_5y;
  const e = participant.metadata.percentile_region_lang;
  const f = participant.metadata.percentile_country_lang;
  const maxP = Math.max(a, b, c, d, e, f);
  const elig = maxP >= 80;
  const arm = participant.metadata.treatment_arm || 'C';
  return {
    isEligible: elig,
    treatmentArm: arm,
    showTalentMsg: elig && arm === 'T',
    maxPercentile: maxP,
    topPercentRank: 100 - maxP
  };
})()
```

This writes four values into the runtime context:

- `isEligible` — true iff the student's best percentile across the six
  measures is ≥ 80.
- `treatmentArm` — "T" or "C" (defaults to "C" if missing).
- `showTalentMsg` — true iff `isEligible && treatmentArm === 'T'`.
- `maxPercentile` — the running variable for the RD design.
- `topPercentRank` — 100 minus `maxPercentile`, used in the affirmation
  copy ("top X%").

**Critical invariant for identification: `treatment_arm` is assigned at
the participant-record level prior to share-link generation**. Once a
record exists with `treatment_arm: 'T'`, the student receives the
affirmation. The assignment mechanism is described in chapter 4.

## 3.3 Router

Module **`pn-router-talent`** dispatches on `showTalentMsg` and
`isEligible`:

```text
showTalentMsg == true   → pn-tienes-talento      (T-arm path)
isEligible == true      → pn-eligible-control    (C-arm path)
else                    → pn-not-eligible        (RD-comparison path)
```

The three downstream paths converge at `pn-coach-intro` (for the
non-eligible path) or at `pn-apply` (for both eligible paths).

## 3.4 Treatment arm — what T students see

Treated students see two additional screens before merging back with
the control arm at `pn-apply`:

### 3.4.1 `pn-tienes-talento`

A full-screen `info.page` titled **"¡Tienes Talento, {first_name}!"**
with the following content structure:

1. **Headline** — "Estás entre los mejores estudiantes del país."
2. **Statistical anchor** — "Tus resultados en las Pruebas Nacionales te
   ubican en el top {topPercentRank}% de tu grupo de referencia."
3. **Counterfactual claim** — "Esto no es algo común."
4. **Opportunity enumeration** — bulleted list of concrete eligible
   programs: UASD/ISFODOSU public flagships, ITLA/INTEC technical
   institutes, MESCyT becas internacionales, selective private
   programs with partial or full funding.
5. **Region anchor** — "En {region}, estudiantes con resultados como
   los tuyos están construyendo carreras en ingeniería, medicina,
   educación, derecho — y mucho más."
6. **Action CTA** — "El talento abre puertas. Vamos a abrirlas."

The copy is intentionally personalized on three dimensions: name,
top-percent rank, and region. Personalization is hypothesized to
strengthen the identity-update mechanism described in chapter 2 by
making the affirmation feel addressed to the individual rather than
generic.

### 3.4.2 `pn-router-video-tier` → `pn-video-top-{1|5|10|20}`

A second router dispatches on `maxPercentile`:

```text
maxPercentile >= 99  → pn-video-top-1
maxPercentile >= 95  → pn-video-top-5
maxPercentile >= 90  → pn-video-top-10
else                  → pn-video-top-20
```

Each video module enforces a viewing delay (`enableButtonDelay: true`)
of 20–30 seconds, ensuring that the student has watched the substantive
portion of the tier-matched 30-second voiceover. Voiceover scripts are
in [`pruebas-nacionales-AI-PROMPTS.md`](../../../pruebas-nacionales-AI-PROMPTS.md)
§§2.2–2.5.

The four tier videos differ substantively in framing:

- **Top 1%** — "Excepcional. Becas competitivas nacionales e
  internacionales."
- **Top 5%** — "Sobresaliente. Universidades públicas selectivas,
  becas, programas técnicos."
- **Top 10%** — "Excelente. Posición ventajosa para aplicar a becas y
  programas competitivos."
- **Top 20%** — "Muy bueno. Opciones que no todos los estudiantes
  tienen."

The tier framing escalates in language strength as percentile rises,
but the action implication ("apply now") is held constant across all
four. This is a deliberate design choice: tier × T heterogeneity is a
pre-specified secondary outcome (see chapter 7), and we want
between-tier differences in effect to reflect differential identity
salience, not differential action framing.

## 3.5 Control arm — what C students see

The eligible-control arm sees a single screen:

### 3.5.1 `pn-eligible-control`

A short `info.page`:

> **Tus oportunidades, {first_name}**
>
> Has terminado las Pruebas Nacionales con buenos resultados. Hay
> programas, becas e instituciones donde puedes aplicar. Vale la pena
> explorar lo que está disponible. En la próxima pantalla te contamos
> cómo aplicar a una beca.

This page is deliberately understated. It acknowledges the student's
performance without using the identity-affirmation language ("tienes
talento," "top X%", "esto no es algo común") that characterizes the T
arm. The contrast is the substantive treatment manipulation.

## 3.6 Common apply path — both eligible arms

After their respective arm-specific content, both T and C students
arrive at:

1. **`pn-apply`** — A brief framing page ("Cómo aplicar a una beca").
2. **`pn-apply-steps`** — A `step.guide` module with four numbered steps
   (identify institutions, visit MESCyT portal, prepare documents, apply
   before deadline). The full content is documented in the workflow JSON;
   the step content is held identical across T and C arms.
3. **`pn-coach-intro`** → **`pn-coach`** — An AI-coach conversation
   (`botProfile: 'general'`, max 10 iterations) initialized with the
   student's actual scores and a personalized opening.
4. **`pn-completion`** → **`pn-certificate`** → **`pn-final`** —
   Celebration page, certificate, and farewell.

## 3.7 Not-eligible path

Students whose `maxPercentile < 80` see:

1. **`pn-not-eligible`** — A short framing page ("Cada puntaje es un
   punto de partida"), routes directly to the coach.
2. **`pn-coach-intro`** → **`pn-coach`** → **`pn-completion`** →
   **`pn-certificate`** → **`pn-final`**.

Critically, the not-eligible path **skips the apply-steps**. This is
the structural feature that the RD design exploits: students just
below the eligibility threshold do not see the apply-steps, while
students just above do (regardless of arm). The discontinuity in the
bundle of content (apply-steps + half-of-students seeing the
affirmation) at $p = 80$ is the source of identification for $\tau_{RD}$.

## 3.8 Asset and delivery infrastructure

- **Hosting:** Firebase Hosting (`surveybuilder-tether.web.app`); static
  assets on GCS bucket `melo-assets-prod`.
- **Delivery:** Personalized share-links of the form
  `https://surveybuilder-tether.web.app/run/<shareToken>`, distributed
  via WhatsApp/SMS by MESCyT or partner.
- **Mobile-first:** Designed and tested at 375×667 viewport; the vast
  majority of students will open links from WhatsApp on smartphones.
- **Idempotency:** Share tokens are single-participant; a student may
  revisit the link and resume mid-flow.
- **Telemetry:** Each module emits a step-completion event with
  timestamp, recorded in `public.execution_steps`. This is the
  observational basis for engagement-side secondary outcomes
  (time-on-step, completion rates).

The next chapter formalizes the identification strategy.
