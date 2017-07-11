## Overview of group-level analyses in DDTBOX

DDTBOX supports group-level analyses of:

- **Classification accuracy** (the percentage of exemplars in the testing set that were correctly predicted by the trained classifiers).
- **Support vector regression performance** (i.e. the correlation coefficients for the association between the predicted and actual condition labels in the test datasets).
- **SVM feature weights** (a measure of the relative importance of each feature for SVM classification or regression of the observed data).

Group-level analyses of these outcome variables allow us to make inferences regarding the presence of EEG data patterns that differ across conditions, as well as the aspects of EEG data (i.e. the features) that differ across those conditions.

## Decoding performance measures

### Classification accuracy

Classification accuracy is the outcome variable when using support vector classification, and is defined as **the percentage of test set items that were correctly predicted** by a trained classifier.

For example, say that you trained a classifier to discriminate between face and chair stimuli using epochs of EEG data, and then presented your trained classifier with 10 separate EEG data epochs (the test set) to classify as faces or chairs.
If the classifier correctly predicts the face/chair category labels of 7 out of 10 trials, then it has attained 70% classification accuracy on this test set.

Classification accuracies for a single subject in DDTBOX are averaged over cross-validation steps and decoding analysis repetitions. 
This is because individual training/test set combinations can yield highly variable classification accuracy scores; averaging over many decoding attempts can allow more stable estimates of the 'true' classification accuracy.

To test whether there are patterns of EEG activity that can discriminate between the categories of interest, classification accuracy scores are often tested against a theoretical chance level.
For example, when discriminating between two categories the theoretical chance decoding accuracy is 50%. 
This is based on the assumption that when the classifier is 'just guessing' then it would correctly classify the test set exemplars 50% of the time.
In general, the theoretical chance level (in percent accuracy) is 100 divided by the number of conditions.

A potentially stricter test is to compare the classifier accuracy scores against results of decoding using the same data with randomly-shuffled category labels (known as the permuted-labels decoding results). 
Any uneven distributions in category labels (e.g. when one category happens to be over-represented in the data) and other potential biases also affect the shuffled-label analyses, which can help avoid false-positive results due to these biases in the data.

Decoding with shuffled condition labels is usually done using multiple cross-validation steps and multiple repetitions of the full cross-validated analyses, as done for the original decoding analyses.
DDTBOX offers group-level testing against either within-subject averages across all repetitions of the permuted-labels analyses, or against decoding results from randomly-chosen analysis repetitions within each subject.

### Support vector regression (SVR) performance

Support vector regression differs to classification in that continuous variables can be used as condition labels.
For example, a condition label could be a reaction time of 342.7ms or a stimulus valence rating of 4.89.
In these cases DDTBOX evaluates the performance of the classifier by calculating the correlation coefficient between the predicted and actual condition labels in the test set.

DDTBOX then calculates Fisher z-transformed correlation coefficients using a [Fisher transformation](https://en.wikipedia.org/wiki/Fisher_transformation). 
The Fisher z-transformed coefficients are used for group-level analyses.
If the EEG data contains some information related to the values of the condition labels, then we would expect to find the predicted labels to be positively correlated with the actual labels in the test set. 

When performing inference testing on group-level SVR performance, theoretical chance is set at zero (i.e. no relationship between predicted and actual labels).
Testing against permuted-labels decoding results is also available, as described in the section on classification accuracy.

## Group-level testing of decoding performance

There are two group-level analysis methods offered by DDTBOX. 
The first uses t tests to compare the classification accuracy or SVR performance against theoretical chance or the permuted-labels decoding results.
The second method is based on the minimum statistic and produces (in addition to null hypothesis test results) an estimate of the number of subjects in the sample that show above-chance decoding performance.

For both methods, DDTBOX performs group-level tests for each analysis time window, from the beginning of the epoch until the last time window selected for group-level analyses.

### Limitations of current methods of group-level inference testing

An important issue related to group-level inference testing of decoding performance was recently raised by [Allefeld et al. (2016)](https://dx.doi.org/10.1016/j.neuroimage.2016.07.040). 
They showed that applying group-level t tests to classification accuracy scores derived from decoding of single subject datasets does not provide information that can be used to make inferences about whether the presence of decodable information is typical for the studied population.
This is because the true values of 'information-like' measures such as classification accuracy cannot be below chance. Instead, these group-level tests provide inferences related to the global null, or the hypothesis that there is no effect in *any* tested subjects in the sample.
For a more comprehensive explanation see the abovementioned paper by Allefeld et al. (2016).
The same considerations for classification accuracy also apply to SVR performance measures.

Note that true decoding accuracy values below theoretical chance may be possible when performing cross-condition decoding, depending on the relationship between the data in the training and test datasets.
In many other situations, it may indicate problems with your data, for example when subsets of the training and test data come from different underlying distributions.

The question of whether there are some subjects for which there are different patterns of EEG data across experimental conditions may still be relevant for your hypotheses and broader research questions. 
However, the limitations noted above should be considered when interpreting your results with regard to whether the investigated effect is typical within the population.
A method based on the minimum statistic in Allefeld et al. (2016) is implemented in DDTBOX, and also offers estimates of lower bounds of population prevalence (i.e. the lower bound for the proportion of subjects likely to show above-chance decoding results) in addition to tests of the global null hypothesis.


### Group-level analyses using t tests

To perform group-level analyses DDTBOX first calculates the mean decoding and permutation decoding performance scores (averaged over across all cross-validation steps and analysis repetitions) for each subject. 
This is done for each time window chosen for statistical analyses. 
Group-level t tests are then performed using by comparing the decoding accuracy scores against theoretical chance (i.e. a single-sample test) or against the permutation decoding results (a paired-samples test) for each selected analysis time window.

Group-level testing is usually done on many time windows, necessitating a correction for multiple comparisons.
DDTBOX includes several multiple comparisons correction methods. Some of these methods can exploit aspects of the EEG signal to provide adequate error rate control while being much more sensitive to detect true effects compared to, for example, the widely-used Bonferroni correction.
See the [Correcting for Multiple Comparisons](https://github.com/DDTBOX/DDTBOX/wiki/Correcting-For-Multiple-Comparisons) page for a list of available methods and more informaton on error rate control.

#### Robust statistical inference tests

Analyses in DDTBOX can also be performed using the paired-samples version of Yuen's t test ([Yuen, 1974](https://dx.doi.org/10.1093/biomet/61.1.165)) which is a robust alternative to the paired-samples t test.
Paired-samples t tests can perform poorly and give inflated variance estimates when data distributions are not Gaussian (i.e. not normally-distributed) or when there are outliers.
Yuen's t test generally performs well under normality, but can guard against problems caused by non-Gaussian data distributions.
For an accessible introduction to robust statistical methods see [Wilcox (2012)](http://www.sciencedirect.com/science/book/9780123869838).
We ask that you cite [Yuen (1974)](https://dx.doi.org/10.1093/biomet/61.1.165) when using this robust inference test.

#### Accessing the results of group-level t tests

Results of group-level analyses are saved in MATLAB data files prefixed with the study name followed by GROUPRES, for example `MYSTUDY_GROUPRES`.
You can access these results for creating your own custom plots of decoding results, for reporting in results sections of manuscripts, or for customised analyses.
The results are organised as described below, and are all contained within the structure `ANALYSIS.RES`.  

- Group-level estimates of decoding accuracy or SVR performance

The type of data saved here will depend on your choice of estimator for plotting the results (mean, trimmed mean or median).  
`ANALYSIS.RES.mean_subj_acc(time window)`
`ANALYSIS.RES.trimmean_subj_acc(time window)`
`ANALYSIS.RES.median_subj_acc(time window)`

- Standard errors of decoding performance across subjects

`ANALYSIS.RES.se_subj_acc(time window)`

- p-values from each hypothesis test

Please note that p-values will be corrected for multiple comparisons when applying the strong FWER control permutation test (Blair-Karniski method, as described in the Multiple comparisons corrections section)  
`ANALYSIS.RES.p_ttest(time window)`

- t values from each hypothesis test

`ANALYSIS.RES.t_ttest(time window)`

- Null hypothesis test results (uncorrected for multiple comparisons) 

`ANALYSIS.RES.h_ttest_uncorrected(time window)`

- Null hypothesis test results (corrected for multiple comparisons)

`ANALYSIS.RES.h_ttest(time window)`

Other outputs may also be saved in `ANALYSIS.RES`, depending on the chosen method of multiple comparisons correction. These are summarised in the [Correcting for Multiple Comparisons](https://github.com/DDTBOX/DDTBOX/wiki/Correcting-For-Multiple-Comparisons) page.


### Group-level analyses using the minimum statistic method

The minimum statistic-based method is described in [Allefeld et al. (2016)](https://dx.doi.org/10.1016/j.neuroimage.2016.07.040) and the implementation in DDTBOX is adapted from code in Carsten Allefeld's [prevalence-permtation Github repository](https://github.com/allefeld/prevalence-permutation).
We ask that you cite Allefeld et al. (2016) when using this method.

This group-level analysis method offers tests of the global null (i.e. the null hypothesis that there is no decodable information for any subject in the sample), as well as lower bound estimates of the prevalence of decodable information in the population (i.e. what proportion of subjects are likely to show differences in multivariate patterns across conditions).
The lower bound prevalence estimate is the lower bound of a one-sided 95% confidence interval (or X% confidence interval depending on the chosen alpha level) rather than a point estimate (such as the mean population prevalence).
This means that, we can also use the method to generate *information prevalence time courses* by analysing results over multiple decoding time windows.
The minimum statistic-based method can also overcome some problems with t tests relating to non-Gaussian distributions of decoding accuracy measures across the sample. 

The theoretical justification for this approach can be found in Allefeld et al. (2016). 
The algorithm is briefly described here in order to explain how the configurable parameters in DDTBOX affect these analyses.

The algorithm follows these steps:

1) For each subject, classification accuracy (or SVR performance) is calculated for each analysis time window. 
This is done by averaging over all cross-validation steps and analysis repetitions.
Classification accuracy/SVR performance is also calculated for each permuted-labels analysis repetition (averaged over cross-validation steps).
Results of the actual decoding analyses are also included in the permutation set, and regarded as the first permutation for each subject.

2) The minimum classification accuracy/SVR correlation (i.e. the minimum statistic) across subjects is calculated for each time window for the actual decoding results (i.e. not the permuted-labels decoding results). 
The minimum statistic is also calculated for `P2` second-level permutations. 
A second-level (i.e. group-level) permutation is generated by randomly-selecting results from a single permuted-labels decoding analysis within each subject, to create a sample of decoding performance scores. 

There are `n_within_subject_permutations ^ n_subjects` possible second-level permutations.
The number of second-level permutations to generate is controlled by the `P2` setting in the group-level analyses configuration script. 
If `P2` is greater or equal to the number of possible second-level permutations, then all possible permutations will be generated.
If `P2` is less than this (e.g. when generating the full range of permutations is not computationally feasible) then `P2` permutations will be generated using Monte Carlo estimation. 

3) The p-value for the test of the global null for each time window is calculated as the proportion of minimum statistics from second-level permutations that are larger than or equal to the minimum statistic from the actual decoding results in that time window. 
For example, if 2% of the minimum statistics from second-level permutations are larger or equal to the minimum statistic for the actual decoding results, then p = 0.02.

4) To correct for multiple comparisons across time windows (one time window = one test) we use a method described in [Nicholls & Holmes (2001)](https://dx.doi.org/10.1002/hbm.1058). 
This method is similar to the method in DDTBOX for correcting for multiple comparisons across t tests, developed by [Blair & Karniski (1993)](https://dx.doi.org/10.1111/j.1469-8986.1993.tb02075.x), as also described in the section on [Correcting for Multiple Comparisons](https://github.com/DDTBOX/DDTBOX/wiki/Correcting-For-Multiple-Comparisons). 

For each of `P2` second-level permutations, we calculate the minimum statistic for all time windows, for each second-level permutation.
We then find the maximum of these minimum statistics across all time windows within each second-level permutation.
For example, let's say that we have 10 second-level permutations for each time window.
We can create a vector of minimum statistics over all time windows for second level permutation number 1, and find the largest minimum statistic. 
We then do the same across time windows for second level permutation number 2, and repeat this until we have obtain maximum values for each second-level permutation.

We then compare the minimum statistics from the actual (non-permutation) data at each time window against the distribution of these maximum values. 
P-values are calculated as the proportion of these maximum values that are greater or equal to the minimum statistic from the observed (non-permutation) decoding results. 

5) So far we have only tested the global null, that is that the proportion of the sample showing decodable information equals zero.
We can test against different values of this null (e.g. proportion ≤ 0.1, proportion ≤ 0.2) and find the largest population proportion value in which this null hypothesis is rejected. 
This is our estimate of the lower bound of the population prevalence, or the lower end of a one-sided confidence interval for the proportion of the population showing decodable information. 

Please note that the maximum possible estimate of this lower bound is determined by N (the number of subjects in the sample) and P2 (the number of second-level permutations), as shown in the table below. 
This maximum possible estimate of the lower bound increases with P2 (even with the same N), so it is desirable to generate a very large number of second-level permutations.
The table below displays the maximum possible lower bound estimates at different values of N and P2.

Table: Maximum possible lower bound estimates of population prevalence by N and P2

|         |      |      |  N   |      |      |
| ------- | ---- | ---- | ---- | ---- | ---- |
|  **P2** |  10  |  20  |  30  | 100  | 1000 |
| 1000    | .481 | .524 | .538 | .558 | .565 |
| 10000   | .570 | .623 | .641 | .665 | .674 |
| 100000  | .621 | .682 | .702 | .729 | .739 |
| 10^6    | .654 | .721 | .742 | .771 | .782 |
| 10^7    | .677 | .749 | .771 | .802 | .813 |


The maximum number of P2 second-level permutations is limited by the number of available first-level permutations P1 for each subject (max P2 = P1 ^ N). 
Because of this, it is advisable to run many permutation test repetitions as part of your single subject decoding analyses.


#### Accessing the results derived using the minimum statistic method

Results of group-level analyses are saved in MATLAB data files prefixed with the study name followed by GROUPRES, for example `MYSTUDY_GROUPRES`.
You can access these results for creating your own custom plots of decoding results, for reporting in results sections of manuscripts, or for custom analyses.
The results of statistical analyses are organised as described below, and are all contained within the structure `ANALYSIS.RES`.  

The `ANALYSIS.RES` structure contains:

- P-values for tests against the global null:
  
  ```
 p_minstat_uncorrected(analysis number, time window)	not corrected for multiple comparisons 
 p_minstat_corrected(analysis number, time window) 	corrected for multiple comparisons
  ```
 
- Results of global null hypothesis tests (1 = reject, 0 = don't reject)**
  
  ```
 h_minstat_uncorrected(analysis number, time window) 	not corrected for multiple comparisons
 h_minstat_corrected(analysis number, time window)		corrected for multiple comparisons  
  ```
   
The above results are also duplicated for plotting purposes and stored in:
  
  ```
  p_uncorrected
  p_corrected
  h_uncorrected
  h_corrected
  ```
    
- Lower bounds of population prevalence estimates for decodable information:
  
 ```
 prevalence_lowerbound_uncorrected(analysis, time window)	not corrected for multiple comparisons
 prevalence_lowerbound_corrected (analysis, time window)	corrected for multiple comparisons
 ```

A range of analysis parameters are also saved within the `ANALYSIS.RES.Min_Stat_Analysis_Parameters` structure, which contains:

```
  n_time_windows		Number of time windows analysed
  
  N 					Number of subjects
  
  P1 					Number of first-level permutations
  
  P2 					Number of second-level permutations
  
  alpha_level 			The critical alpha level
  
  puMNMin 				Minimum possible p-value for this analysis 
   						(uncorrected for multiple comparisons)
   						
  pcMNMin				Minimum possible p-value for this analysis 
  						(corrected for multiple comparisons)
  						
  gamma0uMax 			Maximum possible population prevalence lower bound for this analysis
  						(uncorrected for multiple comparisons)
  						
  gamma0cMax 			Maximum possible population prevalence lower bound for this analysis
  						(corrected for multiple comparisons)
```

### Performing other types of group-level analyses (advanced)

For other types of analyses (for example single subject analyses) it is easy to extract decoding accuracy or SVR performance scores from DDTBOX decoding results files.
First, load a single subject dataset into MATLAB. 
Decoding results measures are organised as follows:

- Decoding accuracy/SVR performance

`RESULTS.prediction_accuracy{1,1}{time window, cross-validation step, analysis repetition number}`

- Permuted-labels decoding accuracy/SVR performance

`RESULTS.perm_prediction_accuracy{1,1}{time window, cross-validation step, analysis repetition number}`

- Mean decoding accuracy

`RESULTS.subj_acc(time window)`

- Mean permuted-labels decoding accuracy

`RESULTS.subj_perm_acc(time window)`