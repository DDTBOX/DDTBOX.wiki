This page describes the broad structure of the DDTBOX code.
The information below may be useful for those who plan to contribute to DDTBOX or modify the code for nonstandard analyses. 

DDTBOX contains two groups of functions, as described in each section below:

- Functions associated with performing multivariate pattern classification/regression
- Functions that organise, analyse and plot group-level decoding results

In each diagram, the red arrows show the path of input arguments to each function; red variable names are the input arguments for that function, as defined in the function header.
Blue arrows and variable names are the output arguments (i.e. the variables/structures returned when calling that function).
The order in which functions are called generally proceeds from top (first) to bottom (last).
For example, in the decoding/MVPA functions section `EXAMPLE_run_decoding_analyses` or the EEGLAB plugin functions are called first, followed by `decoding_erp` which then calls `prepare_my_vectors_erp`. 
The function `display_indiv_results` is called last. 

## Decoding/MVPA functions

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/DDTBOX-Structure-Decoding.png)

Configuration settings for decoding (except for SVM backend flags) are defined in a script called `EXAMPLE_run_decoding_analyses` and passed to `decoding_erp` as a single structure named `cfg`. 
Note that the name of this configuration script can be changed without affecting the functionality of DDTBOX. 
Alternatively, `decoding_erp` is called by an EEGLAB plugin function; in this case all configuration settings are defined by the user in EEGLAB. 

The function `decoding_erp` loads the relevant dataset and organises the data for decoding, including the allocation of training and test set data for each cross-validation step. 
For each decoding analysis this function passes a training and test dataset to `prepare_my_vectors_erp`, which sorts these datasets into vectors for LibSVM and LibLINEAR. 
`prepare_my_vectors_erp` then calls `do_my_classification`, which trains and tests the classifiers and calculates the observed classification accuracy. 
`prepare_my_vectors_erp` receives this output and saves the classification accuracy scores and feature weights for each decoding analysis. 
After classifier training and testing is complete, `prepare_my_vectors_erp` returns the RESULTS structure (containing classifier accuracy and feature weights results) to `decoding_erp`. 
The function `decoding_erp` then calculates the average decoding accuracy for each time window, saves the `cfg` and `RESULTS` structures to a .mat file, and displays the averaged single subject classification accuracy scores.


<br/>

## Group-level analysis functions

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/DDTBOX-Structure-Group-Analyses.png)

Group-level analysis settings are defined in `EXAMPLE_analyse_decoding_results` or in an EEGLab plugin function.
These settings are stored in the `ANALYSIS` structure and passed to `analyse_decoding_erp`.
The `ANALYSIS` structure contains the results of all group-level analyses, as well as all analysis settings.
The file name of `EXAMPLE_analyse_decoding_results` can be changed without affecting the functionality of DDTBOX. 
The function `analyse_decoding_erp` sorts the classification accuracy and feature weights data for group-level analyses. 

Depending on the group-level analysis method chosen, either `min_statistic_classifier_accuracies` or `t_tests_classifier_accuracies` is called. 
For all analyses, the group-level statistical outputs are saved back into the `ANALYSIS` structure.
The function `min_statistic_classifier_accuracies` organises the group classification accuracy data for analyses in `allefeld_algorithm`. 
Results and analysis parameters from `allefeld_algorithm` are copied into the ANALYSIS structure. 
Multiple comparisons corrections are handled within the `allefeld_algorithm` function, using the method provided by Allefeld and colleagues.
If the user has instead chosen to use t tests, the function `t_tests_classifier_accuracies` is called. 
When using Student's paired-samples t tests MATLAB's `ttest` function is called (`ttest` is part of the MATLAB statistics toolbox). 
When using Yuen's t (a robust alternative to the paired-samples t test), the function `yuend_ttest` is called instead.
Multiple comparisons corrections within `t_tests_classifier_accuracies` are performed by calling on the `multcomp` functions. 

Feature weights are then analysed (if selected by the user) by calling `analyse_feature_weights_erp`. 
This function sorts the feature weights data for analyses, converts feature weights into z-scores, and averages feature weights scores over the selected time windows. 
Single sample t tests are performed on z-scored feature weights by calling `ttest` or `yuend_ttest`, and corrections for multiple comparisons performed by calling one of the `multcomp` functions.
The function `analyse_feature_weights_erp` then plots group-level feature weights results for all time windows selected by the user.

After all analyses have been completed, the function `analyse_decoding_erp` saves the `ANALYSIS` structure containing all analysis settings and results, and then plots the group level classification accuracy results.
  












