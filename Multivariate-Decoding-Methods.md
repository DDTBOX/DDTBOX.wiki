DDTBox has several options for decoding epoched EEG data.
These options concern how the data is used for MVPA, as well as the choice of datasets used for training and testing the classifier.

## An introduction to MVPA in DDTBOX

There are many possible approaches to multivariate pattern classification, depending on your research questions of interest. 
This section gives an overview of the methods used by DDTBOX to discriminate between multivariate patterns of data that may differ between experimental conditions of interest.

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

### Feature weight extraction

DDTBox can extract feature weights from the SVM classification results.
Each EEG data channel is assigned a feature weight based on the importance of each channel for the SVM classification.
For more information on how to interpret feature weights see [Haufe et al. (2014)](http://www.sciencedirect.com/science/article/pii/S1053811913010914).

### Decoding using LibLINEAR (Advanced)

DDTBox also supports decoding with LibLINEAR, a toolbox related to LibSVM.
LibLINEAR does not have the full range of functionality of LibSVM, but is generally much faster.

To illustrate the increase in speed we ran the same decoding analyses using LibSVM and LibLINEAR.
*Describe the analysis parameters*
Total time to complete analyses using LibSVM was XXXXX.
The total time required using LibLINEAR was XXXXX.


### SVM Backend Options (Advanced)

DDTBox uses LibSVM and LibLINEAR for multivariate pattern classification and support-vector regression. 
LibSVM and LibLINEAR require input flags to specify the type of statistical model that will be used for decoding. 
We strongly recommend using the default flags unless you have a thorough understanding of support vector machines and LibSVM.
Do not change these parameters unless you really know what you are doing!!!

**LibSVM Flags**

For more information about LibSVM and the full list of libSVM flags see https://www.csie.ntu.edu.tw/~cjlin/libsvm/
 
The citation for LibSVM is Chih-Chung Chang and Chih-Jen Lin, LIBSVM : A library for support vector machines. ACM Transactions on Intelligent Systems and Technology, 2:27:1--27:27, 2011.
 
The following inputs are used as flags for LibSVM in DDTBox:

**-c** : Cost Parameter

**-s** SVM Type : set type of SVM

  0 -- C-Support Vector Classification
  
  1 -- nu-Support Vector Classification
  
  2 -- one-class SVM
  
  3 -- epsilon-Support Vector Regression
  
  4 -- nu-Support Vector Regression

**-t** Kernel Type : set type of kernel function

  0 -- linear: u' * v				Default kernel
  
  1 -- polynomial: (gamma * u' * v + coef0)^degree
  
  2 -- radial basis function: exp(-gamma * |u-v|^2)
  
  3 -- sigmoid: tanh(gamma * u' * v + coef0)
 

Additional flags can also be specified in the GUI and in the MATLAB scripts.


**LibLINEAR Flags**

For more information about LibLINEAR and the full list of LibLINEAR flags see https://www.csie.ntu.edu.tw/~cjlin/liblinear/

The citation for LibLINEAR is R.-E. Fan, K.-W. Chang, C.-J. Hsieh, X.-R. Wang, and C.-J. Lin. LIBLINEAR: A library for large linear classification Journal of Machine Learning Research 9(2008), 1871--1874.

The following inputs are used as flags for LibLINEAR in DDTBox:

**-c** cost : cost parameter

**-s** svm_type:

  0 -- L2-regularized logistic regression (primal)
  
  1 -- L2-regularized L2-loss support vector classification (dual)
  
  2 -- L2-regularized L2-loss support vector classification (primal)
  
  3 -- L2-regularized L1-loss support vector classification (dual)
  
  4 -- support vector classification by Crammer and Singer
  
  5 -- L1-regularized L2-loss support vector classification
  
  6 -- L1-regularized logistic regression
  
  7 -- L2-regularized logistic regression (dual)
  
  11 -- L2-regularized L2-loss support vector regression (primal)
  
  12 -- L2-regularized L2-loss support vector regression (dual)
  
  13 -- L2-regularized L1-loss support vector regression (dual)

**Default Flags for LibSVM and LibLINEAR**

The following settings are used as defaults in DDTBox:

Support Vector Classification with LibSVM - '-s 0 -t 0 -c 1'

Support Vector Regression with LibSVM - '-s 3 -t 0 -c 0.1'

Support Vector Regression (continuous) with LibSVM - '-s 3 -t 0 -c 0.1'

Support Vector Classification with LibLINEAR - '-s 2 -c 1'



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





