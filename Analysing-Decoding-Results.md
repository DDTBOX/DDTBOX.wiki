
## Overview of analyses in DDTBOX


_Note: Restructure to accommodate t tests and tests based on the minimum statistic_


## Plotting and interpreting the decoding results

*This section shows examples of individual- and group-level results, along with a guide for interpreting the plots.*

DDTBox uses paired-samples t tests for analyses, however an advanced user can perform other statistical tests on the data.


## Feature weight analyses

This section gives an example of feature weight analysis results, along with a guide for interpreting the plots.


## Corrections for multiple comparisons



## Robust statistical inference tests

Analyses in DDTBox can also be performed using the paired-samples version of Yuen's t test ([Yuen, 1974](dx.doi.org/10.1093/biomet/61.1.165)) which is a robust alternative to the paired-samples t test.
Paired-samples t tests can perform poorly (especially with regard to variance estimates) when the data distribution is not Gaussian/normal or when there are outliers.
Yuen's t test generally performs well under normality, but can guard against problems caused by non-Gaussian data distributions.
For an accessible introduction to robust statistical methods see [Wilcox (2012)](http://www.sciencedirect.com/science/book/9780123869838).





