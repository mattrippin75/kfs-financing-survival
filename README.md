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

## Files

- `Rippin_KFS_Survival_Analysis.ipynb`: analysis notebook (R kernel)
- `Rippin_Initial_Financing_Small_Business_Survival.pdf`: final paper
- `kaplan_meier_equity.png`, `kaplan_meier_debt.png`: Kaplan-Meier figures produced by the notebook
- `KFSmanual.pdf`: KFS documentation

## How to reproduce

1. Download the KFS logically imputed public-use microdata (Stata format) from the Kauffman Foundation: https://www.kauffman.org/entrepreneurship/research/data-resources/
2. Save `Public_Use_LI_Wide.dta` in the same folder as the notebook. The data file is not included in this repository.
3. Install R (4.x) and the required packages:

```r
install.packages(c("haven", "dplyr", "tidyr", "survival", "survminer",
                   "cmprsk", "broom", "ggplot2", "scales"))
```

4. Open the notebook in Jupyter with the R kernel (IRkernel) and run all cells. The notebook reads `Public_Use_LI_Wide.dta` and saves the two figures to the same folder.

## Data

Ewing Marion Kauffman Foundation. (2013). *Kauffman Firm Survey: Logically imputed public-use microdata, baseline through seventh follow-up* [Data set]. https://www.kauffman.org/entrepreneurship/research/data-resources/

The data are not redistributed here. Please follow the Kauffman Foundation's terms of use when downloading them.

## License

Code is released under the MIT License (see `LICENSE`). The paper text and figures are copyright Matthew Rippin; all rights reserved.
