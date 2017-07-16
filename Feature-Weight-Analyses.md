## What are SVM feature weights?

SVM feature weights are measures of the relative importance of each feature for support vector classification or regression. 
For example, if we can successfully discriminate between two conditions using our classifiers on EEG data, then the feature weights can indicate which electrodes provide useful information for discriminating between these conditions.
When classifying different object categories (e.g. faces and chairs), we might expect large feature weights for electrodes over visual and inferior temporal areas.
If we are classifying motor responses (left vs. right hand response), we would instead expect to see large feature weights for electrodes over motor areas.
For some example analyses of feature weights derived from epoched EEG data see [Bode & Stahl (2014)](https://dx.doi.org/10.1016/j.biopsycho.2014.10.002) and [Chan et al. (2017)](https://dx.doi.org/10.1016/j.neurobiolaging.2017.03.011).

Feature weights are derived when training SVMs, and do not contain information about the decoding performance on the test data.
We typically analyse feature weights only for time windows at which we can find above-chance decoding performance, as feature weights are usually not meaningful if we cannot first identify different patterns of data across conditions of interest.

Feature weights are most easily interpretable when using linear classifiers as compared to nonlinear classifiers.
For more information on how to interpret feature weights, see [Haufe et al. (2014)](https://dx.doi.org/10.1016/j.neuroimage.2013.10.067).


## Group-level analyses of feature weights

DDTBOX offers analyses of feature weights derived using spatial and spatiotemporal decoding (but not temporal decoding).
For spatiotemporal decoding, feature weights are extracted at each channel for each timepoint in the decoding analysis time window. 
In group-level analyses the feature weights from spatiotemporal decoding are averaged over all timepoints within the analysis time window, to result in one feature weight per channel. 

For group-level analyses DDTBOX uses the absolute values of feature weights (i.e. negative feature weights are transformed to be positive). 
This is because features with both negative and positive feature weights are useful for the classifier.
For example, in support vector classification a positive feature weight for feature X may indicate that positive values of feature X are associated with condition A. 
A negative feature weight may instead indicate that low values of feature X are associated with condition B. 
In both cases, feature X contains information that can be used to discriminate between conditions.

The absolute feature weights (averaged over all cross-validation steps and decoding analysis repetitions) are then z-standardised (z-scored) across features to obtain a measure of the importance of each feature for decoding, relative to the other features.
Group-level t tests are performed on the z-standardised feature weights at each channel, to see if these are statistically significantly larger than zero.
Features correspond to EEG channels in DDTBOX, and so group-level analyses test for channels that have high feature weights relative to other channels across subjects.

Yuen's t (the robust version of the t test based on trimmed means) is also available for statistical testing of feature weights.

### Corrected and uncorrected feature weights

EEG or fMRI experiments typically analyse feature weights to infer the underlying neural sources that contribute to discriminable patterns of activity across conditions.
For example, if we can use MVPA to discriminate between two conditions using EEG data, we may want to analyse the feature weights in order to identify the channels at which the signal patterns are different across these conditions.

An important limitation of drawing inferences from analyses of feature weights derived directly from SVM classifiers (and many other methods such as LDA), is described by [Haufe et al. (2014)](https://dx.doi.org/10.1016/j.neuroimage.2013.10.067). 
They show that feature weights as derived from many classifiers are complicated functions of signal and noise components of the data (see also section 4 of [Hebart & Baker, 2017](http://www.biorxiv.org/content/early/2017/07/02/158493)). 

The first example in their paper clearly illustrates this point - a modified version of this example is given here.
Assume we are recording from two EEG channels, and classifying between two conditions of interest.
The first channel records a signal that differs between two conditions (such as a pattern of EEG activity), as well as some unrelated process with large amplitude (such as eyeblinks).
The second channel records only the activity associated with the eyeblinks. 

We train the classifier based on these data and derive a vector of feature weights with two elements (one per channel).
An optimal linear classifier will cancel out the eyeblink-related activity (i.e. the noise) across the two channels, in order to isolate the signal in the EEG activity that discriminates between the conditions.
This would result in a feature weights vector of approximately `[1, -1]`. 
Although it is only the first channel that contains a signal that can discriminate between the conditions, the second channel with the eyeblink activity is still assigned a large feature weight.

Using these 'uncorrected' feature weights, we can only infer that there are nonzero weights in some channels (indexing a combination of signal and noise), and that the signal of interest (the source of discriminable multivariate patterns) is present in at least one channel. 
In other words, we do not know which channels with nonzero feature weights contain the actual signal, and which channels contain the noise.
For Z-scored absolute feature weights in DDTBOX, large feature weights for channels indexing the noise components may also hinder detection of channels associated with the discriminable patterns, as the Z-standardisation would reduce the respective Z-scores of the latter channels.

A simple correction is proposed by Haufe et al. (and implemented in DDTBOX) which corrects these feature weights for the influence of the noise components. 
Using these corrected feature weights we can infer that channels with nonzero weights are those that contain the signal of interest. 
When performing feature weight analyses, we recommend to *always* use corrected feature weights, and to cite the [Haufe et al. (2014)](https://dx.doi.org/10.1016/j.neuroimage.2013.10.067) paper when doing so.

Here are some examples of corrected and uncorrected feature weights, derived from analyses on the same time windows.
It is easy to see that the noise components in uncorrected feature weights can have a substantial influence on the topography of the feature weights maps.

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/FWs-Corr-Uncorr.png)


## Corrections for multiple comparisons

DDTBOX offers a number of multiple comparisons corrections for feature weights analyses. 
For these analyses multiple comparisons are performed across all analysed channels within a single time window. 
DDTBOX does not correct for multiple comparisons across time windows.
These corrections are implemented in the included `multcomp` functions and are described in the [Correcting for Multiple Comparisons](https://github.com/DDTBOX/DDTBOX/wiki/Correcting-For-Multiple-Comparisons) page.
The cluster-based permutation test correction is not currently available, but will be added in a future release.

## Custom analyses of feature weights (advanced)

Feature weights results can easily be extracted for custom analyses. 
In the saved decoding results files the feature weights information is organised as described below.

- For uncorrected feature weights:
`RESULTS.feature_weights{1,1}{time window, cross-validation step, analysis repetition number}`

- For corrected feature weights:
`RESULTS.feature_weights_corrected{1,1}{time window, cross-validation step, analysis repetition number}`

Each entry in this second cell array includes a matrix that contains three feature vectors (rows). 

- The first row contains the number of each feature weight (spanning `1:n_feature_weights`). 
- The second row contains the signed values of each feature weight.
- The third row contains contains the absolute values of each feature weight (negative values changed to positive).

For spatial decoding results, there will be one element (feature weight) per channel.
For spatiotemporal decoding results, there will be one feature weight for each sample (timepoint) in each channel.
For example, with a decoding window spanning 10 samples, elements 1:10 will be the feature weights for each sample in channel 1, elements 11:20 will be feature weights for each sample in channel 2, and so on.
