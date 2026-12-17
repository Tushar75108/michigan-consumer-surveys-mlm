# Is it a good time to buy household durables?

[View the notebook](../notebooks/buying-attitudes.ipynb) · [Run in Colab](https://colab.research.google.com/github/Tushar75108/michigan-consumer-surveys-mlm/blob/main/notebooks/buying-attitudes.ipynb)

How often can a retailer identify reluctance without asking the buying question directly?

## Survey sample

[Dataset and definitions](../DATA.md)

The 124.56 MB CSV contains 326,940 US interviews and 112 fields. This static extract covers January 1978 through January 2025. It combines monthly cross-sections with some follow-up interviews. The final year covers a single month.

| Sampling step | Records |
| --- | --- |
| Four independent draws of 5,001 | 20,004 |
| Distinct rows after removing overlaps | 19,557 |
| At least six of eleven inputs missing | 60 |
| Available for profiling | 19,497 |

### Which answers count as reluctance?

We used a bad time to buy as the positive class. Treating a mixed answer as a rejection would change the question.

![Distribution of survey answers](figures/buying-attitudes-1.png)

DUR response counts across the 19,557 distinct draws before screening.

All estimates are unweighted. The survey records opinions. It cannot tell us whether someone went on to buy an appliance.

## Which answers can we use for prediction?

We used the numeric codes in the companion Stata file to distinguish unfavourable answers from missing responses. None of the selected inputs required text encoding.

| Survey fields | Meaning and treatment |
| --- | --- |
| PAGO, PEXP, RINC | Finances now versus last year, expected finances and whether income will keep up with prices. |
| BAGO, BEXP | Economic conditions compared with last year and expected next year. |
| BUS12, BUS5 | One-year and five-year business outlook. These allow intermediate responses. |
| UNEMP, RATEX | Unemployment and interest rate expectations. Reversed so higher codes indicate rising pressure. |
| PX1, AGE | Expected annual price change in percentage points and age in years. Age is top-coded at 97. |
| DUR, REGION | Buying attitude and region. Region is a nominal diagnostic field. DUR stays outside the inputs. |

### Missing values and extreme observations

The eleven inputs are nine ordered responses and two numeric measures. Price expectations had 1,797 missing or unusable answers (9.2%), followed by the one-year outlook at 1,783 (9.1%). No input reached the 50% exclusion threshold.

We filled missing ordered responses with the mode and numeric gaps with the median. We capped age and expected price change at the 5th and 95th percentiles before standardising. This limits extreme distances but compresses genuine differences at both ends.

### Two additional signals

We compared expected finances with the past year and flagged households that both felt worse off and expected income to lag prices. Each training fold learned its own replacement values and caps.

We excluded interview dates, IDs, sentiment indexes and reasons given for the DUR answer. The latter could reveal the answer itself.

## Identifying a bad time to buy

The model estimates the chance of a bad-time response. Where the direct answer is available, asking the question is simpler.

| From interviews to model inputs | Count |
| --- | --- |
| Eligible interviews | 19,497 |
| Mixed, unknown or unavailable opinion | 1,801 |
| Clear good or bad opinion | 17,696 |
| Linked later interviews removed | 339 |
| Training interviews | 13,885 |
| Untouched test interviews | 3,472 |

The positive class is “bad time” (5), compared with “good time” (1). We excluded mixed views instead of labelling them as reluctance. We matched prior dates and IDs against the eligible sample. Missing identifiers can leave some repeat interviews undetected.

### Selection before opening the test results

An 80/20 stratified split kept the minority share stable. Each algorithm tried two settings using the same three stratified training folds. Each fold learned its own imputation values, caps and scales. We ranked models by average validation ROC AUC.

For each model we chose the score cutoff that maximised F1 on out-of-fold training predictions. This balances precision and recall for the smaller class. We kept test responses out of both choices.

## How the six models compared

XGBoost ranked first in cross-validation. Its test AUC of 0.662 means it ranks a randomly chosen reluctant respondent above a favourable one about 66 times in 100. The small gap to random forest does not establish superiority.

| Model | CV | AUC | Acc. | Prec. | Recall | Spec. | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LR | 0.685 | 0.656 | 0.590 | 0.366 | 0.661 | 0.562 | 0.471 |
| SVM | 0.685 | 0.656 | 0.577 | 0.362 | 0.691 | 0.534 | 0.475 |
| DT | 0.669 | 0.641 | 0.581 | 0.360 | 0.661 | 0.550 | 0.466 |
| KNN | 0.680 | 0.648 | 0.595 | 0.367 | 0.640 | 0.578 | 0.467 |
| RF | 0.687 | 0.661 | 0.598 | 0.374 | 0.669 | 0.571 | 0.479 |
| XGB | 0.689 | 0.662 | 0.573 | 0.362 | 0.710 | 0.521 | 0.479 |

CV shows average training-fold AUC. Other columns use the test set. Specificity is the share of favourable respondents correctly left unflagged.

### Results by sample

| Sample | Pair | CV AUC | Test AUC | Test F1 |
| --- | --- | --- | --- | --- |
| A | LR / SVM | 0.677 / 0.676 | 0.675 / 0.674 | 0.487 / 0.497 |
| B | DT / KNN | 0.680 / 0.674 | 0.647 / 0.656 | 0.464 / 0.466 |
| C | RF / XGB | 0.685 / 0.683 | 0.649 / 0.650 | 0.447 / 0.441 |
| D | LR / SVM | 0.683 / 0.682 | 0.676 / 0.676 | 0.491 / 0.495 |

Both draws gave similar results for the two linear models. The tree led KNN on validation AUC but trailed it on the second test sample. Only the pooled rows compare all six models on the same interviews.

### Sample C and its 900 test interviews

Random forest identified 145 reluctant respondents and flagged 263 favourable ones. XGBoost identified 123 and flagged 194 favourable ones. The extra 22 detections from the forest came with 69 additional false alarms. The pooled trade-off runs in the opposite direction.

## Which signals are worth asking about?

We shuffled one raw input at a time and recomputed its derived features. The drop in AUC measures how much the fitted model relied on that input. A separate one-split tree on training observations provides an interpretable dividing line.

| Model | Signal | AUC loss | Split | Cutoff | Sec. | MiB |
| --- | --- | --- | --- | --- | --- | --- |
| LR | PAGO | 0.035 | 4.0 | 0.267 | 0.775 | 521 |
| SVM | PAGO | 0.035 | 4.0 | -0.461 | 0.989 | 525 |
| DT | BUS12 | 0.051 | 2.5 | 0.240 | 0.974 | 525 |
| KNN | PAGO | 0.026 | 4.0 | 0.268 | 4.507 | 525 |
| RF | PAGO | 0.034 | 4.0 | 0.271 | 7.319 | 525 |
| XGB | PAGO | 0.035 | 4.0 | 0.246 | 1.466 | 525 |

Split refers to the survey code. Cutoff refers to the model score. SVM uses a signed distance. Seconds include model search, refitting and cutoff selection. MiB measures the whole process at peak, so differences include the session state.

### Read the codes before interpreting the threshold

In training, 39.3% of respondents with PAGO above 4 (worse off) reported a bad time, compared with 22.2% of other valid responses. For BUS12, the share was 37.7% above 2.5 and 16.8% at or below it.

These one-variable splits summarise the training sample. Each importance estimate uses three shuffles on up to 900 test cases. Times and peak process memory come from the saved Colab run and may vary on another machine.

### When would a simpler model be enough?

Logistic regression scored 0.656 test AUC and is easy to explain. Linear SVM produced a similar ranking. KNN required 71 neighbours and took longer than the tree. The shallow tree was easiest to inspect but ranked lowest on test AUC.

The forest averages 90 trees. XGBoost fits 85 shallow trees in sequence. Mean validation AUC was 0.687 for the forest and 0.689 for XGBoost. This small gap falls within the fold variation of both models.

## A message test before a discount

At a cutoff of 0.246, XGBoost identified 682 of 961 reluctant respondents. It also flagged 1,203 favourable respondents. Giving a discount to everyone flagged could sacrifice margin on many purchases that would have happened anyway.

| Actual opinion | Flagged | Unflagged | Total |
| --- | --- | --- | --- |
| Bad time | 682 | 279 | 961 |
| Good time | 1,203 | 1,308 | 2,511 |
| Total | 1,885 | 1,587 | 3,472 |

![Reluctance in all and flagged interviews](figures/buying-attitudes-2.png)

Share expressing reluctance. Flagging raises concentration by 8.5 percentage points.

Always predicting good would score 72.3% accuracy and find no reluctant respondents. XGBoost scores 57.3% accuracy at the chosen cutoff. Relative to the forest it finds 39 extra reluctant respondents and generates 125 more false alarms.

### A break-even calculation for a retailer

Assume 1,000 messages cost \$0.20 each and an incremental order contributes \$40 after variable costs. Five additional orders cover \$200. Three would produce a loss of \$80 (−40% ROI), while eight would generate \$120 net (60% ROI). These are scenarios, not observed gains.

Randomise flagged visitors between a total-price message and the usual message. Keep prices identical. Compare contribution after contact costs and returns. Include a smaller unflagged test to check whether the score adds value over broad outreach.

## Does the result hold in later years?

The share saying it was a bad time to buy more than doubled between the two periods. A random split mixes economic conditions from both periods and masks that shift.

![Bad-time responses before and after 2020](figures/buying-attitudes-3.png)

Bad-time share among clear responses. The earlier period contains 15,068 interviews and the later period 2,265.

### A check on the timing of the split

We trained XGBoost again using only interviews before 2020. AUC was 0.635 on later responses, compared with 0.662 on the random test. The sample changes slightly because we removed linked interviews before filtering opinions in this check.

This is a retrospective comparison. The pooled analysis informed the model settings. The later period is therefore not an independent prospective trial, and the difference in AUC should be treated as indicative.

### What happens to people with mixed views?

Adding a mixed category gave 15,785 earlier interviews and 2,352 later ones. The three-class model had a macro one-versus-rest AUC of 0.594. Selecting the highest score missed all 87 mixed opinions and identified only about 3% of the later bad-time responses.

The three-class model used a different decision rule from the binary model. Their recalls cannot be compared directly. Mixed views should remain visible in research summaries. A short follow-up question is preferable to automatically assigning them to one side.

### Decision for the retailer

Keep the score in research use. Run a fresh survey before the campaign, compare the new response mix with the training period and recheck precision at the proposed cutoff. If it performs poorly, use a direct question and test messages without targeting.

## Reproducibility

Samples A–D are four random draws from the same survey. The pooled analysis counts each source row once. Times and memory reflect one Colab run. OpenAI Codex assisted with code, analysis, drafting and verification.
