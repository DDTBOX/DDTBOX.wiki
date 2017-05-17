DDTBox has several options for decoding epoched EEG data.
These options concern how the data is organised for MVPA, as well as the choice of datasets used for training and testing the classifier.

## An overview of MVPA in DDTBOX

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

*Define features in this section. Include link between features and dimensions for SVM classifcation*

_Describe classification approach and supervised learning. Describe the focus on prediction, and describe the outcome measur as the ability of the classifier to correctly predict the condition labels associated with the data_

*Define conditions. These could be experimental trial types, such as the stimulus type, or the participant response (correct/incorrect etc.)*

*Note: Can DDTBOX do multi-class classification?*

*Explain how accuracy is calculated for SVM classification*

### Support Vector Regression

*Describe support vector regression*

*Include regression of labels and regression of continuous variables. Are there any important conceptual differences between these, and how they are implemented in DDTBOX?*

*Explain how accuracy is calculated and how SVR accuracy measures can be interpreted*

*Include in the documentation that for each condition a separate regression labels file should be created, with the same name as the subject EEG dataset followed by 'regress_sorted_data.mat', and including information specific to the EEG condition data that matches this set of labels (e.g. 'regress_sorted_data_correct_RT.mat'. A new file must be created for each participant and each EEG data entry in the eeg_sorted_cond array (i.e. for each condition). The DCG must be set to [1] in all cases, and the regress_label_name variable should be set to the name of the regression labels file. Finally, rename dcg_labels{1} to the name of your analysis so that the files are saved correctly.*

### Deriving information time courses

*Describe time windows approach and usefulness for obtaining information time-courses*


### How DDTBOX performs decoding analyses

*This section could be an overview of the data transformations at each step up until decoding and feature weights extraction, so that the user can understand each step of the process. Each step of this process is described in more detailed in under the headings below*

*Include that the number of trials is balanced across conditions in SVM classification, to avoid biases due to the higher prevalence of some exemplars*

*Include block/run-averaging of ERPs*

*Note: Go through all of the decoding configuration settings and add each option description here. Ideally the user will read this section and then link the information here to the configuration settings in the next section*

*Describe vector preparation and mention that DDTBOX converts the data into a single vector*

## Decoding approaches for EEG data

There are three main decoding approaches available in DDTBOX: spatial, temporal and spatiotemporal decoding. 
These differ with respect to the features used for classification and regression.

### Spatial decoding

Spatial decoding performs MVPA on the patterns of EEG potential amplitudes across electrodes, averaged over the time window of interest.
In other words, the mean amplitude of the signal (averaged over the decoding time window) is calculated for each electrode. 

The features in this decoding approach are the average potential amplitudes within a time window at each electrode. 
For example, if decoding using 64-channel EEG then there will be 64 features used for analyses (i.e. a 64 dimensions in the dataset).

*Include image displaying spatial decoding approach*

### Temporal decoding

Temporal decoding performs MVPA on the pattern of potential amplitudes at each time point within a time window of interest.
A separate decoding analysis is done for each electrode.
The features in this decoding approach are the potential amplitudes at each time point for a given electrode.
For example, if there are 10 samples within the time window of interest then there will be 10 features used for analyses (i.e. 10 dimensions in the dataset).

*Include image displaying temporal decoding approach*

### Spatio-temporal decoding

Spatio-temporal decoding performs MVPA on the pattern of potential amplitudes at each time point within a time window, across all electrodes included in the analysis.
This is similar to temporal decoding, except that data from all electrodes are used to train and test the classifier (instead of one electrode at a time).
The features in this decoding approach are the potential amplitudes at each time point, for each electrode included in the analysis.
For example, if there are 10 samples within the time window of interest and 64 channels then there will be 640 features used for analyses (i.e. 640 dimensions in the dataset).

*Include image displaying spatiotemporal decoding approach*


### Cross-validation

*Describe cross-validation and how it can be used to improve classifier accuracy while minimising circularity.*

### Cross-condition decoding and analyses with independent draws

Cross-condition decoding allows you to train the classifier on one set of data and then test the classifier on a separate set of data.
This approach can be useful to determine whether any observed multivariate pattern differences are stable across different testing conditions.
For example, cross-condition decoding can be used to test whether differences in multivariate patterns evoked by different object categories (such as faces and chairs) are stable across different experimental tasks.

*Describe that it is theoretically possible that accuracy estimates are inflated due to chance allocation to training and test datasets, the analyses are usually repeated by performing all cross-validation steps but with a new random assignmed of trials to each subset of trials that makes up each cross-validation set. For example, when using 5-fold cross-validation, a new random subset of trials is allocated to each of the 5 sets used for cross-validation in each full repetition of the cross-validation analyses.*

### Permutation decoding with randomly-shuffled condition labels

Permutation decoding is the same as the above MVPA approaches but with the condition labels randomly-assigned to each trial for each analysis. 
Permutation decoding can be used to generate a distribution for the null hypothesis (in this case the null hypothesis is that the patterns in each condition are exchangeable).
This approach is similar to the univariate permutation test.

### Extraction of feature weights

DDTBox can extract feature weights from the SVM classification results.
Each EEG data channel is assigned a feature weight based on the relevance of data in that channel for the SVM classification.
More information on how to analyse and interpret feature weights is provided in the [Analysing Decoding Results](https://github.com/DDTBOX/DDTBOX/wiki/Analysing-Decoding-Results#feature-weights-analyses) section.

DDTBOX offers feature weights extraction for spatial and spatiotemporal decoding (not for temporal decoding).
For spatiotemporal decoding, feature weights are extracted at each channel for each timepoint in the decoding analysis window. 
In group-level analyses the feature weights from spatiotemporal decoding are averaged over all timepoints within the decoding window, to result in one feature weight per channel. 

When extracting feature weights, DDTBOX automatically extracts uncorrected feature weights, as well as those corrected according to the method in [Haufe et al. (2014)](dx.doi.org/10.1016/j.neuroimage.2013.10.067).
The difference between these is explained in their paper, as well as the [Analysing Decoding Results](https://github.com/DDTBOX/DDTBOX/wiki/Analysing-Decoding-Results#corrected-and-uncorrected-feature-weights) section of this wiki.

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







