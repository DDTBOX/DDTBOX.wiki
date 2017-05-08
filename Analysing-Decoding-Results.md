
*Note: Go through the list of group-level analysis settings and see if they are all described in this section*

## Overview of group-level analyses in DDTBOX

DDTBOX supports group-level analyses of:

- **Classification accuracy** (the percentage of exemplars in the testing set that were correctly predicted by the trained classifiers).
- **Support vector regression performance** (i.e. the correlation coefficients for the association between the predicted and actual condition labels in the test datasets).
- **SVM feature weights** (a measure of the relative importance of each feature for SVM classification or regression of the observed data)

Group-level analyses of these outcome variables allow us to make inferences regarding the presence of EEG data patterns that differ across conditions, as well as the aspects of EEG data (features) that differ across those conditions.


## Decoding performance measures

### Classification accuracy:

Classification accuracy is the outcome variable when using support vector classification, and is defined as **the percentage of test set items that were correctly predicted** by a trained classifier.
For example, say that you trained a classifier to discriminate between correct and incorrect task responses using epochs of EEG data, and then presented your trained classifier with 10 EEG data epochs (the test set) to classify as correct or incorrect.
If the classifier correctly predicts the correct/incorrect labels of 7/10 trials, then it has attained 70% accuracy on this test set.

Classification accuracies for a single subject in DDTBOX are averaged over cross-validation steps and decoding analysis repetitions. 
This is because individual training/test set combinations can yield highly variable classification accuracies; averaging over many decoding attempts can allow more stable estimates of the true classification accuracy.

To test whether there are discriminable patterns of EEG activity across conditions, classification accuracy scores are often tested against a theoretical chance level.
For example, when discriminating between two conditions the theoretical chance decoding accuracy is 50%. 
This is based on the assumption that when the classifier is 'just guessing' then it would correctly classify the test set exemplars 50% of the time.
In general, the theoretical chance level (in percent accuracy) is 100 divided by the number of conditions.

A potentially stricter test is to compare the classifier accuracy scores against results of decoding using randomly-shuffled condition labels (known as the permutation decoding results). 
Any uneven distributions in category labels (e.g. when one category happens to be over-represented in the data) and other potential biases also affect the shuffled-label analyses, which can help avoid false-positive results due to these biases.

### SVR performance

Support vector regression differs to classification in that continuous variables can be used as condition labels,.
For example, a condition label could be a reaction time of 342.7ms or a stimulus valence rating of 4.89.
In these cases DDTBOX evaluates the performance of the classifier by calculating **the correlation coefficient between the predict and actual condition labels** in the test set.
If the EEG data epochs contain some information related to the values of the condition labels, then we would expect to find the predicted labels to be positively associated with the actual labels in the test set.

DDTBOX calculates z-standardised correlation coefficients (using a Fisher transformation) during decoding and these are used for group-level analyses. 
The z-standardised coefficients give very similar results to unstandardised coefficients, *TODO: clearly state why we use z-standardised correlation coefficients*

When performing inference testing on group-level SVR performance, theoretical chance is set at zero (i.e. no relationship between predicted and actual labels).
Testing against the permutation distribution is also available, as described in the section on classification accuracy.

## Group-level testing of decoding performance

There are two group-level analysis methods offered by DDTBOX. 
The first uses t tests to compare the classification accuracy or SVR performance against theoretical chance or the permutation decoding results distribution.
The second method, developed by Carsten Allefeld et al. is based on the minimum statistic and includes an estimate of the number of subjects in the sample that show above-chance decoding performance.

### Limitations of current methods of group-level inference testing

An important issue relating to group-level inference testing of decoding accuracies was recently raised by [Allefeld et al. (2016)](dx.doi.org/10.1016/j.neuroimage.2016.07.040). 
They show that applying group-level t tests to decoding accuracies derived from decoding of single subject datasets does not provide information that can be used to make inferences about the population.
This is because the true values of 'information-like' measures such as decoding accuracy cannot be below chance (unless the classifier consistently predicts the wrong conditions, which usually indicates systematic differences between training and test datasets, or problems with how the decoding analyses were run).
Instead, these group-level tests provide inferences related to the global null, or the hypothesis that there is no effect in any tested subjects in the sample.
For a more comprehensive explanation see the abovementioned paper by Allefeld et al. (2016).

The question of whether there are some subjects for which there are different patterns of EEG data across conditions may still relevant for your experimental hypotheses and broader research questions. 
However, the limitations noted above should be considered when interpreting your results with regard to the broader population.
One group-level analysis method offered by DDTBOX, developed by Allefeld et al. (2016), also offers estimates of population prevalence (i.e. the proportion of subjects likely to show above-chance decoding results) in addition to tests of the global null hypothesis.


### Group-level analyses using t tests

To perform group-level analyses, DDTBOX first calculates the mean decoding and permutation decoding accuracy scores (across all cross-validation steps and analysis repetitions) for each subject. 
This is done for each time window chosen for statistical analysis. 
Group-level t tests are then performed using by comparing the decoding accuracy scores against theoretical chance (i.e. a single-sample test) or against the permutation decoding results (a paired-samples test) for each selected time window.

Group-level testing is usually done on many time windows, necessitating a correction for multiple comparisons.
DDTBOX includes several multiple comparisons correction methods. Some of these methods can exploit aspects of the EEG signal to provide adequate error rate control while being much more sensitive to detect true effects compared to, for example, the Bonferroni correction.
See the [Correcting for Multiple Comparisons](https://github.com/DDTBOX/DDTBOX/wiki/Correcting-For-Multiple-Comparisons) page for a list of available methods and more informaton on error rate control.

#### Robust statistical inference tests

Analyses in DDTBox can also be performed using the paired-samples version of Yuen's t test ([Yuen, 1974](dx.doi.org/10.1093/biomet/61.1.165)) which is a robust alternative to the paired-samples t test.
Paired-samples t tests can perform poorly (especially with regard to variance estimates) when the data distribution is not Gaussian/normal or when there are outliers.
Yuen's t test generally performs well under normality, but can guard against problems caused by non-Gaussian data distributions.
For an accessible introduction to robust statistical methods see [Wilcox (2012)](http://www.sciencedirect.com/science/book/9780123869838).
We ask that you cite [Yuen (1974)](dx.doi.org/10.1093/biomet/61.1.165) when using this robust inference test.


### Group-level analyses using the minimum statistic method

*Describe hierarchical structure and data aggregation*

*Describe problem of group-level inference testing and the global null. State how this method may help alleviate the problem*


### Performing other types of group-level analyses (advanced)

For other types of analyses (for example analyses of single subject data) it is easy to extract decoding accuracy or SVR performance scores from DDTBOX decoding results files.
First, load a single subject dataset into MATLAB. 
Decoding results measures are organised as follows:

- Decoding accuracy/SVR performance

`RESULTS.prediction_accuracy{1,1}{time window, cross-validation step, analysis repetition number}`

- Permutation decoding accuracy/SVR performance

`RESULTS.perm_prediction_accuracy{1,1}{time window, cross-validation step, analysis repetition number}`

- Mean decoding accuracy

`RESULTS.subj_acc(time window)`

- Mean permutation decoding accuracy

`RESULTS.subj_perm_acc(time window)`


## Plotting and interpreting the decoding accuracy results

*This section shows examples of individual- and group-level results, along with a guide for interpreting the plots.*

DDTBox uses paired-samples t tests for analyses, however an advanced user can perform other statistical tests on the data.


## Feature weights analyses

### What are SVM feature weights?

SVM feature weights are measures of the relative importance of each feature for support vector classification or regression. 
For example, if we can successfully discriminate between two conditions using our classifiers on EEG data, then the feature weights can indicate which electrodes provide useful information for discriminating between these conditions.
When classifying different object categories (e.g. faces and chairs), we might expect large feature weights for electrodes over visual and inferior temporal areas.
If we are classifying motor responses (left vs. right hand response), we would instead expect to see large feature weights for electrodes over motor areas.
For some example analyses of feature weights derived from epoched EEG data see [Bode & Stahl (2014)](dx.doi.org/10.1016/j.biopsycho.2014.10.002) and [Chan et al. (2017)](dx.doi.org/10.1016/j.neurobiolaging.2017.03.011).

Feature weights are derived when training the SVMs, and do not contain information about the classification performance on the test data.
We typically only analyse feature weights for time windows at which we can find above-chance decoding accuracy - feature weights are usually not meaningful if we cannot first identify different patterns of data across conditions of interest.

Feature weights are most easily interpretable when using linear classifiers; feature weights from nonlinear classifiers are much more difficult to interpret.
For more information on how to interpret feature weights, see this paper by [Haufe et al. (2014)](dx.doi.org/10.1016/j.neuroimage.2013.10.067).

### Group-level analyses of feature weights

DDTBOX offers analyses of feature weights derived using spatial and spatiotemporal decoding (not temporal decoding).
For spatiotemporal decoding, feature weights are extracted at each channel for each timepoint in the decoding analysis window. 
In group-level analyses the feature weights from spatiotemporal decoding are averaged over all timepoints within the decoding window, to result in one feature weight per channel. 

For group-level analyses, DDTBOX uses the absolute values of feature weights (i.e. negative feature weights are transformed to be positive). 
This is because features with both negative and positive feature weights are useful for the classifier.
For example, in support vector classification a positive feature weight for feature X may indicate that positive values of feature X are associated with condition Y. 
A negative feature weight may instead indicate that low values of feature X are associated with condition Y. 
In both cases, feature X contains information that can be used to discriminate between conditions.

These absolute feature weights (averaged over all cross-validation steps and decoding analysis repetitions) are then z-standardised across features to obtain a measure of the importance of each feature relative to the other features.
Group-level t tests are then performed on the z-standardised feature weights at each channel, to see if these are larger than zero.
Features correspond to electrodes in DDTBOX, and so group-level analyses test whether any electrodes are consistently associated with relatively large feature weights across participants.

As for analyses of decoding accuracy, Yuen's t (the robust version of the t test based on trimmed means) is also available for analyses of feature weights.

### Corrected and uncorrected feature weights

EEG or fMRI experiments typically analyse feature weights to infer the underlying neural sources that contribute to discriminable of activity across conditions.
For example, if we can decode between two conditions using EEG data, we may want to analyse the feature weights in order to identify the channels at which the signal patterns are different across these conditions.
Large feature weights at occipital channels may indicate visual cortex involvement, whereas large feature weights at frontal channels may indicate other processes that contribute to the different patterns of EEG data across conditions.

An important limitation of drawing inferences from feature weights, as derived directly from SVM classifiers (and many other methods such as LDA), is described by [Haufe et al. (2014)](dx.doi.org/10.1016/j.neuroimage.2013.10.067). 
They show that feature weights as derived from many classifiers are complicated functions of signal and noise components of the data. 

The first example in their paper clearly illustrates this point - a modified version of this example is given here.
Assume we are recording from two EEG channels, and classifying between two conditions of interest.
The first channel records a signal that differs between two conditions (such as a pattern of EEG activity), as well as some unrelated process with large amplitude (such as eyeblinks).
The second channel records only the activity associated with the eyeblinks. 

We train the classifier based on these data and derive a vector of feature weights with two elements (one per channel).
An optimal linear classifier will cancel out the eyeblink-related activity (i.e. the noise) across the two channels to isolate the signal in the EEG activity that discriminated between the conditions, resulting in a feature weights vector of approximately `[1, -1]`. 
Even though only the first channel contains a signal that can discriminate between the conditions, the second channel with the eyeblinks is still assigned a large feature weight.

Using these 'uncorrected' feature weights, we can only infer that there are nonzero weights in some channels (indexing a combination of signal and noise), and that the signal of interest (the source of discriminable multivariate patterns) is present in at least one channel. 
In other words, we do not know which channels with nonzero feature weights contain the actual signal, and which channels contain the noise. 

A simple correction is proposed by Haufe et al. (and implemented in DDTBOX) which corrects these feature weights for the influence of the noise components. 
Using these corrected feature weights we can infer that channels with nonzero weights are those that contain the signal of interest. 
When performing feature weights analyses, we recommend to always use the corrected feature weights, and to cite the [Haufe et al. (2014)](dx.doi.org/10.1016/j.neuroimage.2013.10.067) paper when doing so.

### Corrections for multiple comparisons

DDTBOX offers a number of multiple comparisons corrections for feature weights analyses. 
For feature weights analyses, multiple comparisons are performed across all analysed channels within a single time window. 
DDTBOX does not correct for multiple comparisons across time windows.
These corrections are implemented in the included `multcomp` functions and are described in the [Correcting for Multiple Comparisons](https://github.com/DDTBOX/DDTBOX/wiki/Correcting-For-Multiple-Comparisons) page.
The cluster-based permutation correction is not currently available, but will be added in a future release.

### Custom analyses of feature weights (advanced)

Feature weights results can easily be extracted for analyses other than those offered by DDTBOX. 
In the saved decoding results files the feature weights information is organised as described below.

For uncorrected feature weights:
- `RESULTS.feature_weights{1,1}{time window, cross-validation step, analysis repetition number}`

For corrected feature weights:
-  `RESULTS.feature_weights_corrected{1,1}{time window, cross-validation step, analysis repetition number}`

Each entry in this second cell array includes a matrix that contains three feature vectors (rows). 

- The first row contains the number of each feature weight (spanning 1:n_feature_weights). 
- The second row contains the values of each feature weight.
- The third row contains contains the absolute values of each feature weight (negative values changed to positive).

For spatial decoding results, there will be one element (feature weight) per channel.
For spatiotemporal decoding results, there will be one feature weight for each sample (timepoint) in each channel.
For example, with a decoding window spanning 10 samples, elements 1:10 will be the feature weights for each sample in channel 1, elements 11:20 will be feature weights for each sample in channel 2, and so on.




