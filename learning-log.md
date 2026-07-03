# Credit Risk Modeling — Learning Log

A structured, mastery-based self-study record covering the BlueCourses "Basic
Credit Risk Modeling for Basel/IFRS 9" outline. Run by the process in
`skill.md`. Python-first; SAS skipped; R optional. Basic/working depth.

> How to use: each day, name a topic. The coach assigns a video + reading and
> sets objectives, you learn and summarize, the coach reviews and audits, and it
> all lands in that topic's block below. See `skill.md` for the full workflow.

---

## Table of contents

1. [How to fill a topic block (template)](#template)
2. [Legend](#legend)
3. [Course map & progress](#coursemap)
4. [Starter resource shelf](#shelf)
5. Modules
   - [Module 0 — Orientation & setup](#m0)
   - [Module 1 — Credit scoring foundations](#m1)
   - [Module 2 — Regulation: Basel & IFRS 9 / CECL](#m2)
   - [Module 3 — Data preprocessing](#m3)
   - [Module 4 — Classification techniques for PD](#m4)
   - [Module 5 — Model performance & validation](#m5)
   - [Module 6 — Survival analysis (optional)](#m6)
   - [Module 7 — Default, ratings & PD calibration](#m7)
   - [Module 8 — Loss Given Default (LGD)](#m8)
   - [Module 9 — Exposure at Default (EAD)](#m9)
   - [Module 10 — Expected Loss & ECL (capstone)](#m10)
6. [Weekly audits](#weekly)
7. [Module audits](#moduleaudits)
8. [Final audit](#final)
9. [Resurface queue](#resurface)

---

## 1. How to fill a topic block (template) {#template}

Copy this per topic when it starts. Delete the guidance in parentheses.

```
### N.M Topic name {#anchor-id}
Priority: CORE | Prior: — | Status: [NOT STARTED]

- Learn date:
- Night-audit date:
- Mastery: —/4
- Prior-knowledge note:

Resources
- Video: [title](url) — ~MM min — (why)
- Reading: [title](url) — (why)
- Ref: (one-line pointer/citation for later review)

Learning objectives (coach-set)
- [ ] objective 1
- [ ] objective 2
- [ ] objective 3

My summary
- Video summary: (my words)
- Document summary: (my words)

Coach review
- Confirmed understanding:
  - ...
- Misunderstandings:

  | ID            | Description | Status | Resolved |
  |---------------|-------------|--------|----------|
  | M-anchor-01   |             | [OPEN] |          |

Remediation notes
- ...

Night audit
- Q1 (Basic — Understand): ...
  - Answer:
  - Eval: —/4 — <level>. [+] ... [~] ... [-] ... [=] ... Verdict: ...
- Q2 (Medium — Apply): ...
  ...

Residual gaps / review more
- ...

Sign-off
- [ ] Topic mastered — date:
```

---

## 2. Legend {#legend}

Topic status: `[NOT STARTED]` / `[IN PROGRESS]` / `[MASTERED]`
Misunderstanding status: `[OPEN]` / `[REVISITING]` / `[RESOLVED]`
Priority: `CORE` (do it) · `REC` (recommended) · `OPT` (optional / later)
Prior: `SKIM` (you likely know the mechanics — focus on the credit-risk angle) · `—` (new)
Mastery: best/most-recent audit score for the topic, 0–4 (see `skill.md` §9).
Question bands: Basic (remember/understand) · Medium (apply/analyze) · Hard (evaluate/create).

---

## 3. Course map & progress {#coursemap}

Curated from the BlueCourses outline: small items grouped, big ones split, SAS
dropped. `CORE` is the recommended path to prioritize; tackle `OPT` later.

| #   | Lesson | Pri | Prior | Status | Mastery |
|-----|--------|-----|-------|--------|---------|
| 0.1 | How this program works | CORE | — | [NOT STARTED] | —/4 |
| 0.2 | Python setup & datasets | CORE | SKIM | [NOT STARTED] | —/4 |
| 1.1 | What is credit risk & credit scoring | CORE | — | [NOT STARTED] | —/4 |
| 1.2 | Retail vs corporate; application vs behavioral scoring | CORE | — | [NOT STARTED] | —/4 |
| 1.3 | Scoring approaches (statistical, expert, agency, shadow) | CORE | — | [NOT STARTED] | —/4 |
| 2.1 | Regulatory vs economic capital; Basel I–IV overview | CORE | — | [NOT STARTED] | —/4 |
| 2.2 | Standardized vs IRB; IRB architecture; Merton & RWA | CORE | — | [NOT STARTED] | —/4 |
| 2.3 | IFRS 9 ECL: staging/SICR, PIT vs TTC; CECL; lifecycle | CORE | — | [NOT STARTED] | —/4 |
| 3.1 | Data & variable types; denormalizing; sampling | REC | SKIM | [NOT STARTED] | —/4 |
| 3.2 | EDA & descriptive stats; missing values; outliers | REC | SKIM | [NOT STARTED] | —/4 |
| 3.3 | Categorization/binning; WOE & IV; transformation | CORE | — | [NOT STARTED] | —/4 |
| 4.1 | Linear vs logistic regression; why logistic for PD | CORE | SKIM | [NOT STARTED] | —/4 |
| 4.2 | Scorecards & nomograms | CORE | — | [NOT STARTED] | —/4 |
| 4.3 | Decision trees; cumulative/ordinal logistic; multiclass trees | REC | SKIM | [NOT STARTED] | —/4 |
| 5.1 | Validation setup: split, cross-validation, single sample | REC | SKIM | [NOT STARTED] | —/4 |
| 5.2 | Confusion matrix & metrics; ROC & AUC | REC | SKIM | [NOT STARTED] | —/4 |
| 5.3 | CAP & Accuracy Ratio (Gini), KS, lift, Mahalanobis, benchmarks | CORE | — | [NOT STARTED] | —/4 |
| 5.4 | Multiclass: confusion matrix, AUC, notch difference | OPT | — | [NOT STARTED] | —/4 |
| 6.1 | Survival basics: censoring, time-varying covariates, distributions | OPT | — | [NOT STARTED] | —/4 |
| 6.2 | Kaplan–Meier; AFT; Cox proportional hazards | OPT | — | [NOT STARTED] | —/4 |
| 6.3 | Discrete survival (lifetime PD link); competing risks; mixture cure | OPT | — | [NOT STARTED] | —/4 |
| 7.1 | Defining default; rating migration / transition matrices | CORE | — | [NOT STARTED] | —/4 |
| 7.2 | Rating philosophy (PIT vs TTC); rating mobility | CORE | — | [NOT STARTED] | —/4 |
| 7.3 | PD calibration (anchor / long-run average) | CORE | — | [NOT STARTED] | —/4 |
| 8.1 | LGD concepts; measurement; downturn LGD (Basel) | CORE | — | [NOT STARTED] | —/4 |
| 8.2 | Building an LGD dataset (cures, workout, discounting, bounds) | CORE | — | [NOT STARTED] | —/4 |
| 8.3 | LGD modeling approaches (beta, two-stage, trees, etc.) | CORE | — | [NOT STARTED] | —/4 |
| 8.4 | LGD performance, ratings & calibration; exposures in default | REC | — | [NOT STARTED] | —/4 |
| 9.1 | Defining EAD; EAD per Basel; drawings post-default | CORE | — | [NOT STARTED] | —/4 |
| 9.2 | CCF; development sample; bounds; EAD modeling; case study | CORE | — | [NOT STARTED] | —/4 |
| 10.1| Expected Loss & ECL; PD/LGD/EAD correlation; end-to-end | CORE | — | [NOT STARTED] | —/4 |

Rough pace: ~1 topic/day (double up easy ones). CORE-only path ≈ 6–8 weeks;
full outline incl. survival & advanced LGD ≈ 10–12 weeks.

---

## 4. Starter resource shelf {#shelf}

General anchors to draw from (per-topic, the coach picks a specific, current,
working link):

- Bart Baesens' free lectures/talks on YouTube and DataMiningApps — he authored
  the BlueCourses course and the reference book, so his free content maps closely.
- Reference book (for occasional deeper dives, not required): *Credit Risk
  Analytics* — Baesens, Rösch, Scheule (Wiley, 2016). Has an R companion.
- Free Python-oriented walk-throughs: 365 Data Science and DataCamp "Credit Risk
  Modeling in Python" (free previews cover PD/LGD/EAD basics).
- Regulation, primary sources: BCBS (Basel) at bis.org; EBA guidelines; the IFRS
  Foundation for IFRS 9.

(Links are chosen and verified per topic on the day, so they're current.)

---

## 5. Modules

Lesson headers below are the anchors and the skeleton. Expand each into a full
block (using the [template](#template)) when you start that topic.

### Module 0 — Orientation & setup {#m0}

### 0.1 How this program works {#m0-how}
Priority: CORE | Prior: — | Status: [MASTERED]
- Learn date: 2026-07-03
- Note: Orientation/procedural — no audit. Daily loop: assign -> learn ->
  summarize -> review -> resolve -> night audit -> document. Weekly + module +
  final audits; resurface queue for weak items.

### 0.2 Python setup & datasets {#m0-setup}
Priority: CORE | Prior: SKIM | Status: [MASTERED]
- Learn date: 2026-07-03
- Toolkit: pandas, numpy, scikit-learn, statsmodels; later: optbinning
  (WOE/IV/scorecards), lifelines (survival, M6).
- Primary dataset: German Credit (Statlog) — 1000 applicants, good/bad + 20
  features. Covers scoring/WOE/classification/performance/PD (M1,3,4,5,7).
  - UCI id 144 (fetch via ucimlrepo):
    https://archive.ics.uci.edu/ml/datasets/statlog+(german+credit+data)
  - Kaggle CSV: https://www.kaggle.com/datasets/uciml/german-credit
  - Licence: CC BY 4.0
- LGD (M8) & EAD (M9): German Credit has no loss/recovery data — add a
  recovery/exposure dataset when we reach those modules.
- Ref: setup complete — toolkit + German Credit chosen; #m0-setup.

### Module 1 — Credit scoring foundations {#m1}

### 1.1 What is credit risk & credit scoring {#m1-intro}
Priority: CORE | Prior: — | Status: [IN PROGRESS]

- Learn date: 2026-07-03
- Night-audit date:
- Mastery: —/4
- Prior-knowledge note: does expected-loss work at Ålandsbanken; PD/default not
  new. Focus objectives on formal definitions + score<->PD relationship + course
  vocabulary.

Resources
- Video: Credit risk modelling - an introduction
  (https://www.youtube.com/watch?v=NSfxb5hM3_g) — short series-opener overview.
- Reading: Altair - Introduction to Credit Scoring, Part One
  (https://altair.com/blog/articles/credit-scoring-series-part-one-introduction-to-credit-scoring)
  — defines scoring; application vs behavioral; scorecard/logistic idea.
- Optional: ListenData - A Complete Guide to Credit Risk Modelling
  (https://www.listendata.com/2019/08/credit-risk-modelling.html) — broader overview.
- Ref: intro to credit risk + credit scoring; score<->PD; #m1-intro.

Learning objectives (coach-set)
- [x] Define credit risk; who bears it and why banks care.
- [x] Explain what credit scoring is and what a score represents.
- [x] Relate score to probability of default (higher score = lower PD).
- [x] Explain good/bad framing and why a default definition is needed.
- [x] Distinguish application vs behavioral scoring (high level).

My summary
- Video summary:
  - Credit risk = risk of loss when a borrower doesn't pay. Definitions vary:
    broad (default + downgrade + spread-widening) vs narrow (pure non-payment
    loss). Usually a bank's single biggest risk.
  - Modelling splits into counterparty risk (creditworthiness of one entity)
    and portfolio risk (interaction/correlation across many exposures).
  - Counterparty methods: qualitative (ratings-agency style) and quantitative -
    parametric (logistic/GLM, discriminant analysis), non-parametric (KNN, SVM,
    decision trees, random forest), structural (Merton, KMV), and migration
    (rating-transition based). [Map to Modules 2 / 4 / 7.]
- Document summary:
  - Credit scoring = a data-driven (statistics + ML) estimate of how likely a
    customer is to default, expressed as a single score.
  - Lets lenders make fast, consistent decisions: accept/reject, credit limits,
    interest rates, loan terms.
  - Different scores at different lifecycle stages: application (new applicants),
    behavioral (existing customers), collections (likelihood a delinquent
    customer repays).

Coach review
- Confirmed understanding:
  - Obj 1: broad vs narrow credit risk; banks' largest risk.
  - Obj 2: scoring = data-driven default-likelihood estimate -> score -> decisions.
  - Obj 5: application vs behavioral (+ collections) scoring.
- Misunderstandings:

| ID            | Description | Status | Resolved |
  |---------------|-------------|--------|----------|
  | M-m1-intro-01 | Score vs decision: model outputs continuous score; yes/no comes from a cutoff. Form differs, not output type. | [RESOLVED] | 2026-07-03 |
  | M-m1-intro-02 | Direction fix: A1 (safest) -> LOW PD (~0.00-0.02, often <0.01), not 0.9-1.0. Higher PD = worse. | [RESOLVED] | 2026-07-03 |
  | M-m1-intro-03 | Default definition creates good/bad LABEL = training target (Phase A); calibrated score = PD (not "EDP"). | [RESOLVED] | 2026-07-03 |

- Notes: video taxonomy (structural / classifiers / migration / portfolio) is
  correct but belongs to Modules 2 / 4 / 7 and beyond — not tested at 1.1.


Night audit (2026-07-03) — scores: 2,2,3,2,3,3 /4

**Q1 (Basic — Understand) — 2/4 — NEEDS REVIEW (M-m1-intro-04)**
Q: Define credit risk in a sentence or two. Then explain the difference between
   the broad and narrow definitions.
- Gap: broad/narrow is about scope of EVENTS (default + downgrade +
  spread-widening vs non-payment only), not industries. Core one-line definition
  was fuzzy.
- Model answer: Credit risk = risk of economic loss when a borrower fails to
  make full and timely payments (defaults). Narrow = loss from non-payment only.
  Broad = adds losses from credit deterioration short of default (downgrade,
  spread-widening) that cut the exposure's value even before a missed payment.

**Q2 (Basic — Understand) — 2/4 — NEEDS REVIEW (M-m1-intro-05)**
Q: What is credit scoring, and what does a credit score actually represent?
- Gap: didn't state plainly what a score REPRESENTS; folded PD-calibration into
  the definition of scoring (they're separate steps).
- Model answer: Credit scoring = process of estimating how likely a customer is
  to default and expressing it as a score, via statistical/ML models on
  historical data. A score represents a data-driven estimate of creditworthiness
  — a rank-ordering of default risk. Calibrating it to a 0-1 PD is a later step.

**Q3 (Basic — Understand) — 3/4 — PASS**
Q: Name the two main credit score types across the customer lifecycle; say in
   one line what each is for and which customers it applies to.
- Model answer: Application score — new applicants; estimates default risk from
  application + bureau data to decide accept/reject and terms. Behavioral score —
  existing customers; estimates default risk from account behavior (repayment,
  delinquency, usage) to manage limits, over-limit handling, new products.

**Q4 (Medium — Analyze) — 2/4 — NEEDS REVIEW (M-m1-intro-06)**
Q: A model outputs 0.83. A colleague says "that's ~83% chance of default, reject
   them." Is he right? Explain what's going on, and what would need to be true
   for 0.83 to be read as a PD.
- Gap: direction flipped in example (weak grade C -> 0.1 PD should be HIGH);
  recession detour irrelevant; didn't state the "must be calibrated to 0-1 AND
  direction-correct" condition.
- Model answer: He's confusing a score with a PD. 0.83 is a raw score; its
  meaning depends on the scale/direction. If higher = safer, 0.83 likely means
  LOW risk — opposite of his read. For 0.83 to be a PD it must be a calibrated
  0-1 output oriented so the number IS the default probability. Score = ranking;
  PD = calibrated probability.

**Q5 (Medium — Apply) — 3/4 — PASS**
Q: Walk through the two-phase flow: (1) in training, where does the good/bad
   label come from and what role does the default definition play? (2) in
   scoring, a new customer arrives — what does the model output and what turns
   it into a PD?
- Model answer: Training — fix a default definition (e.g. 90+ DPD in a window);
  apply to historical customers to stamp good/bad; that flag is the target. The
  definition matters because it CREATES the label — change it, change what's
  predicted. Scoring — model outputs a continuous score (risk ranking);
  calibrate to 0-1 for PD; optionally bucket into grades.

**Q6 (Hard — Evaluate) — 3/4 — PASS**
Q: A manager proposes fixing "too many approved customers later default" by
   moving the default definition from 90 to 180 DPD, so fewer count as
   defaulters. Evaluate this. What happens to the good/bad labels — does it
   reduce real losses or just move numbers?
- Model answer: Cosmetic. 90 -> 180 DPD relabels history: former "bad"
  customers become "good" on the same population, so the measured default rate
  drops mechanically. Retrain and the model approves more people — including
  slow-paying, high-risk borrowers now hidden in the "good" class. Real cash
  losses are unchanged or worse; only the reported number improved. Renaming the
  event doesn't change borrower behavior.

Sign-off: NOT yet — resolve M-04/05/06 first.

#### 1.2 Retail vs corporate; application vs behavioral scoring {#m1-types}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

#### 1.3 Scoring approaches (statistical, expert, agency, shadow) {#m1-approaches}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

### Module 2 — Regulation: Basel & IFRS 9 / CECL {#m2}

#### 2.1 Regulatory vs economic capital; Basel I–IV overview {#m2-basel-overview}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

#### 2.2 Standardized vs IRB; IRB architecture; Merton & risk-weight functions {#m2-irb}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

#### 2.3 IFRS 9 ECL: 12-month vs lifetime, staging/SICR, PIT vs TTC; CECL; model lifecycle {#m2-ifrs9}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

### Module 3 — Data preprocessing {#m3}

#### 3.1 Data & variable types; denormalizing; sampling {#m3-data}
Priority: REC | Prior: SKIM | Status: [NOT STARTED]
Ref: (added when assigned)

#### 3.2 EDA & descriptive stats; missing values; outliers {#m3-eda}
Priority: REC | Prior: SKIM | Status: [NOT STARTED]
Ref: (added when assigned)

#### 3.3 Categorization/binning; WOE & IV; variable transformation {#m3-woe}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

### Module 4 — Classification techniques for PD {#m4}

#### 4.1 Linear vs logistic regression; why logistic for PD {#m4-logistic}
Priority: CORE | Prior: SKIM | Status: [NOT STARTED]
Ref: (added when assigned)

#### 4.2 Scorecards & nomograms {#m4-scorecard}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

#### 4.3 Decision trees; cumulative/ordinal logistic; multiclass trees {#m4-trees}
Priority: REC | Prior: SKIM | Status: [NOT STARTED]
Ref: (added when assigned)

### Module 5 — Model performance & validation {#m5}

#### 5.1 Validation setup: split sample, cross-validation, single sample {#m5-validation}
Priority: REC | Prior: SKIM | Status: [NOT STARTED]
Ref: (added when assigned)

#### 5.2 Confusion matrix & metrics; ROC & AUC {#m5-roc}
Priority: REC | Prior: SKIM | Status: [NOT STARTED]
Ref: (added when assigned)

#### 5.3 CAP curve & Accuracy Ratio (Gini), KS, lift, Mahalanobis, benchmarks {#m5-gini}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

#### 5.4 Multiclass: confusion matrix, multiclass AUC, notch difference graph {#m5-multiclass}
Priority: OPT | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

### Module 6 — Survival analysis (optional) {#m6}

#### 6.1 Survival basics: censoring, time-varying covariates, survival distributions {#m6-basics}
Priority: OPT | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

#### 6.2 Kaplan–Meier; Accelerated Failure Time; Cox proportional hazards {#m6-km-cox}
Priority: OPT | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

#### 6.3 Discrete survival (lifetime PD link); competing risks; mixture cure; evaluation {#m6-discrete}
Priority: OPT | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

### Module 7 — Default, ratings & PD calibration {#m7}

#### 7.1 Defining default; rating migration / transition matrices {#m7-default}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

#### 7.2 Rating philosophy (PIT vs TTC); rating mobility {#m7-philosophy}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

#### 7.3 PD calibration (anchor point / long-run average) {#m7-calibration}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

### Module 8 — Loss Given Default (LGD) {#m8}

#### 8.1 LGD concepts; ways to measure; downturn LGD (Basel) {#m8-concepts}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

#### 8.2 Building an LGD dataset (business cycle, cures, workout period, discounting, bounds, indirect costs, drivers) {#m8-dataset}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

#### 8.3 LGD modeling approaches (segmentation, trees, linear, beta, fractional logistic, cumulative logistic, two-stage, advanced) {#m8-models}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

#### 8.4 LGD performance, ratings & calibration; exposures in default {#m8-perf}
Priority: REC | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

### Module 9 — Exposure at Default (EAD) {#m9}

#### 9.1 Defining EAD; EAD per Basel; drawings post-default {#m9-concepts}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

#### 9.2 CCF; development sample; CCF bounds; EAD modeling; case study {#m9-ccf}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

### Module 10 — Expected Loss & ECL (capstone) {#m10}

#### 10.1 EL = PD × LGD × EAD; IFRS 9 ECL; PD/LGD/EAD correlation; mini end-to-end {#m10-el}
Priority: CORE | Prior: — | Status: [NOT STARTED]
Ref: (added when assigned)

---

## 6. Weekly audits {#weekly}

One interleaved cumulative quiz per week across that week's topics, plus any
resurface-queue items. (Added at each week's end.)

_Week 1 — pending._

---

## 7. Module audits {#moduleaudits}

An integrative audit when a module completes, connecting its topics. (Added on
module completion.)

_None yet._

---

## 8. Final audit {#final}

Comprehensive exam across all completed modules + a small end-to-end task, at
course end. (Added when we get there.)

_Not started._

---

## 9. Resurface queue {#resurface}

Anything scored <= 2, or any still-open misunderstanding. Stays here until it
scores >= 3 on two separate occasions.

| Item / gap ID | Topic | First seen | Re-test 1 | Re-test 2 | Cleared? |
|---------------|-------|-----------|-----------|-----------|----------|
| _(empty)_     |       |           |           |           |          |

---

## Appendix — EXAMPLE block (delete me)

A filled example so the pattern is clear. This is a demo, not a real lesson.

### X.X EXAMPLE — Expected Loss basics {#example-el}
Priority: CORE | Prior: — | Status: [MASTERED]

- Learn date: 2026-01-15
- Night-audit date: 2026-01-15
- Mastery: 3/4
- Prior-knowledge note: comfortable with probability; new to the EL decomposition.

Resources
- Video: [Expected Loss explained](https://example.com) — ~12 min — clean intro to EL = PD·LGD·EAD.
- Reading: [EL vs ECL short note](https://example.com) — one page on the IFRS 9 twist.
- Ref: EL decomposition + 12m vs lifetime ECL — see #example-el.

Learning objectives (coach-set)
- [x] State the EL formula and define each term with units.
- [x] Explain how IFRS 9 ECL differs from regulatory EL.
- [x] Compute EL for a simple loan.

My summary
- Video summary: EL is the average loss you expect on a loan. It's PD times LGD times EAD. PD is the chance of default over a horizon, LGD is the fraction not recovered, EAD is how much is owed at default.
- Document summary: IFRS 9 ECL is like EL but forward-looking and discounted, and it uses a 12-month horizon in Stage 1 but a lifetime horizon once credit risk increases significantly (Stage 2/3).

Coach review
- Confirmed understanding:
  - Correct EL formula and the meaning of each term.
  - Correct high-level EL-vs-ECL distinction (horizon + forward-looking).
- Misunderstandings:

  | ID              | Description | Status | Resolved |
  |-----------------|-------------|--------|----------|
  | M-example-el-01 | Didn't mention ECL is discounted to present value | [RESOLVED] | 2026-01-15 |

Remediation notes
- Re-read the note's discounting paragraph; ECL discounts expected cash shortfalls at the effective interest rate.

Night audit
- Q1 (Basic — Understand): "Write the EL formula and give the units of each term."
  - Answer: EL = PD × LGD × EAD; PD unitless (0–1), LGD unitless (0–1), EAD in currency.
  - Eval: 3/4 — Relational. [+] Formula and units correct. [~] Could note EL is per-horizon. [=] EL = PD·LGD·EAD; PD and LGD are fractions, EAD is money, so EL is money. Verdict: PASS.
- Q2 (Medium — Apply): "PD = 2%, LGD = 45%, EAD = €80,000. Compute EL."
  - Answer: 0.02 × 0.45 × 80000 = €720.
  - Eval: 4/4 — Extended abstract. [+] Correct (€720) and noted it's a 12-month figure if PD is 12-month. Verdict: PASS.

Residual gaps / review more
- Lifetime ECL mechanics (summing discounted losses over future periods) — revisit in Module 2.3.

Sign-off
- [x] Topic mastered — date: 2026-01-15
