# Data acquisition

The study uses public NHANES interview, examination and laboratory data. Obtain these from the [official CDC/NCHS portal](https://wwwn.cdc.gov/nchs/nhanes/). The main notebook contains the period-specific URLs and cohort-construction implementation.

| Period | Official raw transport filenames used by the main notebook |
| --- | --- |
| 2017–March 2020 | P_DEMO.xpt, P_ALB_CR.xpt, P_BIOPRO.xpt, P_CBC.xpt, P_BPXO.xpt |
| 2021–2023 | DEMO_L.xpt, ALB_CR_L.xpt, BIOPRO_L.xpt, CBC_L.xpt, BPXO_L.xpt |

Expected raw locations inside a generated run directory:

```text
data/raw/nhanes_2017_march2020/
data/raw/nhanes_2021_2023/
```

The notebook generates data/nhanes_2017_march2020_primary.csv and data/nhanes_2021_2023_primary.csv. The supplementary V5 implementation also handles the 2013–2014 and 2015–2016 cohorts. Review its period-specific acquisition and harmonization settings before running.

The [UCI CKD dataset](https://doi.org/10.24432/C5G020) is a separate encoding-consistency benchmark, not the main NHANES evaluation.

No raw XPT files, analytic CSVs, model artifacts, or participant-level prediction files are redistributed here. The exact archived raw-file checksums and analytic-cohort files remain to be deposited. Respect NHANES data-use conditions and do not attempt to identify survey participants.
