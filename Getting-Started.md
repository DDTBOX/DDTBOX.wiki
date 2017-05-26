## What is DDTBOX, and what does it do?

The Decision Decoding ToolBOX (DDTBOX) performs multivariate pattern analyses (MVPA; such as classification and regression) on epoched data, such as EEG potential amplitudes or  independent component (IC) activations. 
DDTBOX can also be used with behavioural data that are time-locked to an event of interest (such as eye movements over the time course of a trial) or other types of EEG data (such as SSVEPs or results of time-frequency analyses).

DDTBOX performs multivariate pattern classification and regression on user-defined time windows within an epoch of data.
In classification analyses a classifier (e.g. a support vector machine) is trained to discriminate between two conditions of interest based on multivariate patterns in the data. 
The performance of this trained classifier is assessed by testing it's ability to correctly classify epochs from a separate test dataset.
Support vector regression works in a similar way, except that the classifier must attempt to correctly predict the value of a continous or ordinal condition label (e.g. reaction time for a trial) for each epoch in the training and test datasets.

DDTBOX offers a wide range of options for performing MVPA, as well as several methods for performing group-level analyses on classification/regression performance results.
These include:

- SVM feature weights extraction, including feature weights corrections as outlined in [Haufe et al., 2014](dx.doi.org/10.1016/j.neuroimage.2013.10.067).
- Decoding with shuffled condition labels to provide an 'empirical chance distribution', which can protect against spurious results caused by biases in the training and test data (for example imbalances in the numbers of epochs in each condition).
- MVPA on spatial (across electrodes), temporal (across time) and spatiotemporal patterns of EEG and other data.
- Population effect prevalence estimates from group-level analyses of classification/regression performance.
- Standard and robust versions of t tests for classification/regression performance and feature weights analyses, as well as a variety of multiple comparisons correction methods.


## Downloading, installing and configuring DDTBox

To use DDTBOX you first need to download an official release version from the Github repository [releases page](https://github.com/DDTBOX/DDTBOX/releases). After downloading, add the directory containing the DDTBOX code (and all subdirectories) to your list of directories in the MATLAB search path. If you don't know how to do this, please see this this [MATLAB help page](http://au.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html).


## Setting up LIBSVM and LIBLINEAR

LIBSVM and LIBLINEAR are used for support vector machine classification and regression in DDTBOX. 
These libraries, and the associated MATLAB executable (.mex) files, are included in DDTBOX official releases from v1.0 onwards.

If you would like to use a different version of these libraries to those provided with DDTBOX, you can download LIBSVM from the [LIBSVM Github releases page](https://github.com/cjlin1/libsvm/releases) and LIBLINEAR from the [LIBLINEAR Github releases page](https://github.com/cjlin1/liblinear/releases). 
More information on compiling these libraries can be found [here](https://github.com/DDTBOX/DDTBOX/wiki/Compiling-LIBSVM-And-LIBLINEAR).

LIBLINEAR often performs support vector classification and regression much faster than LIBSVM, however LIBSVM offers some capabilities that are not available in LIBLINEAR. 
More information on the differences between LIBSVM and LIBLINEAR can be found [here](https://www.csie.ntu.edu.tw/~cjlin/liblinear/index.html).

Some versions of MATLAB (from 2013a onwards) include a function in the Statistics and Machine Learning Toolbox called `svmtrain.m`. 
DDTBOX calls a function in LIBSVM which is also named svmtrain.
On some computers MATLAB will try to call the `svmtrain` function from the MATLAB statistics and machine learning toolbox instead of the one from LIBSVM, causing MATLAB to crash while running decoding analyses.

To fix this you can move the folder containing the LIBSVM function to the top of the MATLAB search path.
Click on the "Set Path" button under the "Home" tab which will load the list of MATLAB search paths.
Select the path ending with `DDTBOX/libsvm3.17/matlab/` and then click "Move to Top".
Remember to save your search paths if you will use DDTBOX decoding functions across multiple sessions.

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/LIBSVM-matlab-path.png)