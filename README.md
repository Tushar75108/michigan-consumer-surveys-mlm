# Is it a good time to buy household durables?

**39%** of respondents who felt worse off than a year earlier said it was a bad time to buy a major household item. Among those who felt better off, **19.8%** said the same.

<img src="reports/figures/consumer-segments-1.png" width="600" alt="Share saying bad time to buy by change in household finances. Better off 19.8%, unchanged 25.9%, worse off 39.0%.">

*Based on 17,652 unweighted interviews with clear answers to both questions. The survey asks about buying conditions. It does not track purchases.*

## Explore the projects

| Project | Main finding | Report | Notebook |
| --- | --- | --- | --- |
| Consumer segments | K-Means found two broad groups. Three principal components explained 51.4% of the variation. | [Read](reports/consumer-segments.md) | [Open in Colab](https://colab.research.google.com/github/Tushar75108/michigan-consumer-surveys-mlm/blob/main/notebooks/consumer-segments.ipynb) |
| Buying attitudes | XGBoost had the highest cross-validation AUC of six models. Its test AUC was 0.662 and fell to 0.635 on later interviews. | [Read](reports/buying-attitudes.md) | [Open in Colab](https://colab.research.google.com/github/Tushar75108/michigan-consumer-surveys-mlm/blob/main/notebooks/buying-attitudes.ipynb) |

In Colab, choose **Runtime → Run all**. The first cell downloads the dataset. You can also [view the saved results](notebooks/) without running the code.

## Data

The University of Michigan Consumer Surveys dataset contains 326,940 interviews from January 1978 to January 2025. Four random samples yielded 19,557 distinct interviews.

[Download the dataset (38.9 MB)](https://github.com/Tushar75108/michigan-consumer-surveys-mlm/releases/download/v1.0/michigan-surveys.zip) · [Variable definitions and licence](DATA.md) · [Python requirements](requirements.txt)
