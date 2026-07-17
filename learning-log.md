# Credit Risk Modeling — Learning Log

A structured, mastery-based self-study record covering the BlueCourses "Basic
Credit Risk Modeling for Basel/IFRS 9" outline. Run by the process in `skill.md`.
Python-first; SAS skipped; R optional. Basic/working depth.

> **How to use:** each day, name a topic. The coach assigns a video + reading and
> sets objectives; you learn and summarize; the coach reviews and audits; and it
> all lands in that topic's block below. See `skill.md` for the full workflow.

> **Rendering:** cross-references use HTML `<a id="..."></a>` anchors so they work
> in VS Code preview and GitHub. For a PDF, run
> `pandoc learning-log.md -o learning-log.pdf --toc --pdf-engine=xelatex` — the
> `--toc` flag builds a linked table of contents automatically for the PDF.

---

<a id="toc"></a>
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
10. [Vocabulary (glossary)](#vocab)

---

<a id="template"></a>
## How to fill a topic block (template)

Copy this per topic when it starts. Delete the guidance in parentheses. Keep a
blank line before every list and table so checkboxes and tables render.

````
<a id="anchor-id"></a>
### N.M Topic name

Priority: CORE · Prior: — · Status: [NOT STARTED]

- Learn date:
- Night-audit date:
- Mastery: —/4
- Prior-knowledge note:

**Resources**

- Video: [title](url) — ~MM min — (why)
- Reading: [title](url) — (why)
- Ref: (one-line pointer/citation for later review)

**Learning objectives (coach-set)**

- [ ] objective 1
- [ ] objective 2
- [ ] objective 3

**My summary**

- Video summary: (my words)
- Document summary: (my words)

**Coach review**

- Confirmed understanding:
  - ...

Misunderstandings:

| ID          | Description | Status | Resolved |
|-------------|-------------|--------|----------|
| M-anchor-01 |             | [OPEN] |          |

**Night audit**

- Q1 (Basic — Understand): ...
  - Answer:
  - Eval: —/4 — <level>. [+] ... [~] ... [-] ... [=] ... Verdict: ...

**Residual gaps / review more**

- ...

**Sign-off**

- [ ] Topic mastered — date:
````

---

<a id="legend"></a>
## Legend

- **Topic status:** `[NOT STARTED]` / `[IN PROGRESS]` / `[MASTERED]`
- **Misunderstanding status:** `[OPEN]` / `[REVISITING]` / `[RESOLVED]`
- **Priority:** `CORE` (do it) · `REC` (recommended) · `OPT` (optional / later)
- **Prior:** `SKIM` (you likely know the mechanics — focus on the credit-risk angle) · `—` (new)
- **Mastery:** best / most-recent audit score for the topic, 0–4 (see `skill.md` §9)
- **Question bands:** Basic (remember/understand) · Medium (apply/analyze) · Hard (evaluate/create)

---

<a id="coursemap"></a>
## Course map & progress

Curated from the BlueCourses outline: small items grouped, big ones split, SAS
dropped. `CORE` is the recommended path to prioritize; tackle `OPT` later.

| #    | Lesson | Pri | Prior | Status | Mastery |
|------|--------|-----|-------|--------|---------|
| 0.1  | How this program works | CORE | — | [MASTERED] | n/a |
| 0.2  | Python setup & datasets | CORE | SKIM | [MASTERED] | n/a |
| 1.1  | What is credit risk & credit scoring | CORE | — | [MASTERED] | 3/4 |
| 1.2  | Retail vs corporate; application vs behavioral scoring | CORE | — | [IN PROGRESS] | —/4 |
| 1.3  | Scoring approaches (statistical, expert, agency, shadow) | CORE | — | [NOT STARTED] | —/4 |
| 2.1  | Regulatory vs economic capital; Basel I–IV overview | CORE | — | [NOT STARTED] | —/4 |
| 2.2  | Standardized vs IRB; IRB architecture; Merton & RWA | CORE | — | [NOT STARTED] | —/4 |
| 2.3  | IFRS 9 ECL: staging/SICR, PIT vs TTC; CECL; lifecycle | CORE | — | [NOT STARTED] | —/4 |
| 3.1  | Data & variable types; denormalizing; sampling | REC | SKIM | [NOT STARTED] | —/4 |
| 3.2  | EDA & descriptive stats; missing values; outliers | REC | SKIM | [NOT STARTED] | —/4 |
| 3.3  | Categorization/binning; WOE & IV; transformation | CORE | — | [NOT STARTED] | —/4 |
| 4.1  | Linear vs logistic regression; why logistic for PD | CORE | SKIM | [NOT STARTED] | —/4 |
| 4.2  | Scorecards & nomograms | CORE | — | [NOT STARTED] | —/4 |
| 4.3  | Decision trees; cumulative/ordinal logistic; multiclass trees | REC | SKIM | [NOT STARTED] | —/4 |
| 5.1  | Validation setup: split, cross-validation, single sample | REC | SKIM | [NOT STARTED] | —/4 |
| 5.2  | Confusion matrix & metrics; ROC & AUC | REC | SKIM | [NOT STARTED] | —/4 |
| 5.3  | CAP & Accuracy Ratio (Gini), KS, lift, Mahalanobis, benchmarks | CORE | — | [NOT STARTED] | —/4 |
| 5.4  | Multiclass: confusion matrix, AUC, notch difference | OPT | — | [NOT STARTED] | —/4 |
| 6.1  | Survival basics: censoring, time-varying covariates, distributions | OPT | — | [NOT STARTED] | —/4 |
| 6.2  | Kaplan–Meier; AFT; Cox proportional hazards | OPT | — | [NOT STARTED] | —/4 |
| 6.3  | Discrete survival (lifetime PD link); competing risks; mixture cure | OPT | — | [NOT STARTED] | —/4 |
| 7.1  | Defining default; rating migration / transition matrices | CORE | — | [NOT STARTED] | —/4 |
| 7.2  | Rating philosophy (PIT vs TTC); rating mobility | CORE | — | [NOT STARTED] | —/4 |
| 7.3  | PD calibration (anchor / long-run average) | CORE | — | [NOT STARTED] | —/4 |
| 8.1  | LGD concepts; measurement; downturn LGD (Basel) | CORE | — | [NOT STARTED] | —/4 |
| 8.2  | Building an LGD dataset (cures, workout, discounting, bounds) | CORE | — | [NOT STARTED] | —/4 |
| 8.3  | LGD modeling approaches (beta, two-stage, trees, etc.) | CORE | — | [NOT STARTED] | —/4 |
| 8.4  | LGD performance, ratings & calibration; exposures in default | REC | — | [NOT STARTED] | —/4 |
| 9.1  | Defining EAD; EAD per Basel; drawings post-default | CORE | — | [NOT STARTED] | —/4 |
| 9.2  | CCF; development sample; bounds; EAD modeling; case study | CORE | — | [NOT STARTED] | —/4 |
| 10.1 | Expected Loss & ECL; PD/LGD/EAD correlation; end-to-end | CORE | — | [NOT STARTED] | —/4 |

Rough pace: ~1 topic/day (double up easy ones). CORE-only path ≈ 6–8 weeks;
full outline incl. survival & advanced LGD ≈ 10–12 weeks.

---

<a id="shelf"></a>
## Starter resource shelf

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

<a id="m0"></a>
## Module 0 — Orientation & setup

<a id="m0-how"></a>
### 0.1 How this program works

Priority: CORE · Prior: — · Status: [MASTERED]

- Learn date: 2026-07-03
- Note: Orientation/procedural — no audit. Daily loop: assign → learn →
  summarize → review → resolve → night audit → document. Weekly + module + final
  audits; resurface queue for weak items.

<a id="m0-setup"></a>
### 0.2 Python setup & datasets

Priority: CORE · Prior: SKIM · Status: [MASTERED]

- Learn date: 2026-07-03
- Toolkit: pandas, numpy, scikit-learn, statsmodels; later: optbinning
  (WOE/IV/scorecards), lifelines (survival, M6).
- Primary dataset: German Credit (Statlog) — 1000 applicants, good/bad + 20
  features. Covers scoring/WOE/classification/performance/PD (M1, 3, 4, 5, 7).
  - UCI id 144 (fetch via ucimlrepo):
    https://archive.ics.uci.edu/ml/datasets/statlog+(german+credit+data)
  - Kaggle CSV: https://www.kaggle.com/datasets/uciml/german-credit
  - Licence: CC BY 4.0
- LGD (M8) & EAD (M9): German Credit has no loss/recovery data — add a
  recovery/exposure dataset when we reach those modules.
- Ref: setup complete — toolkit + German Credit chosen.

---

<a id="m1"></a>
## Module 1 — Credit scoring foundations

<a id="m1-intro"></a>
### 1.1 What is credit risk & credit scoring
 
Priority: CORE · Prior: — · Status: [MASTERED]
 
- Learn date: 2026-07-03
- Night-audit date: 2026-07-03
- Mastery: 3/4 — night audit 3/6 PASS (2,2,3,2,3,3); gaps M-04/05/06 cleared at warm-up 2026-07-04 (re-test 1 of 2)
- Prior-knowledge note: does expected-loss work at Ålandsbanken; PD/default not
  new. Focus objectives on formal definitions + score↔PD relationship + course
  vocabulary.
**Resources**
 
- Video: Credit risk modelling - an introduction
  (https://www.youtube.com/watch?v=NSfxb5hM3_g) — short series-opener overview.
- Reading: Altair - Introduction to Credit Scoring, Part One
  (https://altair.com/blog/articles/credit-scoring-series-part-one-introduction-to-credit-scoring)
  — defines scoring; application vs behavioral; scorecard/logistic idea.
- Optional: ListenData - A Complete Guide to Credit Risk Modelling
  (https://www.listendata.com/2019/08/credit-risk-modelling.html) — broader overview.
- Ref: intro to credit risk + credit scoring; score↔PD.
**Learning objectives (coach-set)**
 
- [x] Define credit risk; who bears it and why banks care.
- [x] Explain what credit scoring is and what a score represents.
- [x] Relate score to probability of default (higher score = lower PD).
- [x] Explain good/bad framing and why a default definition is needed.
- [x] Distinguish application vs behavioral scoring (high level).
**My summary**
 
- Video summary:
  - Credit risk = risk of loss when a borrower doesn't pay. Definitions vary:
    broad (default + downgrade + spread-widening) vs narrow (pure non-payment
    loss). Usually a bank's single biggest risk.
  - Modelling splits into counterparty risk (creditworthiness of one entity) and
    portfolio risk (interaction/correlation across many exposures).
  - Counterparty methods: qualitative (ratings-agency style) and quantitative —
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
**Coach review**
 
- Confirmed understanding:
  - Obj 1: broad vs narrow credit risk; banks' largest risk.
  - Obj 2: scoring = data-driven default-likelihood estimate → score → decisions.
  - Obj 5: application vs behavioral (+ collections) scoring.
Misunderstandings:
 
| ID            | Description | Status | Resolved |
|---------------|-------------|--------|----------|
| M-m1-intro-01 | Score vs decision: model outputs continuous score; yes/no comes from a cutoff. Form differs, not output type. | [RESOLVED] | 2026-07-03 |
| M-m1-intro-02 | Direction fix: A1 (safest) → LOW PD (~0.00–0.02, often <0.01), not 0.9–1.0. Higher PD = worse. | [RESOLVED] | 2026-07-03 |
| M-m1-intro-03 | Default definition creates good/bad LABEL = training target (Phase A); calibrated score = PD (not "EDP"). | [RESOLVED] | 2026-07-03 |
 
- Notes: video taxonomy (structural / classifiers / migration / portfolio) is
  correct but belongs to Modules 2 / 4 / 7 and beyond — not tested at 1.1.
**Night audit (2026-07-03) — scores: 2, 2, 3, 2, 3, 3 /4**
 
- **Q1 (Basic — Understand) — 2/4 — NEEDS REVIEW (M-m1-intro-04)**
  - Q: Define credit risk in a sentence or two. Then explain the difference
    between the broad and narrow definitions.
  - Gap: broad/narrow is about scope of EVENTS (default + downgrade +
    spread-widening vs non-payment only), not industries. Core one-line
    definition was fuzzy.
  - Model answer: Credit risk = risk of economic loss when a borrower fails to
    make full and timely payments (defaults). Narrow = loss from non-payment
    only. Broad = adds losses from credit deterioration short of default
    (downgrade, spread-widening) that cut the exposure's value even before a
    missed payment.
- **Q2 (Basic — Understand) — 2/4 — NEEDS REVIEW (M-m1-intro-05)**
  - Q: What is credit scoring, and what does a credit score actually represent?
  - Gap: didn't state plainly what a score REPRESENTS; folded PD-calibration into
    the definition of scoring (they're separate steps).
  - Model answer: Credit scoring = process of estimating how likely a customer is
    to default and expressing it as a score, via statistical/ML models on
    historical data. A score represents a data-driven estimate of creditworthiness
    — a rank-ordering of default risk. Calibrating it to a 0–1 PD is a later step.
- **Q3 (Basic — Understand) — 3/4 — PASS**
  - Q: Name the two main credit score types across the customer lifecycle; say in
    one line what each is for and which customers it applies to.
  - Model answer: Application score — new applicants; estimates default risk from
    application + bureau data to decide accept/reject and terms. Behavioral score
    — existing customers; estimates default risk from account behavior
    (repayment, delinquency, usage) to manage limits, over-limit handling, new
    products.
- **Q4 (Medium — Analyze) — 2/4 — NEEDS REVIEW (M-m1-intro-06)**
  - Q: A model outputs 0.83. A colleague says "that's ~83% chance of default,
    reject them." Is he right? Explain what's going on, and what would need to be
    true for 0.83 to be read as a PD.
  - Gap: direction flipped in example (weak grade C → 0.1 PD should be HIGH);
    recession detour irrelevant; didn't state the "must be calibrated to 0–1 AND
    direction-correct" condition.
  - Model answer: He's confusing a score with a PD. 0.83 is a raw score; its
    meaning depends on the scale/direction. If higher = safer, 0.83 likely means
    LOW risk — opposite of his read. For 0.83 to be a PD it must be a calibrated
    0–1 output oriented so the number IS the default probability. Score = ranking;
    PD = calibrated probability.
- **Q5 (Medium — Apply) — 3/4 — PASS**
  - Q: Walk through the two-phase flow: (1) in training, where does the good/bad
    label come from and what role does the default definition play? (2) in
    scoring, a new customer arrives — what does the model output and what turns it
    into a PD?
  - Model answer: Training — fix a default definition (e.g. 90+ DPD in a window);
    apply to historical customers to stamp good/bad; that flag is the target. The
    definition matters because it CREATES the label — change it, change what's
    predicted. Scoring — model outputs a continuous score (risk ranking);
    calibrate to 0–1 for PD; optionally bucket into grades.
- **Q6 (Hard — Evaluate) — 3/4 — PASS**
  - Q: A manager proposes fixing "too many approved customers later default" by
    moving the default definition from 90 to 180 DPD, so fewer count as
    defaulters. Evaluate this. What happens to the good/bad labels — does it
    reduce real losses or just move numbers?
  - Model answer: Cosmetic. 90 → 180 DPD relabels history: former "bad" customers
    become "good" on the same population, so the measured default rate drops
    mechanically. Retrain and the model approves more people — including
    slow-paying, high-risk borrowers now hidden in the "good" class. Real cash
    losses are unchanged or worse; only the reported number improved. Renaming the
    event doesn't change borrower behavior.
**Residual gaps / review more**
 
- M-m1-intro-04, -05, -06 → in the [resurface queue](#resurface). Re-test 1
  passed at the 2026-07-04 warm-up; one more clean pass (weekly review) clears
  them. They also get reinforced by reuse later (score↔PD in M7 calibration;
  default definition in M2).
**Sign-off**
 
- [x] Topic mastered — date: 2026-07-04
<a id="m1-types"></a>
### 1.2 Retail vs corporate; application vs behavioral scoring
 
Priority: CORE · Prior: — · Status: [MASTERED]
 
- Learn date: 2026-07-04
- Night-audit date: 2026-07-04
- Mastery: 3/4 — night audit 4/6 PASS (3,3,2,3,2,3); audit gaps M-03/M-04 cleared same-day 2026-07-04 (re-test 1 of 2)
- Prior-knowledge note: application vs behavioral already met in 1.1 (high
  level) — deepen only. Retail vs corporate is new and is today's focus. German
  Credit = retail dataset.
**Resources**
 
- Reading 1 (retail vs corporate): AnalystPrep - Credit Scoring & Retail Credit
  Risk Management
  (https://analystprep.com/study-notes/frm/credit-scoring-and-retail-credit-risk-management/)
  — read the retail-vs-corporate contrast; SKIP CAP/AR/pricing (M5+). Mirror:
  frm.midhafin.com/part-2/retail-credit-risk-management
- Reading 2 (application vs behavioral, deepen): ListenData - A Complete Guide to
  Credit Risk Modelling (https://www.listendata.com/2019/08/credit-risk-modelling.html)
  — reread only the app-vs-behavioral scorecard section; note observation vs
  performance window.
- Video: none assigned — no good basic free video for the retail/corporate split.
- Ref: retail vs corporate (portfolio vs name-by-name); app vs behavioral (data timing).
**Learning objectives (coach-set)**
 
- [x] Contrast retail vs corporate: borrower type, exposure size, # obligors, single-default impact.
- [x] Explain why retail = portfolio/segment scoring vs corporate = name-by-name (statements, ratings, structural).
- [x] Describe the data difference (standardized/abundant vs statements/judgment/ratings).
- [x] Sharpen application vs behavioral by data timing and use.
- [x] Say which segment German Credit represents, and why.
**My summary**
 
- Video summary: (n/a — no video today)
- Document summary:
  - Retail vs corporate: retail = many small, low-value loans, so any single
    default is bite-sized and won't threaten the bank; borrowers largely
    independent (low correlation); the portfolio default rate is reliably
    estimable; warning signals are easier to read. Corporate = few large
    exposures, so a single default can cause serious loss; exposures are
    concentrated and correlated; expected loss is harder to model and more
    volatile; warning signals are harder to see in advance.
  - Why portfolio vs name-by-name: retail = many similar customers -> statistical
    scoring, with PD/LGD/EAD estimated per segment/pool (good data, pattern
    recognition). Corporate = few large, unique names -> financial statements,
    expert judgment, external ratings, and structural models, assessed
    name-by-name.
  - Data difference: retail has abundant, standardized data across many customers
    -> strong statistical/ML models and pooling; it tolerates individual defaults,
    and data keeps growing during use so models can be retrained. Corporate is
    data-poor per name -> leans on financial statements, external ratings, and
    expert judgment.
  - Application vs behavioral: application = data captured at the point of
    application for a new customer -> model + calibration to PD -> accept/reject.
    Behavioral = ongoing monitoring of an existing customer (payment days, asset
    changes) -> decisions on limits and renewals.
  - German Credit = retail: each row is an individual consumer with standardized
    application attributes, unlike corporate (company financials).
**Coach review**
 
- Confirmed understanding:
  - Obj 1: retail = many small, uncorrelated exposures, single default harmless;
    corporate = few large, concentrated, correlated, one default can hurt. Good
    catch on retail's predictable portfolio default rate.
  - Obj 2: retail -> statistical scoring, PD/LGD/EAD per segment/pool; corporate
    -> statements/expert/external ratings, structural, name-by-name.
  - Obj 3: data difference correct (abundant/standardized -> automation vs
    sparse -> judgment); the "variance" framing was corrected — see M-m1-types-02.
  - Obj 4: application = point-of-application data, accept/reject; behavioral =
    ongoing account behavior, manage limits/renewals.
  - Obj 5: German Credit = retail (individual consumer applicants, standardized
    application features).
- Nuance (not a gap): application scorecards don't strictly need calibrated PDs
  (ranking is often enough to accept/reject); behavioral scorecards used for
  Basel capital do need calibrated PDs.
Misunderstandings:
 
| ID            | Description | Status | Resolved |
|---------------|-------------|--------|----------|
| M-m1-types-01 | Observation window = snapshot of features (predictors, X); performance window = the following period (e.g. 12mo) watched for default -> good/bad label (y). Both are observed history; the split is WHEN, not seen-vs-unseen. | [RESOLVED] | 2026-07-04 |
| M-m1-types-02 | Within-segment low feature variance is a valid proxy for homogeneity — but (a) it's a property of the SEGMENT, not the whole retail book ("retail = higher variance overall" is the error), and (b) pooling really needs similar default RISK + borrower independence, which feature-variance only approximates. | [RESOLVED] | 2026-07-04 |
 
**Night audit (2026-07-04) — scores: 3, 3, 2, 3, 2, 3 /4**
 
- **Q1 (Basic — Understand) — 3/4 — PASS**
  - Q: In your own words, give the four main ways retail credit differs from
    corporate credit.
  - Model answer: (1) volume/size — retail = many small exposures, corporate =
    few large; (2) impact of one default — retail negligible, corporate can
    threaten the bank; (3) correlation — retail borrowers largely independent,
    corporate concentrated and correlated (sector/region); (4) estimability —
    retail's pooled default rate stable and predictable, corporate's loss
    volatile and hard to model name-by-name.
- **Q2 (Basic — Understand) — 3/4 — PASS**
  - Q: Why is retail modeled by pool/segment while corporate is modeled
    name-by-name? Give the core reason.
  - Model answer: Retail borrowers within a segment are homogeneous (similar
    risk, roughly independent), so their pooled default rate is stable and one
    PD/LGD/EAD per pool is reliable. Corporate borrowers are heterogeneous — each
    unique — so no pooled average fits; each name is assessed on its own
    financials and rating.
- **Q3 (Basic — Understand) — 2/4 — NEEDS REVIEW (M-m1-types-03)**
  - Q: Retail relies on automated statistical/ML models; corporate leans on
    expert judgment. What is the data-driven reason?
  - Gap: named info-scarcity but missed the core reason (sample size / data
    volume); fused Q2's homogeneity into it.
  - Model answer: Retail generates a massive volume of standardized records
    (millions of similar customers), and statistical/ML models need large samples
    to learn stable patterns — so automation works. Corporate has few large,
    unique borrowers and rare defaults — too few data points to train reliably —
    so it relies on financial statements, external ratings, and expert judgment.
- **Q4 (Medium — Apply) — 3/4 — PASS**
  - Q: A bank builds an application scorecard with a 12-month performance window.
    It's January 2026. Can it use a customer who applied October 2025 as a
    training example with a known good/bad label? Why or why not?
  - Model answer: No. A 12-month performance window means watching each customer
    12 months after application to know default status. The October-2025
    applicant has only ~3 months of performance by January 2026, so no label
    exists yet. Train only on applicants whose full 12-month window has elapsed
    (applied on or before ~January 2025).
- **Q5 (Medium — Analyze) — 2/4 — NEEDS REVIEW (M-m1-types-04)**
  - Q: An application scorecard and a behavioral scorecard for the same product
    differ mainly in what data feeds them and what decision they drive. Lay out
    both, for both.
  - Gap: collapsed prediction into decision ("defaults or not" is the label, not
    the decision); application-vs-behavioral data contrast left vague.
  - Model answer: Application — DATA: application form + bureau/external data
    known at application (no account history); DECISION: accept/reject the
    applicant and terms (limit, rate). Behavioral — DATA: internal account
    behaviour of an existing customer (repayment, delinquency, utilisation) over
    recent months; DECISION: account management — adjust limits, over-limit
    handling, renew, cross-sell, prioritise collections.
- **Q6 (Hard — Evaluate) — 3/4 — PASS**
  - Q: A portfolio is modeled with one pooled PD per segment, an automated
    scorecard, refreshed frequently as new repayment data streams in. Retail or
    corporate? Justify with three distinct properties.
  - Model answer: Retail. (1) One pooled PD per segment works because retail
    borrowers within a segment are homogeneous; corporate is too heterogeneous to
    pool. (2) An automated scorecard fits retail's large, standardized dataset;
    corporate relies on expert judgment. (3) Frequent refresh from streaming
    repayment data is possible because retail produces a high volume of
    behavioural data continuously; corporate has few names and sparse events.
**Residual gaps / review more**
 
- M-m1-types-03, -04 → in the [resurface queue](#resurface). Re-test 1 passed
  same-day (2026-07-04); one more clean pass (next warm-up / weekly review)
  clears them. M-04 (prediction vs decision) is the recurring slip from 1.1 —
  worth watching in future audits.
**Sign-off**
 
- [x] Topic mastered — date: 2026-07-04

<a id="m1-approaches"></a>
### 1.3 Scoring approaches (statistical, expert, agency, shadow)
Priority: CORE · Prior: — · Status: [IN PROGRESS]
 
- Learn date: 2026-07-05
- Night-audit date:
- Mastery: —/4
- Prior-knowledge note: statistical/prediction approach already covered in
  1.1-1.2 — light. Focus on expert-based, agency rating, shadow rating. Key
  synthesis: approach choice follows from data availability (LDP angle).
**Resources**
 
- Video: Credit Rating Agencies Explained: Moody's, S&P & Fitch
  (https://www.youtube.com/watch?v=KdfPTXu5pOk) — agency-rating approach;
  investment vs speculative grade.
- Reading (primary): DataMiningApps - What is the shadow rating approach?
  (https://www.dataminingapps.com/2016/09/what-is-the-shadow-rating-approach-in-a-corporate-credit-risk-modeling-context/)
  — Baesens' group; predict the rating (not default); white-box; agency-independence.
- Optional: Wall Street Prep - Credit Rating
  (https://www.wallstreetprep.com/knowledge/credit-rating/) — agency ratings in text.
- Optional: Zanders - A comprehensive guide to Credit Rating Modelling
  (https://zandersgroup.com/en/insights/blog/a-comprehensive-guide-to-credit-rating-modelling/)
  — quantitative vs expert-judgment balance.
- Ref: four approaches; approach choice follows data availability; shadow = predict
  agency rating for LDPs.
**Learning objectives (coach-set)**
 
- [x] Name + one-line each of the four approaches (statistical, expert, agency, shadow).
- [x] Explain the expert-based approach and when it's used (little/no default data).
- [x] Explain the agency rating approach (Big Three; investment vs speculative grade).
- [x] Explain the shadow rating approach and why LDPs use it.
- [x] Tie together: approach choice follows from data availability (defaults vs ratings).
**My summary**
 
- Video summary:
  - Agency ratings: the Big Three (Moody's, S&P, Fitch) issue letter-grade
    opinions of creditworthiness; AAA/Aaa = safest, lowest risk. The scale splits
    into investment grade (at/above BBB-/Baa3, low distress risk) and speculative
    grade (below BBB- — "high-yield"/"junk", higher default risk, higher interest).
- Document summary:
  - Four ways to assign a creditworthiness assessment:
    - Statistical/prediction: build a data-driven model to predict default
      (the scoring from 1.1-1.2). Needs plenty of default data.
    - Expert-based: experts set the variables, weights, and rules from experience
      (quant + qual). Used when data is too thin to train a model (common in
      corporate).
    - Agency rating: use external ratings from a third party (S&P, Moody's, Fitch).
    - Shadow rating: the bank builds an internal model to predict the AGENCY
      RATING (not default), using obligor data + their existing ratings. Used for
      low-default portfolios (LDPs) — large corporates, banks, sovereigns — where
      defaults are too rare to model statistically but ratings are available.
      White-box side-benefit: shows how each characteristic drives the rating, so
      it can advise on improving a rating and makes the bank agency-independent
      over time.
  - Synthesis: the approach follows from data availability — plenty of defaults
    -> statistical; too few defaults but ratings available -> shadow; little of
    either -> expert (or use agency ratings directly).
**Coach review**
 
- Confirmed understanding:
  - Obj 1: four approaches named with correct one-line each.
  - Obj 2: expert-based = human judgment (quant + qual) when data is too thin;
    common in corporate.
  - Obj 3: agency ratings = third-party letter grades; investment vs speculative
    ("junk") divide at BBB-/Baa3 (added via M-02).
  - Obj 4: shadow-rating mechanics right (model obligor data + existing ratings);
    purpose corrected to "predict the rating for LDPs" (via M-01).
  - Obj 5: approach choice follows data availability.
- Micro-refinement (not a gap): shadow rating is for "too few defaults", not
  literally "no defaults" — defaults are so rare the statistical model can't learn.
Misunderstandings:
 
| ID                 | Description | Status | Resolved |
|--------------------|-------------|--------|----------|
| M-m1-approaches-01 | Shadow rating PURPOSE: a BANK tool for when there are too few defaults to fit a PD model (LDP = low-default portfolio); it predicts the AGENCY RATING instead of default. Not for helping companies raise scores; "advice on improving the rating" is a minor white-box side-benefit. | [RESOLVED] | 2026-07-05 |
| M-m1-approaches-02 | Agency scale: investment-grade vs speculative ("junk"/high-yield) divide, cutoff at BBB-/Baa3; AAA = safest. | [RESOLVED] | 2026-07-05 |
 
**Night audit**
 
- (pending — runs with the Module 1 close-out: resurface warm-up + 1.3 audit)
**Sign-off**
 
- [ ] Topic mastered — date:

---

<a id="m2"></a>
## Module 2 — Regulation: Basel & IFRS 9 / CECL

<a id="m2-basel-overview"></a>
### 2.1 Regulatory vs economic capital; Basel I–IV overview

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m2-irb"></a>
### 2.2 Standardized vs IRB; IRB architecture; Merton & risk-weight functions

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m2-ifrs9"></a>
### 2.3 IFRS 9 ECL: 12-month vs lifetime, staging/SICR, PIT vs TTC; CECL; model lifecycle

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

---

<a id="m3"></a>
## Module 3 — Data preprocessing

<a id="m3-data"></a>
### 3.1 Data & variable types; denormalizing; sampling

Priority: REC · Prior: SKIM · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m3-eda"></a>
### 3.2 EDA & descriptive stats; missing values; outliers

Priority: REC · Prior: SKIM · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m3-woe"></a>
### 3.3 Categorization/binning; WOE & IV; variable transformation

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

---

<a id="m4"></a>
## Module 4 — Classification techniques for PD

<a id="m4-logistic"></a>
### 4.1 Linear vs logistic regression; why logistic for PD

Priority: CORE · Prior: SKIM · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m4-scorecard"></a>
### 4.2 Scorecards & nomograms

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m4-trees"></a>
### 4.3 Decision trees; cumulative/ordinal logistic; multiclass trees

Priority: REC · Prior: SKIM · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

---

<a id="m5"></a>
## Module 5 — Model performance & validation

<a id="m5-validation"></a>
### 5.1 Validation setup: split sample, cross-validation, single sample

Priority: REC · Prior: SKIM · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m5-roc"></a>
### 5.2 Confusion matrix & metrics; ROC & AUC

Priority: REC · Prior: SKIM · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m5-gini"></a>
### 5.3 CAP curve & Accuracy Ratio (Gini), KS, lift, Mahalanobis, benchmarks

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m5-multiclass"></a>
### 5.4 Multiclass: confusion matrix, multiclass AUC, notch difference graph

Priority: OPT · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

---

<a id="m6"></a>
## Module 6 — Survival analysis (optional)

<a id="m6-basics"></a>
### 6.1 Survival basics: censoring, time-varying covariates, survival distributions

Priority: OPT · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m6-km-cox"></a>
### 6.2 Kaplan–Meier; Accelerated Failure Time; Cox proportional hazards

Priority: OPT · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m6-discrete"></a>
### 6.3 Discrete survival (lifetime PD link); competing risks; mixture cure; evaluation

Priority: OPT · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

---

<a id="m7"></a>
## Module 7 — Default, ratings & PD calibration

<a id="m7-default"></a>
### 7.1 Defining default; rating migration / transition matrices

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m7-philosophy"></a>
### 7.2 Rating philosophy (PIT vs TTC); rating mobility

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m7-calibration"></a>
### 7.3 PD calibration (anchor point / long-run average)

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

---

<a id="m8"></a>
## Module 8 — Loss Given Default (LGD)

<a id="m8-concepts"></a>
### 8.1 LGD concepts; ways to measure; downturn LGD (Basel)

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m8-dataset"></a>
### 8.2 Building an LGD dataset (business cycle, cures, workout period, discounting, bounds, indirect costs, drivers)

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m8-models"></a>
### 8.3 LGD modeling approaches (segmentation, trees, linear, beta, fractional logistic, cumulative logistic, two-stage, advanced)

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m8-perf"></a>
### 8.4 LGD performance, ratings & calibration; exposures in default

Priority: REC · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

---

<a id="m9"></a>
## Module 9 — Exposure at Default (EAD)

<a id="m9-concepts"></a>
### 9.1 Defining EAD; EAD per Basel; drawings post-default

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

<a id="m9-ccf"></a>
### 9.2 CCF; development sample; CCF bounds; EAD modeling; case study

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

---

<a id="m10"></a>
## Module 10 — Expected Loss & ECL (capstone)

<a id="m10-el"></a>
### 10.1 EL = PD × LGD × EAD; IFRS 9 ECL; PD/LGD/EAD correlation; mini end-to-end

Priority: CORE · Prior: — · Status: [NOT STARTED] · Mastery: —/4 · Ref: added when assigned

---

<a id="weekly"></a>
## Weekly audits

One interleaved cumulative quiz per week across that week's topics, plus any
resurface-queue items. (Added at each week's end.)

_Week 1 — pending._

---

<a id="moduleaudits"></a>
## Module audits

An integrative audit when a module completes, connecting its topics. (Added on
module completion.)

_None yet._

---

<a id="final"></a>
## Final audit

Comprehensive exam across all completed modules + a small end-to-end task, at
course end. (Added when we get there.)

_Not started._

---

<a id="resurface"></a>
## Resurface queue

Anything scored ≤ 2, or any still-open misunderstanding. Stays here until it
scores ≥ 3 on two separate occasions.

| Gap ID        | Topic | First seen | Re-test 1        | Re-test 2 | Cleared? |
|---------------|-------|-----------|------------------|-----------|----------|
| M-m1-intro-04 | 1.1   | 2026-07-03 | 2026-07-04: PASS | —         | 1 of 2   |
| M-m1-intro-05 | 1.1   | 2026-07-03 | 2026-07-04: PASS | —         | 1 of 2   |
| M-m1-intro-06 | 1.1   | 2026-07-03 | 2026-07-04: PASS | —         | 1 of 2   |

Gap descriptions:

- **M-m1-intro-04** — Crisp one-line credit-risk definition; broad/narrow = scope
  of EVENTS (default / downgrade / spread-widening), not industries.
- **M-m1-intro-05** — State plainly what a score REPRESENTS (creditworthiness /
  risk ranking); keep scoring and PD-calibration as distinct steps.
- **M-m1-intro-06** — For a value to be a PD it must be calibrated to 0–1 AND
  direction-correct; watch grade→PD direction under pressure; economic cycle is
  irrelevant to score-vs-PD.

---

<a id="vocab"></a>
## Vocabulary (glossary)

Everyday professional/banking English used along the way — not the core concepts
(those are taught in the lessons), but the surrounding vocabulary. Each entry:
plain-English meaning + Swedish. Grouped by the lesson where the word first
appeared.

> Swedish is best-effort, for orientation — confirm the exact term your bank
> uses. The risk acronyms are usually kept in English even at Swedish banks
> (long forms: PD = *sannolikhet för fallissemang*, LGD = *förlust vid
> fallissemang*, EAD = *exponering vid fallissemang*, EL = *förväntad förlust*,
> ECL = *förväntad kreditförlust*).

### Terms from 1.1

- **Borrower / lender** — the party who takes a loan / the party who provides it. — SV: *låntagare / långivare* (lender also *kreditgivare*)
- **Obligor** — the party legally bound to repay the debt (the borrower / counterparty). — SV: *gäldenär* (counterparty = *motpart*)
- **Default** (n.) — a borrower failing to meet debt obligations, defined operationally (e.g. 90+ days past due, or judged "unlikely to pay"). — SV: *fallissemang*
- **Exposure** — the amount of money at risk with a borrower. — SV: *exponering*
- **Creditworthiness** — how able and likely a borrower is to repay. — SV: *kreditvärdighet*
- **Collateral** — an asset pledged to back a loan; the lender can seize it if the borrower defaults. — SV: *säkerhet* (a pledge = *pant*)
- **Past due / days past due (DPD)** — a payment that is late; the count of days it is overdue. — SV: *förfallet / antal dagar förfallet*
- **Delinquency / delinquent** — being behind on required payments. — SV: *betalningsdröjsmål* (in arrears = *i dröjsmål*)
- **Cutoff (score) / threshold** — the score line where the decision flips from approve to decline. — SV: *tröskelvärde / gränsvärde* (cutoff score = *gränspoäng*)

### Terms from 1.2

- **Retail (banking)** — lending to individuals and small businesses; many small, similar loans. — SV: *privatkund(sverksamhet) / hushållsutlåning*
- **Corporate (banking)** — lending to companies; fewer, larger, more individual loans. — SV: *företagsutlåning*
- **Wholesale** — large-scale institutional / corporate lending (here ≈ corporate). — SV: *storkund / institutionell utlåning* (grossist = literal "wholesale trade")
- **Portfolio** — the whole set of loans/exposures a lender holds. — SV: *portfölj*
- **Homogeneous portfolio** — a pool of loans similar enough to behave alike statistically. — SV: *homogen portfölj*
- **Diversification** — spreading risk over many unrelated exposures so no single default hurts much. — SV: *diversifiering / riskspridning*
- **Revolving credit** — credit you can draw, repay, and redraw up to a limit (e.g. cards, overdraft). — SV: *revolverande kredit*
- **Overdraft** — drawing a current account below zero up to an agreed limit. — SV: *kontokredit / checkkredit* (going over = *övertrassering*)
- **Installment** — a scheduled partial repayment of a loan. — SV: *avbetalning* (repaying principal = *amortering*)
- **Mortgage** — a loan secured on property. — SV: *bolån / hypotekslån*
- **Credit bureau** — an agency supplying borrowers' credit history and scores (e.g. UC in Sweden). — SV: *kreditupplysningsföretag*
- **Secured / unsecured** — backed by collateral / not backed by any. — SV: *med säkerhet / utan säkerhet* (unsecured loan = *blancolån*)
- **Write-off** — removing an unrecoverable loan from the books as a loss. — SV: *avskrivning* (the loss itself = *kreditförlust*)
- **Provision / provisioning** — money set aside in advance for expected loan losses. — SV: *reservering / avsättning* (for credit losses = *kreditreservering*)
- **Recovery / recovery rate** — money collected back after a default / the fraction recovered. — SV: *återvinning / återvinningsgrad*
- **Risk-based pricing** — setting each borrower's interest rate to match their risk. — SV: *riskbaserad prissättning*
- **Arrears** — overdue amounts still owed. — SV: *restskuld / betalningsdröjsmål*
- **Syndicated loan** — a large loan funded jointly by several lenders sharing the risk. — SV: *syndikerat lån*
- **Concentration / concentration risk** — a large share of exposure tied to a few borrowers or one sector, so a single default (or sector shock) hurts a lot. — SV: *koncentration / koncentrationsrisk*
- **Financial statements** — a company's standard accounting reports (balance sheet, income statement, cash-flow) used to judge its health. — SV: *finansiella rapporter / bokslut*
- **External rating** — a creditworthiness grade from a rating agency (Moody's, S&P, Fitch). — SV: *extern rating / kreditbetyg* (rating agency = *kreditvärderingsinstitut*)
- **Credit limit** — the maximum a customer is allowed to borrow or draw. — SV: *kreditgräns / kreditlimit*
- **Pool / segment** — a group of similar exposures modeled together; retail PD/LGD/EAD are estimated per pool. — SV: *pool / segment* (segmenting = *segmentering*)
- **Observation vs performance window** — the point you take a customer's data from vs the future period you watch for default to set the good/bad label. — SV: *observationsfönster / utfallsfönster*
- **Homogeneity / homogeneous** — members of a group being similar to each other; a homogeneous pool defaults at similar rates, which is what lets you model it as one group. — SV: *homogenitet / homogen*
- **Heterogeneity / heterogeneous** — members of a group being dissimilar; heterogeneous borrowers (e.g. companies) can't share one pooled estimate and must be judged individually. — SV: *heterogenitet / heterogen*
- **Name-by-name** — assessing each borrower individually, one at a time ("name" = a single borrower/counterparty, esp. a company), as opposed to pooled/portfolio modeling. — SV: *namn för namn* / bedömning av varje motpart individuellt
- **Within-segment homogeneity** — members of a pool share similar *default risk* (well-approximated by low feature distance within the segment) and are roughly independent of each other; this is what makes one pooled PD/LGD/EAD valid. Distinct from the spread across the whole book. — SV: *homogenitet inom segment*

### Terms from 1.3

- **Credit rating** — a rating agency's letter-grade opinion of a borrower's creditworthiness (e.g. AAA … D). — SV: *kreditbetyg / rating* (rating agency = *kreditvärderingsinstitut*)
- **Low-default portfolio (LDP)** — a portfolio with very few defaults (large corporates, banks, sovereigns), so a statistical PD model can't be fit; you model the rating instead. — SV: *portfölj med få fallissemang* (LDP usually kept in English)
- **Investment grade** — the safer half of the rating scale, at/above BBB- (Baa3): low risk of distress. — SV: *investment grade* (kept in English; ~ *hög kreditvärdighet*)
- **Speculative grade / high-yield / junk** — the riskier half, below BBB-: higher default risk, higher interest. — SV: *high yield / spekulativ klass* (junk bonds = *skräpobligationer*)
- **Notch** — one step on the rating scale (e.g. A+ to A). — SV: *steg (på ratingskalan)*