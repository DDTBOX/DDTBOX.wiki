DDTBox has several options for decoding epoched EEG data.
These options concern how the data is used for MVPA, as well as the choice of datasets used for training and testing the classifier.

## An introduction to MVPA in DDTBOX

There are many possible approaches to multivariate pattern classification, depending on your research questions of interest. 
This section gives an overview of the methods used by DDTBOX to discriminate between multivariate patterns of data that may differ between experimental conditions.
Some published examples of applying MVPA to EEG and other data types can be found in the [MVPA Resources and Advice](https://github.com/DDTBOX/DDTBOX/wiki/MVPA-Resources-and-Advice) section.

### Supervised Learning

DDTBOX uses an approach known as supervised learning to perform MVPA. 
Supervised learning involves presenting a number of examples to the classifier for training. 
Each data example is also given with a condition label, so that the classifier knows the condition associated with that example. 
Once the classifier has been given a number of examples, it will create a rule or algorithm for distinguishing between different conditions. 
To test the predictive performance of the trained classifier, we then present a number of examples without their condition labels, and see whether they are classified as the correct conditions. 
Because we (but not the trained classifier) know the actual conditions associated with these examples, we can evaluate the accuracy of the classifier by seeing how many of the test examples were classified as the correct condition.  

### Support Vector Machine Classification

_Describe classification approach and supervised learning._

### Support Vector Regression

*Describe support vector regression*


### Decoding analyses on time windows of data

*Describe time windows approach and usefulness for obtaining information time-courses*

## Decoding approaches for EEG data

### Spatial decoding

Spatial decoding performs MVPA on the pattern of potential amplitudes across electrodes averaged over the time window of interest.
The features in this decoding approach are the average potential amplitudes within a time window at each electrode. 
For example, if decoding using 64-channel EEG then there will be 64 features used for analyses (i.e. a 64 dimensions in the dataset).

### Temporal decoding

Temporal decoding performs MVPA on the pattern of potential amplitudes at each time point within a time window of interest.
A separate decoding analysis is done for each electrode.
The features in this decoding approach are the potential amplitudes at each time point for a given electrode.
For example, if there are 10 samples within the time window of interest then there will be 10 features used for analyses (i.e. 10 dimensions in the dataset).

### Spatio-temporal decoding

Spatio-temporal decoding performs MVPA on the pattern of potential amplitudes at each time point within a time window, across all electrodes included in the analysis.
This is similar to temporal decoding, except that data from all electrodes are used to train and test the classifier (instead of one electrode at a time).
The features in this decoding approach are the potential amplitudes at each time point, for each electrode included in the analysis.
For example, if there are 10 samples within the time window of interest and 64 channels then there will be 640 features used for analyses (i.e. 640 dimensions in the dataset).

### Cross-condition decoding

Cross-condition decoding allows you to train the classifier on one set of data and then test the classifier on a separate set of data.
This approach can be useful to determine whether any observed multivariate pattern differences are stable across different testing conditions.
For example, cross-condition decoding can be used to test whether differences in multivariate patterns evoked by different object categories (such as faces and chairs) are stable across different experimental tasks.

### Permutation decoding with randomly-shuffled condition labels

Permutation decoding is the same as the above MVPA approaches but with the condition labels randomly-assigned to each trial for each analysis. 
Permutation decoding can be used to generate a distribution for the null hypothesis (in this case the null hypothesis is that the patterns in each condition are exchangeable).
This approach is similar to the univariate permutation test.

### Extraction of feature weights

DDTBox can extract feature weights from the SVM classification results.
Each EEG data channel is assigned a feature weight based on the importance of each channel for the SVM classification.
For more information on how to interpret feature weights see [Haufe et al. (2014)](http://www.sciencedirect.com/science/article/pii/S1053811913010914).

### Decoding using LIBLINEAR (Advanced)

DDTBox also supports decoding with LIBLINEAR, a toolbox related to LIBSVM.
LIBLINEAR does not have the full range of functionality of LIBSVM, but is generally much faster.

To illustrate the increase in speed we ran the same decoding analyses using LIBSVM and LIBLINEAR.
*Describe the analysis parameters*
Total time to complete analyses using LibSVM was XXXXX.
The total time required using LibLINEAR was XXXXX.

DDTBOX currently supports using LIBLINEAR for SVM classification but not for support vector regression, as the preferred method of support vector regression in DDTBOX is not implemented in LIBLINEAR.




### Decoding Z-scored data

For some analyses it can be useful to convert the EEG or other data into z-scores before MVPA.
This can be useful for identifying patterns across sensors and/or time that are independent of overall amplitude differences across conditions.
Z-scoring can also be useful for cross-condition classification (training on one set of data and testing on another set of data) when the absolute amplitudes of the event-related potentials differ across the datasets.
For example, if the event-related potentials are more positive overall in the training data than the test data, then this amplitude difference can cause problems for a linear classifier.
Z-scoring is a way to remove this net amplitude difference and so may help the classifiers attain a higher decoding accuracy in these situations.

The way in which data are converted into z-scores depends on the analysis type:

**Spatial decoding**: Data are z-scored across electrodes for each time window.

**Temporal decoding**: Data are z-scored across time-points for each individual electrode.

**Spatio-temporal decoding**: Data are z-scored across time-points for each individual electrode.







