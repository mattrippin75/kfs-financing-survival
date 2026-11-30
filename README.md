# Initial Financing and Small-Business Survival

A survival analysis of how the source and amount of initial financing relate to permanent closure among U.S. businesses founded in 2004, using the Kauffman Firm Survey (KFS).

**Author:** Matthew Rippin, The University of Texas at Austin

## Research question

How are the source and amount of initial financing associated with the risk of permanent closure among businesses in the KFS cohort founded in 2004?

## Methods

- Descriptive summaries of closure by financing category
- Kaplan-Meier curves and log-rank tests
- Multivariable Cox proportional-hazards models (stratified on owner education after a Schoenfeld-residual check)
- Fine-Gray competing-risks models treating sale or merger as a competing event

All analyses are unweighted and describe the KFS analytic sample, not the full U.S. population of new businesses. Results are associations, not causal effects. See the paper's Limitations section.

## Repository contents

```
code/      Analysis notebook (R kernel)
data/      Place the KFS data file here (not included; see data/README.md)
figures/   Kaplan-Meier figures produced by the notebook
paper/     Final paper (PDF)
docs/      KFS documentation
```

## How to reproduce

1. Download the data as described in [`data/README.md`](data/README.md).
2. Install R (4.x) and the packages below.
3. Open `code/Rippin_KFS_Survival_Analysis.ipynb` in Jupyter (with the R kernel, IRkernel) or convert it to an R script, and run all cells. The notebook reads `../data/Public_Use_LI_Wide.dta` and writes figures to `../figures/`.

```r
install.packages(c("haven", "dplyr", "tidyr", "survival", "survminer",
                   "cmprsk", "broom", "ggplot2", "scales"))
```

## Data

Ewing Marion Kauffman Foundation. *Kauffman Firm Survey: Logically imputed public-use microdata, baseline through seventh follow-up* [Data set]. https://www.kauffman.org/entrepreneurship/research/data-resources/

The data are not redistributed here. Please follow the Kauffman Foundation's terms of use when downloading them.

## Paper

[`paper/Rippin_Initial_Financing_Small_Business_Survival.pdf`](paper/Rippin_Initial_Financing_Small_Business_Survival.pdf)

## License

Code is released under the MIT License (see `LICENSE`). The paper text and figures are copyright Matthew Rippin; all rights reserved.
