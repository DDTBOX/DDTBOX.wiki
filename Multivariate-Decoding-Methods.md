## An overview of MVPA methods in DDTBOX

There are many different methods available for multivariate pattern classification and regression, depending on your research questions of interest. 
This section gives an overview of the methods used in DDTBOX to discriminate between multivariate patterns of data that may differ between experimental conditions.
Some published examples of applying MVPA to EEG data using the approaches described below can be found in the [MVPA Resources and Advice](https://github.com/DDTBOX/DDTBOX/wiki/MVPA-Resources-and-Advice) section.


### Supervised learning

DDTBOX uses an approach known as supervised learning to perform MVPA. 
Supervised learning involves presenting a number of examplars from different categories to a classifier, in order to build a statistical model or decision rule that can discriminate between these categories. 
For example, in an experiment we could present images of faces and images of chairs to a participant.
EEG responses to faces could be labeled as belonging to category A, whereas responses to chairs would be labeled as belonging to category B.
Once the classifier has been given a number of these EEG data examples (known as exemplars) associated with each category, it will create a rule for distinguishing between categories A and B based on patterns of EEG data. 

To test the predictive performance of the trained classifier, we then present to the classifier a number of exemplars without their category labels.
The classifier then must try to assign these exemplars to the correct categories based on the patterns of EEG data.
Because we (but not the trained classifier) know the actual categories associated with these exemplars, we can evaluate the accuracy of the classifier based on how many of these exemplars were classified as belonging to the correct category.  

The same process can also be done in a regression context, to predict values of a variable that may vary from trial to trial (such as reaction time or the luminance of a stimulus image).

### Support vector machine (SVM) classification

The current version of DDTBOX uses support vector machines (SVMs) for classification and regression.
For a clear and accessible introduction to using support vector machines for classification and regression see the book by [James, Witten, Hastie & Tibshirani (2013)](http://www-bcf.usc.edu/~gareth/ISL/).
How SVMs are used in DDTBOX is briefly described below.

SVMs were designed for discriminating between two categries (i.e. two classes) at a time, which is reflected in how SVMs perform classification.
The classifier is first trained through supervised learning, in which multiple examples of data from each class are used to create a decision rule for distinguishing between the categories. 
At this point the classifier 'knows' which sets of data belong to which categories (which is not the case when we test the performance of the classifier later).

The types of data used in EEG-based classification (and in most machine learning problems) usually have a large number of **features** or dimensions.
In the faces vs. chairs classification example described above we might use the amplitudes at each electrode at a certain timepoint from stimulus onset to train the classifier.
In this case the amplitude at each electrode is a different 'feature' of the data.

We can represent the combination of these amplitude values as a vector with *n* dimensions, to form a set of coordinates.
If we are using amplitudes from only two electrodes (i.e. two features), then we can represent each data point as a set of X and Y coordinates.
X is the value of feature 1, and Y is the value of feature 2.
If we are using 3 electrodes, then each data point could be represented as a coordinate in 3-dimensional space. 
The same idea applies to using a larger number of features, for example 128, although it is very difficult to visualise a 128-dimensional space!
In all of these cases the **vectors** in SVM are the coordinates in multidimensional space, relative to a point which has a value of zero in all dimensions. 

After being given the training data and the associated category labels the SVM computes a **decision boundary**.
Data points that lie on one side of the decision boundary are classified as belonging to one category, and data points that lie on the other side are classified as belonging to the other category.
In our two-dimensional example this decision boundary would be a line (as in the figure below), in our 3-dimensional example it would be a plane, and in higher dimensions it is called a **hyperplane**. 

The decision boundary is created by finding the line that maximally separates the data points belonging to each category.
This is done by finding the line that is the furthest from the closest data points belonging to each category.
The distance between the decision boundary and the closest points is known as the **margin**, and SVMs attempt to maximise this margin to maximise the separability of the two categories.
Since we often work with high-dimensional data when using SVMs, the decision boundary is often called the **maximal margin hyperplane**.

Importantly, only the closest points to the decision boundary are used to determine the margins (and how the decision boundary itself is formed).
These data points are known as **support vectors**.
If any of these data points were moved then the decision boundary would also be shifted.
In contrast, the decision boundary is unaffected by values of any data points that are not the support vectors; these could be changed without any influence on how the decision boundary (unless they move close enough to the decision boundary to become support vectors themselves).

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/SVM-Example.png)

In the figure above we can see that categories A and B would not easily be separated if the decision rule was derived using the X or Y coordinates alone (i.e. using a univariate approach).
It is the combinations of X and Y values that are the best indicators of category membership.

In many cases, we cannot completely separate data points from each category.
Noise or other sources of variance could lead to some data points in associated with Category A having very similar coordinates to data points typically found in category B. 
SVMs can still form a decision boundary by allowing some training obervations to be on the wrong side of this boundary (i.e. misclassified). 
We can set a tolerance for the extent of misclassification that we will accept in the training data (this is controlled by the C parameter in LIBSVM and LIBLINEAR).
This type of SVM is known as a **soft margin classifier**.
In this case the misclassified training data points are also support vectors, since they influence how the decision boundary is formed.

Finally, the decision rule created using the training data is used to classify a separate set of data (known as the test dataset). 
The classifier is not given the category labels for this dataset, and must predict them using the decision rule for each data point.

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/SVM-Testing-Example.png)

The accuracy of the classifier (applied to the test dataset) is defined as the percentage of times the classifier predicted the correct category based on the patterns of EEG data (or any other data type that you may use).
For two classes/categories, when there are no consistent patterns that discriminate between the classes the classifier should achieve a classification accuracy of 50% (i.e. theoretical chance level). 
In other words, the classifier cannot pick up on any useful information for discriminating the categories, but can still predict the correct category 50% of the time even when arbitrarily selecting categories for each data point.

For situations with more than two classes the theoretical chance level (in percent) is 100 divided by the number of classes.
For example, in three-class classification situations the theoretical chance level is 33.3%, for four-class situations it is 25%, etc.

### Classification using more than 2 categories

In DDTBOX classification involving more than 2 categories is performed using the 'all pairs' method.
The method is as follows:

A classifier is tested on each pair of categories (e.g. for 3 categories we compare A vs. B, A vs. C, and B vs. C). 
The predicted category label is that which was chosen most often across comparisons.
For example, with 3 categories, let's say that category A was chosen when testing against both B and C, and that category B was chosen over category C. Category A has two votes, category B has one vote, and category C has zero votes (as it was never chosen by the classifier). 
Category A is the winner overall, and so the classifier decides that this exemplar belongs to category A.

Sometimes there will be tied values across categories. 
For example, with 4 categories it is possible that 2 categories will be chosen an equal number of times.
In this case, the decision values output by LIBSVM or LIBLINEAR are used to choose a winner among these tied categories.
The decision values are typically larger for test data points that are further from the decision boundary.
The category with a the largest summed decision values (summed over instances in which each tied category was selected by the classifer in a 2-category comparison) is declared the winner, and selected by the classifier as the category of that test data point. 


### Support vector regression (SVR)

SVMs can also be used to predict continuous or ordinary category labels, for example the response time in a given trial or the subjective arousal rating of a stimulus.
This approach is known as **Support Vector Regression** (SVR).

SVR is based on a different method to SVM classification, and is most easily understood in relation to linear regression.
For a more information on SVR and how it relates to linear regression see chapter 12 of [Hastie, Tibshirani & Friedman (2009)](https://statweb.stanford.edu/~tibs/ElemStatLearn/).
This excellent machine learning textbook can be freely downloaded from the website of the authors.

In linear regression we often use a quadratic error function to calculate a regression line (i.e. we minimise the sum of squared differences between the data points and the values predicted by the regression line).
However there are many other error functions that we could use. 
For example, we could calculate the regression line by minimising the absolute (i.e. not squared) differences between the data points and predicted values (i.e. the absolute-difference error function).
Some widely-used error functions behave differently based on the distance of data points from the regression line, such as Huber's psi.
These more complex error functions can have desirable properties.
For example, Huber's psi acts to reduce the influence of data points with relatively large error terms and so can minimise the effects of outliers.

Support vector regression as implemented in DDTBOX uses an error function in which data points with small residuals (i.e. small differences between the data points and regression line) are ignored; only data points with relatively large error terms are used to estimate the regression line (see p435 of [Hastie et al., 2009](https://statweb.stanford.edu/~tibs/ElemStatLearn/) and the figure below).

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/SVR-Loss-Functions.png)

More specifically, residuals smaller than a prespecified epsilon value are ignored, and residuals larger than the epsilon value have an error term of `absolute error - epsilon`.
This is known as the **epsilon-insensitive error function**. 
This error function is similar to the absolute-difference error function, but with each error term reduced by epsilon and any resulting negative error values adjusted to zero.
In the case of support vector regression the 'larger-than-epsilon error' data points are the **support vectors**, as changing the values of these points will change the slope of the regression line.

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/SVR-Example.png)

The definition of support vectors in SVR differs to that of support vector classification, however both types of support vectors share that they are typically those that are the hardest to confidently classify (i.e. they are the closest points to the decision boundary) or the hardest to predict (i.e. the points that are the farthest away from the predictions defined by the regression line).

In DDTBOX values of a continuous or ordinal variable are used as condition labels associated with each data exemplar to form a regression model. 
This model predicts the values of condition labels based on multivariate patterns of EEG data.

This regression line is then used to predict the labels (i.e. values of the same variable) of a separate set of data (the test dataset).
It is usually very difficult to predict the exact values of continuous variables (as regression models always have some error in their predictions).
Consequently, the performance of SVR is assessed by correlating the predicted label values for each data point in the test data with the actual label values.
Positive correlations between predicted and actual label values indicates that the SVR method has identified a relationship between the values of the labels and the patterns of multivariate data.

Finally, these correlation coefficients are Fisher Z-transformed so that they can be used in further statistical analyses.
Please note that Fisher Z-transformation is a different procedure to Z-scoring.


## Decoding approaches for EEG data

There are three main decoding approaches available in DDTBOX: spatial, temporal and spatiotemporal decoding. 
These differ with respect to the features used for classification and regression.
Examples of each decoding approach are shown in the figure below.

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/Decoding-Approaches.jpg)

### Spatial decoding

Spatial decoding involves performing MVPA on patterns of EEG potential amplitudes across electrodes, averaged over the time window of interest.
In other words, the mean amplitude of the signal (averaged over the decoding time window) is calculated for each electrode. 

The features in this decoding approach are the average potential amplitudes within a time window at each electrode. 
For example, if decoding using 64-channel EEG then there will be 64 features used for analyses (i.e. 64 dimensions in the dataset).


### Temporal decoding

Temporal decoding involves performing MVPA on patterns of EEG potential amplitudes at each time point within a time window of interest.
A separate decoding analysis is done for each electrode.
The features in this decoding approach are the potential amplitudes at each time point for a given electrode.
For example, if there are 10 samples within the time window of interest then there will be 10 features used for analyses (i.e. 10 dimensions in the dataset).


### Spatiotemporal decoding

Spatiotemporal decoding involves performing MVPA on patterns of potential amplitudes at each time point within a time window of interest, across all electrodes included in the analysis.
This is similar to temporal decoding, except that data from all electrodes are used to train and test the classifier (instead of one electrode in each analysis).
The features in this decoding approach are the potential amplitudes at each time point, for each electrode included in the analysis.
For example, if there are 10 timepoints within the time window of interest and 64 channels, then there will be 640 features used for analyses (i.e. 640 dimensions in the dataset).


### Cross-validation

In many machine learning applications a classifier is trained on a set of data (the training set), and is then tested on a separate set of data (the test set).
For example, we could split all of our EEG epochs into two sets.
We would train the classifier on one set, and then use this trained classifier to predict the category membership of each epoch in the test set.
The resulting classification accuracy is the proportion of correctly-classified epochs in the test set.

If there is a very large amount of data available, then splitting data into two sets may be a satisfactory way to test the performance of a classifier.
However, neuroimaging datasets are usually very small, with only tens or hundreds of exemplars available per category.
With small amounts of data the rule that the trained classifier uses to distinguish between categories can be greatly affected by which data happens to be used for training.
For example, say we have 50 data points per category (for categories A and B).
We train the classifier on the first 25 data points from A and B, and we then train a separate classifier based on data points 26-50 from A and B. 
These two trained classifiers may produce very different decision rules for distinguishing between categories A and B. 
This is because when there is a small sample size each datapoint has a large influence on the decision rule created to distinguish between categories.
By extension, any noise or random variability present in these data points will also influence how the classifier forms its decision rule.
This can result in highly variable classification accuracy results, depending on which data are used for training and testing the classifier.

A more stable estimate of classification accuracy can be achieved by performing **k-fold cross-validation**.
This involves first splitting the entire dataset into *k* sets.
For example, for 5-fold cross validation 20% of the data from each category are assigned to each of 5 sets (as in the figure below).
Data from the first 4 sets are used to train the classifier, and the 5th set is used to test the classifier. 
This procedure is performed *k* times, but with a different set of data used for testing the classifier each time.
Classification accuracy percentages are then averaged over the *k* analyses, to produce a single classification accuracy score.

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/Crossval-Procedure.png)

This approach minimises the influence of individual data points in the training and test set, while still retaining a lot of data to train the classifier for each cross-validation fold. 
DDTBOX allows for performing k-fold cross-validation, with the number of folds determined by the user.
Generally, using 5 or 10 folds has been shown to work well in a wide variety of applications. 
For further discussion and some theoretical motivations for the cross-validation procedure see [James, Witten, Hastie & Tibshirani (2013)](http://www-bcf.usc.edu/~gareth/ISL/).

Another important source of variability when using k-fold cross-validation is related to the allocation of data points to each of the *k* sets.
For example, the combination of data points that happen to be included in a certain set may increase or decrease classification performance by chance, when this set is used to train or test the classifier.
To help minimise this variability, DDTBOX can also perform repetitions of the k-fold cross-validation analyses, but with independent allocations of data points to each of the *k* sets for each analysis repetition.
The classification accuracy estimate is calculated as the average over all cross-validation steps and analysis repetitions.

### Cross-decoding

Cross-condition decoding allows you to train the classifier on one set of data and then test the classifier on a separate set of data.
In the figure below, a classifier is trained using data from categories A and B, in order to see if the same decision rule can distinguish between categories C and D.
This approach can be useful to determine whether any observed multivariate pattern differences between experimental conditions are stable across different stimuli, settings or tasks.
For example, cross-decoding can be used to test whether differences in multivariate patterns evoked by different object categories (such as faces and chairs) are stable across different experimental tasks.

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/Cross-Decoding-Example.png)

### Permuted-labels decoding

Permuted-labels decoding is performed in the same way as the MVPA methods described above, but with the category labels randomly-assigned to each exemplar. 
Permuted-labels decoding can be used to estimate a distribution for the null hypothesis (in this case the null hypothesis is that the data patterns associated with each category are exchangeable).
This approach is similar to the null distribution estimated using permutation tests in univariate analyses.

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/Permuted-Labels-Example.png)

### Extraction of feature weights

DDTBOX can extract feature weights from trained SVM classification models.
Each EEG data channel is assigned a feature weight based on the relevance of data in that channel for creating the decision rule.
More information on how to analyse and interpret feature weights is provided in the [Feature Weights Analyses](https://github.com/DDTBOX/DDTBOX/wiki/Feature-Weights-Analyses) section.

DDTBOX offers feature weights extraction for spatial and spatiotemporal decoding (but not currently for temporal decoding).
For spatiotemporal decoding the feature weights are derived for each channel/timepoint combination within each analysis time window. 
In group-level analyses the feature weights from spatiotemporal decoding are averaged over all timepoints within each analysis time window, to result in one feature weight per channel. 

When extracting feature weights, DDTBOX automatically calculates and stores feature weights corrected according to the method in [Haufe et al. (2014)](dx.doi.org/10.1016/j.neuroimage.2013.10.067); uncorrected feature weights are also calculated and stored.
The difference between corrected and uncorrected feature weights is explained in their paper, and also in the [Analysing Decoding Results](https://github.com/DDTBOX/DDTBOX/wiki/Analysing-Decoding-Results#corrected-and-uncorrected-feature-weights) section of this wiki.

### MVPA on Z-scored data

For some analyses it can be useful to convert the EEG or other data into Z-scores before running MVPA.
This can be useful for identifying patterns across sensors and/or time that are independent of overall amplitude differences across categories.
Z-scoring can also be useful for cross-condition classification (training on one set of data and testing on another set of data) when the absolute amplitudes of the event-related potentials differ across the datasets.
For example, if the event-related potentials are more positive overall in the training data than the test data, then this amplitude difference can cause problems for a linear classifier.
Z-scoring is a way to remove this net amplitude difference and so may help the classifiers attain a higher decoding accuracy in these situations.

The way in which data are converted into z-scores depends on the analysis type:

**Spatial decoding**: Data are z-scored across electrodes for each time window.

**Temporal decoding**: Data are z-scored across time-points for each individual electrode.

**Spatio-temporal decoding**: Data are z-scored across time-points for each individual electrode.