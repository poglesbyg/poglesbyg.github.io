---
layout: post
title: "Your model transferred. Your alerts didn't."
date: 2026-08-28
categories: [machine-learning, evaluation]
tags: [clinical-ml, sepsis, distribution-shift, calibration, physionet]
description: "A sepsis model crossed from medical ICU to surgical ICU with its AUROC almost intact, while its clinical utility at the same alert threshold fell from 0.469 to 0.088. Discrimination and the operating point can fail independently, and AUROC is insensitive to the second."
---

*Corrected December 22, 2026. The first version of this post said the model "lost 91%
of its clinical value." That number came from an earlier run, and the wording was wrong
for this metric. The [corrections](#corrections) are listed at the end.*

I trained a sepsis early-warning model on medical ICU admissions and tested it on
surgical ICU admissions in the same hospital. Discrimination barely moved: AUROC
0.805 at home, 0.781 across the boundary. The difference is 0.024, with a 95% interval
from −0.013 to 0.063, so this experiment does not establish that ranking got worse.

Clinical utility at the same alert threshold fell from 0.469 to 0.088.

| | admissions | septic | AUROC (95% CI) | utility at the frozen threshold |
|---|---|---|---|---|
| MICU, held out | 1,137 | 10.8% | 0.805 (0.779–0.835) | 0.469 |
| SICU | 4,650 | 4.0% | 0.781 (0.748–0.818) | **0.088** (−0.059 to 0.188) |

Both columns are true at the same time, and only one of them would have appeared in
a paper.

## What the second column measures

"Utility" here is the PhysioNet/CinC 2019 clinical utility score, which is worth
explaining because it is the whole point. It is time-dependent and asymmetric: a
false alarm costs a little, a missed septic hour costs a lot, and a correct alert is
worth the most about six hours before onset. It is normalised so 1.0 is the best
achievable alerting policy and 0.0 is never alerting at all.

The interval on the SICU number includes zero, so at this threshold the model is not
distinguishable from *never alerting at all*.

The score has a limit. Its denominator is specific to each cohort and computed from the
outcomes, so part of the drop is the metric responding to a lower septic rate. It is
not a measure of deployable benefit that can be compared across prevalences, which is
why a percentage loss is the wrong way to describe it.

## Why it happens, and what the fix costs

The septic rate is 10.8% in the MICU and 4.0% in the SICU, and the model behaves almost
identically in both. Mean predicted risk is 0.342 in the MICU and 0.335 in the SICU. It
alerts on 76% of MICU admissions and 75% of SICU admissions. The same alerting costs
the same and catches far less where sepsis is rarer.

Choosing a new threshold on one half of the SICU and scoring it on the other half takes
utility from 0.088 to **0.408**. That needs no retraining, but it is not free: utility
is optimised against outcomes, so it takes the new unit's own labelled sepsis cases.

That is the entire finding. The model's behaviour crossed the boundary. The operating
point did not.

Alarm burden can also differ by unit. The project's main model is a separate one,
trained on all units at hospital A. Scoring it on the held-out test split and breaking
it out by unit: **60% of non-septic MICU admissions raise at
least one alert, against 12% of non-septic SICU admissions, at the same threshold.**
Two units, one threshold, two completely different experiences of the same system.

## Now the other boundary, which fails the opposite way

The same project has an external hospital — a different health system, held back
from everything: fitting, tuning, calibration, threshold selection. Transferring
there costs 0.130 utility (95% CI 0.066–0.182).

Same diagnostic, opposite answer:

- **Re-picking the threshold on the new hospital buys back about 5% of the gap.**
  Hospital A's threshold was already very nearly the right threshold for hospital B.
- I reweighted hospital B's admissions to match hospital A's baseline case mix — a
  trimmed propensity density ratio over 17 admission-level covariates, which cut mean
  covariate imbalance from 0.220 to 0.075 |SMD| while retaining an effective 53% of
  20,000 admissions. That explains **+0.017 of the 0.130 gap, with a confidence
  interval straddling zero.** Using only covariates fixed at admission, it explains
  +0.006.

Neither comfortable explanation survives. Not "different patients." Not "stale
operating point." Across hospitals, the scores themselves got worse.

Put the two boundaries side by side:

| | discrimination | operating point |
|---|---|---|
| MICU → SICU | no loss established | fails |
| Hospital A → B | degrades | fine |

These are two separately trained models on two cohorts, so they are two observations,
not an identified pair of failure modes.

**A single "external AUROC" column would have shown neither.** It is the wrong
summary statistic for the question people actually ask, which is not "does it rank"
but "does it still work."

## A mechanism for the hospital gap, tested

Why would the scores themselves degrade between health systems? The same repository
has an ablation that suggests an uncomfortable answer.

Of 345 features, 109 contain no measured value whatsoever — only which channel was
sampled, how recently, and how often. No physiology at all. On that subset alone the
model reaches **AUROC 0.794, which is 97% of what the full matrix achieves.**

The model is substantially reading what the care team chose to measure. Ordering a
lactate is an act of suspicion, and suspicion is predictive. That works beautifully
until you move somewhere with different charting habits, which is exactly what a
different health system is.

That explanation fits the numbers, so I tested it: two models on hospital A, identical
except that one never sees those 109 features, both scored at both hospitals.

| | AUROC, hospital A | AUROC, hospital B | transfer gap |
|---|---|---|---|
| everything (345 features) | 0.823 | 0.787 | 0.036 |
| no ordering behaviour (236) | 0.817 | 0.792 | 0.025 |

Withholding ordering behaviour shrinks the gap by 0.011 (95% CI 0.0004 to 0.021). The
interval sits right against zero, so the direction is established and the size is not.

I do not think this is a flaw peculiar to my model. Every clinical time-series model
trained on real charting data has this exposure. Most do not measure it.

## Three things worth doing

1. **Report discrimination and the operating point separately.** They can
   fail independently, and AUROC is insensitive to the second.
2. **Re-pick the threshold at every site, unit, and population you deploy into.** Budget
   for the local labelled outcomes it requires.
3. **Publish the alarm burden by subgroup.** "60% versus 12% of non-septic
   admissions" is a fact about whether anyone will keep the system switched on. It
   never appears in a results table, and it is the number that decides adoption.

## How the numbers were produced

Every one of them is generated by the pipeline, not transcribed, and pinned by a
regression check that fails if a published value moves without its baseline moving
too.

- **Splits are by admission, never by ICU hour.** Splitting hours at random instead
  inflates AUROC by +0.0275 and clinical utility by +0.0796 on this cohort. I know
  that because the repository commits the mistake deliberately and measures it.
- **Every feature at hour *t* depends only on hours ≤ *t*,** enforced by rebuilding
  features on truncated stays and requiring bit-identical rows.
- **Confidence intervals resample whole admissions,** not hours. Forty correlated
  rows from one stay are not forty observations.
- **The transfer direction was fixed before the numbers existed** (train MICU, test
  SICU), so the better-looking direction could not be chosen afterwards. Admissions
  with no recorded unit are reported as a third bucket rather than dropped — in this
  cohort they are the largest group of the three.
- **The reweighting asserts that it worked** before publishing: balance must improve,
  propensity AUC must stay below 0.99, effective sample size above 5%.

## What this is not

One retrospective cohort, PhysioNet/CinC 2019. No prospective validation: no patient
outcome has ever been affected by this model, so nothing here says what happens when
clinicians can see it. The labels are Sepsis-3 clinical suspicion shifted six hours
earlier, not biology — the model learns to anticipate when a care team will act. The
dataset carries no calendar time, so temporal validation is not buildable on it, and
no race, ethnicity, insurance status or language, so the disparities most often asked
about cannot be assessed at all.

The two-boundary result is a finding about this cohort. Whether it generalises is
exactly the kind of claim this post is arguing against making from one number.

## Corrections

December 22, 2026. The first version of this post had these errors:

- It reported utility falling from 0.458 to 0.042 and called that a 91% loss of clinical
  value. The current held-out figures are 0.469 and 0.088, and a percentage loss
  overstates what this metric can show.
- It reported recovery to 0.299 from a threshold chosen and scored on the same SICU
  admissions. The threshold is now chosen on one half and scored on the other, which
  gives 0.408.
- It said re-picking the threshold needs no new labels. It needs the new unit's own
  labelled outcomes.
- It treated overlapping confidence intervals as evidence that AUROC was unchanged. The
  interval on the difference is now reported instead.
- It said the threshold fires far too often in the SICU. The model alerts at almost the
  same rate in both units. What changes is how many of those patients are septic.
- It offered ordering behaviour as an explanation for the hospital gap without testing
  it. The test is now included.

---

Code, data pipeline, the experiments that produced these numbers, and a model card
are on [GitHub](https://github.com/poglesbyg/sepsis-early-warning). The
[full report](https://poglesbyg.github.io/sepsis-early-warning/) includes an
interactive replay of individual admissions hour by hour.
