# Michigan Consumer Surveys

[Download the ZIP](https://github.com/Tushar75108/michigan-consumer-surveys-mlm/releases/download/v1.0/michigan-surveys.zip) (38.9 MB) · [Original Kaggle listing](https://www.kaggle.com/datasets/jamesbailey0/michigan-consumer-surveys-microdata-1978-2025)

The archive contains 326,940 interviews and 112 fields from January 1978 to January 2025. The CSV and Stata files describe the same interviews. The notebooks read the CSV and use definitions from the Stata labels.

## Variables used

The source CSV contains numeric survey codes and space-filled blanks. Labels come from MichiganMicrodata.dta. The extract ends in January 2025. Survey weights were not used. The pooled distribution gives more influence to months with more records.

- PAGO and PEXP compare current finances with a year ago and expectations for next year. BAGO and BEXP do the same for economic conditions. Codes 1, 3, 5 mean better, same and worse.
- RINC compares income growth with prices over the next one to two years. Codes 1, 3, 5 indicate faster, equal or slower growth.
- BUS12 and BUS5 refer to overall economic conditions in the next year and five years. Code 1 is good and 5 is bad, with intermediate answers allowed.
- UNEMP and RATEX describe unemployment and interest rates next year. Source codes 1, 3, 5 indicate rising, stable or falling. Analysis uses 6 minus the source code.
- AGE is a ratio measure in years. PX1 is a signed one-year price expectation in percentage points. Its coefficient of variation needs caution because the mean can approach zero. Exclude -97, 96, 98 and 99 from PX1. Values outside the stated attitude codes are missing.
- DUR is the ordered opinion on the timing of durable purchases. Good 1, mixed 3, bad 5, unknown 8 and unavailable 9. REGION is nominal, with West 1, North Central 2, Northeast 3 and South 4.
- YYYYMM is an interview month. ID is an interview key within month. IDPREV and DATEPR point to prior interviews where available. Some repeats may lack link information.
- The classification inputs also include GAP (PEXP minus PAGO) and SQUEEZE (both income lag and worse current finances). All six classifiers get the same inputs.

## Run locally

Use a fresh Python 3.14 environment. From the repository root, install the tested dependencies with `python -m pip install -r requirements.txt`. Open either notebook in a Jupyter editor using that environment and run the cells in order.

The first run downloads `michigan-surveys.zip` if it is absent from the working directory and its parent. Keep the archive compressed. The notebooks save detailed CSV tables in the working directory. The shared data checks produce the same category counts in both projects.

## Attribution

University of Michigan Consumer Surveys, distributed by jamesbailey0 on Kaggle. The archive is unchanged and available for noncommercial use under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

SHA-256 `516c6e445fe90d06f7dd3065eac79230ed24482a929d74932eb627883a0786a5`
