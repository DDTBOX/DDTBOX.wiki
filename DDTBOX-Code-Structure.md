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

All configuration settings (except for SVM backend flags) are defined in a script called `EXAMPLE_run_decoding_analyses` and passed to `decoding_erp` as a single structure named `cfg`. 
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















