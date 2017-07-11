
## The decoding configuration script

DDTBOX uses a configuration script to organise and define all settings for decoding analyses. 
All settings are stored in a MATLAB structure called `cfg` and then passed to the function `decoding_erp`.
The `cfg` structure is saved in a .mat file with the decoding results for each participant.
This means that each single-subject decoding results file contains a record of how the analysis was configured.

An example configuration script called `EXAMPLE_run_decoding_analyses.m` is provided with DDTBOX. 
This script lists all configurable parameters, and provides brief explanations of each one. 
Running this script will set all decoding configuration parameters, copy them into the `cfg` structure, and then run decoding analyses for all selected subjects.
You can also rename, copy or modify this script for your own experiments. 


## List of configurable settings for decoding

The decoding configuration script is divided into several sections, each containing a list of configurable settings. 
Each section is described below.
For an example of how these settings are defined see the [decoding tutorial configuration script](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-Config-Scripts/FLANKER_run_decoding_analyses.m).

It is important to note that there are no default settings in DDTBOX - the values of all settings should be considered when planning your decoding analyses.

---

### Selecting subjects and discrimination groups for decoding

Here you can select which subjects to run and which discrimination groups (dcgs) to use for decoding.
Discrimination groups are sets of conditions specified for training and testing the SVM classification or regression model, and are explained in the section below on defining discrimination groups.
You can also select whether to use cross-decoding, where the classifier is trained on data from conditions defined in one discrimination group, and tested on data from conditions in a different discrimination group.

#### Adjustable settings

- `sbj_todo` --- Select which subject datasets to decode. Each subject number corresponds to an entry in the `sbj_code` array (the list of single-subject EEG data files). For example, if `sbj_todo = [2:3]` then DDTBOX will perform decoding analyses using the data files specified in the second and third entries of `sbj_code`.

- `dcgs_for_analyses` --- Select the discrimination group(s) for decoding analyses. This is organised as a cell array, allowing you to run multiple decoding analyses sequentially (with the discrimination groups for each analysis defined as the entries in each cell). If you are using cross-condition decoding then you can enter a vector of two discrimination groups within a cell. 

For example, if you wish to run one analysis using dcg 3, and then another using dcg 5, then enter:

```
dcgs_for_analyses{1} = [3];
dcgs_for_analyses{2} = [5];
```

If you wish to perform cross-decoding using dcg 1 for training and dcg 2 for testing:

```
dcgs_for_analyses{1} = [1, 2];
```

- `cross` --- Select whether to perform cross-decoding. If enabled, DDTBOX will use data from the first discrimination group for training, and data from the second discrimination group for testing the classifier.

---

### Filepaths and locations of subject datasets

In DDTBOX single subject datasets are stored within the base directory `bdir`, whereas decoding results are stored in a separate output directory called `output_dir`. 
Filepaths of single subject EEG data files (relative to the base directory) are stored in an array called `sbj_code`. 
Each of these data files should contain an array of EEG data, as described in the section on [preparing epoched data for decoding](https://github.com/DDTBOX/DDTBOX/wiki/Preparing-Your-Data-For-Analyses-In-DDTBOX#structure-of-epoched-data-used-by-ddtbox). 
The array name should match the name defined in `data_struct_name`.

#### Adjustable settings

- `study_name` --- The name of your experiment. Saved decoding results files will include the study name as a prefix.

- `bdir` --- Base directory path (where single subject EEG datasets and channel locations information will be stored)

- `output_dir` --- Output directory (where decoding results will be saved)

- `sbj_code` --- Filepaths of single subject datasets (relative to the base directory)

- `data_struct_name` --- MATLAB workspace name for single subject data arrays and structures. The default is `eeg_sorted_cond`

---

### EEG dataset information 

This section contains information about the EEG data, such as the number of channels and the sampling rate.
You can also specify the time of the event (e.g. stimulus onset or behavioural response) relative to the beginning of the epoch, which is used for annotating plots of single-subject decoding accuracy results.

Channel locations information is required when plotting results of temporal decoding analyses (as these plots are heat maps of decoding performance at different locations on the scalp).

#### Adjustable settings

- `nchannels` --- Number of channels in the EEG dataset

- `sampling_rate` --- The data sampling rate in Hz

- `pointzero` --- Corresponds to the time of the event of interest relative to the pre-event baseline (in ms). For example, if using events time-locked to the onset of a stimulus and a 200ms prestimulus baseline, the value of this variable would be 200.

- `channel_names_file` --- The name of the .mat file containing channel names and locations (for plotting of single-subject temporal decoding results)

- `channellocs` --- The path of the directory containing the channel information file

---

### Condition and discriminaton group (dcg) information

Single subject data arrays in DDTBOX contain one or more conditions.
Each condition corresponds to a column in the array, as explained in the section on [preparing your data for decoding analyses](https://github.com/DDTBOX/DDTBOX/wiki/Preparing-Your-Data-For-Analyses-In-DDTBOX).
We assign a name or label to each condition in `cond_labels`. 
For example, if we sorted our data by task responses then the names of the first and second conditions might be 'correct responses' and 'error responses'.

Discrimination groups (dcgs) are used to specify which conditions to use for decoding analyses.
We can define multiple dcgs for the same dataset; each dcg is stored in a separate entry of the `dcg` array.

When performing SVM classification, we train our classifier to discriminate between two or more conditions. 
Accordingly, we need to enter a vector of two or more condition numbers for each classification dcg. 

When performing support vector regression we only have one condition (set of data) and are trying to predict the values of labels associated with each exemplar (i.e. each epoch of data).
In this case, the discrimination group will only include the condition number for one condition.

When performing support vector regression we also need to specify the set of condition labels to use for each dcg.
An SVR condition labels array contains multiple cells, each with a vector of condition labels for each trial.
We can assign different SVR condition labels to each discrimination group.

#### Adjustable settings

- `cond_labels` --- This array stores the names of each condition that you will use for classification or regression. Each number corresponds to a column of the data array used for decoding. For example, data from condition 1 or `cond_labels{1}` is stored in the first column of `eeg_sorted_cond`.

For example:

```
cond_labels{1} = 'condition_A';
cond_labels{2} = 'condition_B';
cond_labels{3} = 'condition_C';
cond_labels{4} = 'condition_D';
```

- `dcg` --- Discrimination groups are defined here. Each entry in this array contains a vector of two or more numbers corresponding to the conditions to be discriminated between. For example, `dcg{1} = [1, 2]` means that condition numbers 1 and 2 will be compared for discrimination group 1.

- `dcg_labels` --- This array stores the name/label of each discrimination group. For example, if dcg{1} compares correct and incorrect task responses, then we may set `dcg_labels{1} = 'correct vs. incorrect'`.

- `svr_cond_labels` --- This array denotes the set of condition labels to use with each discrimination group when performing SVR. For example, if we wish to use condition labels from the second cell of the SVR labels array for dcg 1, then we set `svr_cond_labels{1} = [2]`

---

### Multivariate classification/regression parameters

DDTBOX offers a range of options for running MVPA.
The methods associated with each of these options are described in the previous section on [multivariate decoding methods in DDTBOX](https://github.com/DDTBOX/DDTBOX/wiki/Multivariate-Decoding-Methods).

#### Adjustable settings

- `analysis_mode` --- Select whether to perform support vector machine classification or support vector regression. If performing classification, you can choose whether to use LIBSVM or LIBLINEAR.

- `stmode` --- Select whether to perform spatial, temporal or spatiotemporal decoding

- `avmode` --- Choose whether to use run-averaged or single trial data for decoding

- `window_width_ms` --- The width of the sliding analysis window in milliseconds

- `step_width_ms` --- The step size with which the sliding analysis window is moved through the epoch

- `zscore_convert` --- Select whether to convert data to z-scores before decoding

- `cross_val_steps` - The number of cross-validation steps to use for single-trial decoding.

- `n_rep_cross_val` --- The number of repetitions of the entire cross-validated analysis to perform. In each repetition the trials assigned to each cross-validation set will be randomly assigned.

- `perm_test` --- Select whether to also run decoding analyses using permuted (randomly-shuffled) condition labels.

- `permut_rep` --- The number of repetitions of the permutation analyses to perform. In each repetition the trials assigned to each cross-validation set will be randomly assigned.

- `feat_weights_mode` --- Select whether to extract feature weights. If selected, both corrected and uncorrected feature weights will be extracted.

- `display_on` --- Select whether to display decoding results for individual subjects. 

- `perm_disp` --- Select whether to also display the results of permutation decoding analyses (with randomly-shuffled labels) in the individual subject plots.


## SVM Backend Flags (Advanced)

DDTBox uses LIBSVM and LIBLINEAR for multivariate pattern classification and support-vector regression. 
LIBSVM and LIBLINEAR require input flags to specify the type of statistical model that will be used for decoding.
These flags are not set in the decoding configuration script, but are instead defined in the `decoding_erp.m` function.
More information on these input flags can be found in the [DDTBOX backends](https://github.com/DDTBOX/DDTBOX/wiki/Backends) section.

We strongly recommend using the default flags unless you have a thorough understanding of support vector machines and how they are implemented in LIBSVM.
Do not change these flags unless you really know what you are doing!!!
