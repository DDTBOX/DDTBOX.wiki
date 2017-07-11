## What is DDTBOX, and what does it do?

The Decision Decoding ToolBOX (DDTBOX) performs multivariate pattern analyses (MVPA; including classification and regression analyses) on epoched data, such as EEG potential amplitudes or  independent component (IC) activations. 
DDTBOX can also be used with behavioural data that are time-locked to an event of interest (such as eye movements over the time course of a trial) or other types of EEG data (such as SSVEPs or results of time-frequency analyses).

DDTBOX performs multivariate pattern classification and regression on data from user-defined time windows within epoched datasets.
In classification analyses a classifier (e.g. a support vector machine) is trained to discriminate between two conditions of interest based on multivariate patterns in the data. 
The performance of this trained classifier is assessed by testing it's ability to correctly classify epochs from a separate test dataset.
Support vector regression works in a similar way, except that the classifier attempts to predict the value of a continuous or ordinal condition label (e.g. the reaction time for a given trial, or the subjective arousal rating of a stimulus) for each epoch in the training and test datasets.
For an example of this type of analysis please see [Bode et al. (2012)](https://doi.org/10.1523/JNEUROSCI.1708-12.2012).

DDTBOX offers a wide range of options for multivariate pattern analyses, as well as several methods for performing group-level analyses on classification/regression performance results.
These include:

- Extraction of SVM feature weights, including feature weight corrections as outlined in [Haufe et al., 2014](https://dx.doi.org/10.1016/j.neuroimage.2013.10.067).
- Decoding analyses using permuted condition labels to generate an 'empirical chance distribution'.
Testing against this distribution can protect against spurious results caused by biases in the training and test data.
- MVPA on spatial (across electrodes), temporal (across time) and spatiotemporal patterns of EEG data.
- Estimates of the population prevalence of decodable information and nonparametric decoding performance analyses as described in [Allefeld et al. (2016)](https://dx.doi.org/10.1016/j.neuroimage.2016.07.040).
- Standard and robust versions of t tests for classification/regression performance and feature weight analyses, as well as a variety of multiple comparisons correction methods.

For a general overview of the toolbox see our [BioRxiv preprint](http://www.biorxiv.org/content/early/2017/06/21/153189.1). 


## Downloading, installing and configuring DDTBOX

To use DDTBOX you first need to download the latest release from the Github repository [releases page](https://github.com/DDTBOX/DDTBOX/releases). After downloading, add the directory containing the DDTBOX code (and all subdirectories) to your list of directories in the MATLAB search path. If you don't know how to do this, please see this [MATLAB help page](http://mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html).


## Setting up LIBSVM and LIBLINEAR

LIBSVM (v3.17) and LIBLINEAR (v1.94) are used for support vector machine classification and regression in DDTBOX. 
These libraries, and the associated MATLAB executable (.mex) files, are included in DDTBOX official releases from v1.0 onwards.

If you would like to use different versions of these libraries you can download LIBSVM from the [LIBSVM Github releases page](https://github.com/cjlin1/libsvm/releases) and LIBLINEAR from the [LIBLINEAR Github releases page](https://github.com/cjlin1/liblinear/releases). 
More information on compiling these libraries can be found [here](https://github.com/DDTBOX/DDTBOX/wiki/Compiling-LIBSVM-And-LIBLINEAR).

LIBLINEAR typically performs support vector classification and regression much faster than LIBSVM, however LIBSVM offers some capabilities that are not available in LIBLINEAR. 
More information on the differences between LIBSVM and LIBLINEAR can be found [here](https://www.csie.ntu.edu.tw/~cjlin/liblinear/index.html).

Some versions of MATLAB (from 2013a onwards) include a function in the Statistics and Machine Learning Toolbox called `svmtrain.m`. 
DDTBOX calls a function in LIBSVM which is also named `svmtrain`.
On some computers MATLAB will try to call the `svmtrain` function from the MATLAB statistics and machine learning toolbox instead of the one from LIBSVM, causing MATLAB to crash while running decoding analyses in DDTBOX.

To fix this you can move the folder containing the LIBSVM function to the top of the MATLAB search path.
Click on the "Set Path" button under the "Home" tab which will load the list of MATLAB search paths.
Select the path ending with `DDTBOX/libsvm3.17/matlab/` and then click "Move to Top".
Remember to save your list of search paths if you will use DDTBOX decoding functions across multiple MATLAB sessions.

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/LIBSVM-matlab-path.png)