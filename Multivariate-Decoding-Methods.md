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
For example, in an experiment we could present images of faces and images of chairs to participants.
EEG responses to faces could be labelled as condition A, whereas responses to chairs would be labelled as condition B.
Once the classifier has been given a number of examples, it will create a rule for distinguishing between the conditions. 

To test the predictive performance of the trained classifier, we then present a number of examples without their condition labels, and see whether they are classified as the correct conditions. 
Because we (but not the trained classifier) know the actual conditions associated with these examples, we can evaluate the accuracy of the classifier by seeing how many of the test examples were classified as the correct condition.  

The same process can also be done in a regression context, to predict values of a variable that may vary from trial to trial (such as reaction time or the luminance of a stimulus image).

### Support Vector Machine Classification

The current version of DDTBOX uses support vector machines (SVMs) for classification and regression.
For a clear and accessible introduction to support vector machines for classification and regression see the book by [James, Witten, Hastie & Tibshirani (2013)](http://www-bcf.usc.edu/~gareth/ISL/).
How SVMs are used in DDTBOX is briefly described below.



*Define features in this section. Include link between features and dimensions for SVM classifcation*

*Define conditions. These could be experimental trial types, such as the stimulus type, or the participant response (correct/incorrect etc.)*

*Explain how accuracy is calculated for SVM classification*


### Classification using more than 2 classes

In DDTBOX classification when there are more than 2 categories is performed using the 'all pairs' method.
A classifier is tested on each pair of categories (e.g. for 3 categories: 1 vs. 2, 1 vs. 3, 2 vs. 3). 
The predicted category label is that which was chosen the most across comparisons.
For example, with 3 categories, let's say that category 1 was chosen when testing against both 2 and 3, and that category 2 was chosen over category 3. Category 1 has two votes, category 2 has one vote, and category 3 has zero votes (as it was never chosen by the classifier). 
Category 1 is the winner over all pairs of decisions, and so the classifier decides that this exemplar comes from category 1.

Sometimes there will be tied values across categories. 
For example, with 4 categories it is possible that two categories will be chosen an equal number of times.
In this case, the decision value output by LIBSVM or LIBLINEAR are used to choose a winner among these tied categories.
The Category with a the largest summed decision value across comparisons is declared the winner, and selected by the classifier. 

*Note: I will need to explain how decision values in LIBSVM work, or provide an intuitive explanation here.*



### Support Vector Regression

*Describe support vector regression*

*Include regression of labels and regression of continuous variables. Are there any important conceptual differences between these, and how they are implemented in DDTBOX?*

*Explain how accuracy is calculated and how SVR accuracy measures can be interpreted*


### How DDTBOX performs decoding analyses

*Get from DDTBOX manuscript*

*This section could be an overview of the data transformations at each step up until decoding and feature weights extraction, so that the user can understand each step of the process. Each step of this process is described in more detailed in under the headings below*

*Include that the number of trials is balanced across conditions in SVM classification, to avoid biases due to the higher prevalence of some exemplars*

*Include block/run-averaging of ERPs*

*Describe vector preparation and mention that DDTBOX converts the data into a single vector*

## Decoding approaches for EEG data

There are three main decoding approaches available in DDTBOX: spatial, temporal and spatiotemporal decoding. 
These differ with respect to the features used for classification and regression.
Examples of each decoding approach are shown in the figure below.

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/Decoding-Approaches.jpg)

### Spatial decoding

Spatial decoding performs MVPA on the patterns of EEG potential amplitudes across electrodes, averaged over the time window of interest.
In other words, the mean amplitude of the signal (averaged over the decoding time window) is calculated for each electrode. 

The features in this decoding approach are the average potential amplitudes within a time window at each electrode. 
For example, if decoding using 64-channel EEG then there will be 64 features used for analyses (i.e. a 64 dimensions in the dataset).


### Temporal decoding

Temporal decoding performs MVPA on the pattern of potential amplitudes at each time point within a time window of interest.
A separate decoding analysis is done for each electrode.
The features in this decoding approach are the potential amplitudes at each time point for a given electrode.
For example, if there are 10 samples within the time window of interest then there will be 10 features used for analyses (i.e. 10 dimensions in the dataset).


### Spatiotemporal decoding

Spatiotemporal decoding performs MVPA on the pattern of potential amplitudes at each time point within a time window, across all electrodes included in the analysis.
This is similar to temporal decoding, except that data from all electrodes are used to train and test the classifier (instead of one electrode at a time).
The features in this decoding approach are the potential amplitudes at each time point, for each electrode included in the analysis.
For example, if there are 10 samples within the time window of interest and 64 channels then there will be 640 features used for analyses (i.e. 640 dimensions in the dataset).


### Cross-validation

In many machine learning applications, a classifier is trained on a set of data (the training dataset), and is then tested on a separate set of data (the test dataset).
For example, we could split all of our EEG epochs into two sets, each with epochs corresponding to one of two conditions (faces or chairs).
We would train the classifier on one dataset and then use this trained classifier to predict the conditions corresponding to each epoch in the test dataset.
The resulting *classification accuracy* is the proportion of correctly-classified epochs in the test dataset.

If there is a very large amount of data available, then this may be a satisfactory way to test the performance of the classifier (and test whether the classification accuracy is above chance).
However, neuroimaging datasets are usually very small, with only tens or hundreds of epochs available per condition.
With small amounts of data, the rule that the trained classifier uses to distinguish between conditions can be greatly affected by which data happens to be used for training.
For example, say we have 50 data points per condition (for conditions A and B).
We train the classifier on the first 25 data points from A and B, and we then train a separate classifier based on data points 26-50 from A and B. 
These two trained classifiers may produce very different rules for distinguishing between conditions A and B. 
This is because when there is a small sample size each datapoint has a large influence on the rule that the classifier creates to distinguish between conditions.
By extension, any noise or random variability present in these data points will also influence how the classifier forms its discrimination rule.
This can result in highly variable classification accuracy results, depending on which data are used for training and testing the classifier.

A more stable estimate of classification accuracy can be achieved by performing *k-fold cross-validation*. 
This involves first splitting the entire dataset into k sets.
For example, for 5-fold cross validation 20% of the data from each condition are assigned to each of 5 sets.
Data from the first 4 sets are used to train the classifier, and the 5th set is used to test the classifier. 
This procedure is performed k times, but with a different set of data used for testing the classifier each time.
Classification accuracy scores are then averaged over the k analyses, to give a single classification accuracy score.

This approach minimises the influence of individual data points in the training and test set, while still retaining a lot of data to train the classifier for each cross-validation fold. 
For further discussion and some theoretical motivations for the cross-validation procedure see [James, Witten, Hastie & Tibshirani (2013)](http://www-bcf.usc.edu/~gareth/ISL/).

DDTBOX allows for performing k-fold cross-validation, with the number of folds determined by the user.
Generally, using 5 or 10 folds has been shown to work well in a wide variety of applications. 

Another important source of variability when using k-fold cross-validation is related to the allocation of data points to each of the k sets.
For example, the combination of data points that happen to be included in a certain set may increase or decrease classification performance by chance, when this set is used to train or test the classifier.
To help minimise this variability, DDTBOX can also perform repetitions of the k-fold cross-validation analyses, but with indepent allocations of data points to each of the k sets for each repetition.
The classification accuracy estimate is averaged over all cross-validation steps and analysis repetitions.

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
Each EEG data channel is assigned a feature weight based on the relevance of data in that channel for the SVM classification.
More information on how to analyse and interpret feature weights is provided in the [Feature Weights Analyses](https://github.com/DDTBOX/DDTBOX/wiki/Feature-Weights-Analyses) section.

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







