# Household finances and buying attitudes

[View the notebook](../notebooks/consumer-segments.ipynb) · [Run in Colab](https://colab.research.google.com/github/Tushar75108/michigan-consumer-surveys-mlm/blob/main/notebooks/consumer-segments.ipynb)

Can household finances help an appliance retailer choose which offer to test?

## Survey sample

[Dataset and definitions](../DATA.md)

The 124.56 MB CSV contains 326,940 US interviews and 112 fields. This static extract covers January 1978 through January 2025. It combines monthly cross-sections with some follow-up interviews. The final year covers a single month.

| Sampling step | Records |
| --- | --- |
| Four independent draws of 5,001 | 20,004 |
| Distinct rows after removing overlaps | 19,557 |
| At least six of eleven inputs missing | 60 |
| Available for profiling | 19,497 |

### Who was more hesitant?

The share saying it was a bad time to buy nearly doubled between households that felt better off and those that felt worse off.

![Bad-time responses by change in household finances](figures/consumer-segments-1.png)

Bad-time share by change in finances, based on 17,652 clear responses with a reported change.

All estimates are unweighted. The survey records opinions. It cannot tell us whether someone went on to buy an appliance.

## How we prepared the responses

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

### How large was the gap?

The difference was 19.2 percentage points. The chi-square statistic was 587.0 with two degrees of freedom (p < .001). The result describes the sample. The survey spans economic cycles and includes some repeat respondents.

## Three ways to describe the outlook

Can a retailer distinguish concern about the economy from pressure on household budgets? We applied principal component analysis (PCA) to the standardised inputs and retained components with eigenvalues above one. Orthogonal varimax rotation helps show which questions belong together.

| Sample | Rows | Factors | Variance | Seconds |
| --- | --- | --- | --- | --- |
| A | 4,981 | 3 | 51.402% | 0.146 |
| B | 4,986 | 3 | 51.261% | 0.180 |
| C | 4,988 | 3 | 51.858% | 0.227 |
| D | 4,989 | 3 | 51.133% | 0.150 |
| Pooled | 19,497 | 3 | 51.394% | 0.311 |

### Which responses moved together?

| Component | Strong rotated loadings | Use in a retail test |
| --- | --- | --- |
| Economic outlook | BUS12 .74, BEXP .69, UNEMP .68, BUS5 .68 | Track concern about jobs and business conditions. |
| Age and household finances | AGE .74, RINC .65, PEXP .63, PAGO .53 | Ask whether budgets are keeping up with prices. Avoid treating age as a cause. |
| Rates and prices | RATEX .82, PX1 .53 | Test a fixed total price against a message about price changes. |

Age has the largest loading on the second component. Calling it financial stress alone would overlook the age pattern.

### Why retain all eleven questions for segmentation?

The first three eigenvalues were 3.20, 1.36 and 1.09. The fourth was 0.90. The retained components explain 51.4% of variation, so clustering on those scores alone would discard 48.6%.

## Two broad groups are enough for a first test

K-Means gave every interview a segment, ran fastest on the pooled data and achieved the strongest separation. The silhouette of 0.191 is modest. Treat the groups as broad tendencies rather than distinct customer types.

| Sample | Method | Groups | Cover | Sil. | DB | Sec. |
| --- | --- | --- | --- | --- | --- | --- |
| A | KMeans | 2 | 100.0% | 0.193 | 1.895 | 0.109 |
| B | DBSCAN | 2 | 54.8% | 0.039 | 1.317 | 1.302 |
| C | Spectral | 2 | 100.0% | 0.185 | 1.940 | 2.045 |
| D | KMeans | 2 | 100.0% | 0.194 | 1.908 | 0.044 |
| Pooled | KMeans | 2 | 100.0% | 0.191 | 1.898 | 0.195 |
| Pooled | Spectral | 2 | 100.0% | 0.183 | 1.939 | 2.026 |
| Pooled | DBSCAN | 5 | 66.2% | -0.048 | 2.036 | 5.207 |

Higher silhouette and lower Davies–Bouldin (DB) favour compact, separate groups. We sampled up to 1,800 assigned points for silhouette and subtracted the unassigned share to penalise poor coverage. Seconds cover the selected fit and assignment.

### What changed across methods?

The first and fourth runs both found two groups. The more cautious group was labelled 0 in one draw and 1 in the other. We matched them by their answers, not by the number.

Spectral clustering uses a graph to capture less regular boundaries. To limit memory we used 1,400 random landmarks, 20 neighbours and a seven-neighbour vote for the rest. The third draw returned two groups with bad-time shares of 36.3% and 16.3%. This is an approximation.

DBSCAN looks for dense neighbourhoods. We varied radius using distances to the twelfth point, including the point itself. At radius 1.439 it left 6,597 interviews unassigned. The negative silhouette on assigned points makes this a weak basis for a campaign.

Both fixed-count methods tested two to five groups. Peak Colab process memory was 505 MiB for K-Means, 517 MiB for spectral and 512 MiB for DBSCAN. These figures include the Python session and can vary between runs.

## Where buying attitudes differ

We kept DUR and the stated reasons for buying out of the clustering inputs. The comparison below asks whether independently formed groups also differed on that question.

![Bad-time share by K-Means segment](figures/consumer-segments-2.png)

Share saying “bad time” among clear opinions. The two groups contain 9,404 and 10,093 interviews respectively.

| K-Means profile | Confident | Under pressure |
| --- | --- | --- |
| Expected price change | 2.98% | 6.22% |
| Age, mean (SD) | 45.7 (17.4) | 50.5 (17.5) |
| Clear buying opinions | 8,668 | 9,028 |
| Mixed answers, all interviews | 3.5% | 4.9% |

Before capping, average expected price changes differed between groups (ANOVA F = 1,207.53), as did age (F = 366.87). Both p-values were below .001. Region showed weaker evidence of a difference (χ² = 7.275, p = .064) than buying opinion (χ² = 903.035, p < .001). Tests on clustering inputs are descriptive.

### What the other models add

Spectral clustering also separated a cautious group (10,719 interviews, 36.6% bad time) from an upbeat group (8,778, 17.1%). The three largest DBSCAN groups were financially stretched (1,515), expecting improvement (3,933) and steady (7,420).

The two smallest groups combined personal pessimism with economic optimism (19) or personal optimism with a poor near-term outlook (13). They suggest interview questions, but the numbers are too small for separate offers.

### Recommendation

Test an all-in price message among households under pressure and a product comparison among the more confident. Randomise each message against the same standard offer within each group. Track incremental contribution per visitor and returns before expanding.

## Reproducibility

Samples A–D are four random draws from the same survey. The pooled analysis counts each source row once. Times and memory reflect one Colab run. OpenAI Codex assisted with code, analysis, drafting and verification.
