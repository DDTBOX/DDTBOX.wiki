## What is DDTBOX, and what does it do?

_Include an overview of DDTBOX and a broad coverage of the features included in this toolbox, and the types of analyses that are available. These will be expanded upon in the later sections._


## Downloading, installing and configuring DDTBox

DDTBOX can be used as a standalone toolbox, as well as a plugin for the popular EEG data processing toolbox [EEGLab](https://sccn.ucsd.edu/eeglab/). 
The setup process is slightly different depending on whether you want to use DDTBOX as an EEGLAB plugin. 

In both cases, you first need to download a copy of DDTBOX from the Github repository [releases page](https://github.com/DDTBOX/DDTBOX/releases). 

### To use DDTBOX as a standalone toolbox

Add the directory containing the DDTBOX code (and all subdirectories) to your list of directories in the MATLAB search path. If you don't know how to do this, please see this this [MATLAB help page](http://au.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html).

### To use DDTBox as an EEGLab plugin

Copy the directory containing DDTBOX code into the **plugins** directory in EEGLab (EEGLab/plugins).
When you initialise EEGLab in MATLAB the DDTBox plugin should automatically load, and can then be found in the **Tools** menu of the EEGLab GUI.

## Setting up LIBSVM and LIBLINEAR

LIBSVM and LIBLINEAR are used for support vector machine classification and regression in DDTBOX. 
These libraries, and the associated MATLAB executable (.mex) files, are included in DDTBOX official releases from v1.0 onwards.

If you would like to use a different version of these libraries to those provided with DDTBOX, you can download LIBSVM from the [LIBSVM Github releases page](https://github.com/cjlin1/libsvm/releases) and LIBLINEAR from the [LIBLINEAR Github releases page](https://github.com/cjlin1/liblinear/releases). More information on compiling these libraries can be found [here](https://github.com/DDTBOX/DDTBOX/wiki/Compiling-LIBSVM-And-LIBLINEAR).

LIBLINEAR often performs support vector classification and regression much faster than LIBSVM, however LIBSVM offers some capabilities that are not available in LIBLINEAR. 
Some more information on the differences between LIBSVM and LIBLINEAR can be found [here](https://www.csie.ntu.edu.tw/~cjlin/liblinear/index.html).
We recommend that beginners first use LIBSVM with DDTBOX before using LIBLINEAR.

Some versions of MATLAB (from 2013a onwards) include a function in the Statistics and Machine Learning Toolbox called `svmtrain.m`. 
DDTBOX calls a function in LIBSVM which is also named svmtrain.
On some computers MATLAB will select the svmtrain function from the statistics toolbox instead of the one from LIBSVM, causing MATLAB to crash while running decoding analyses.

To fix this you can move the folder containing LIBSVM functions to the top of the MATLAB search path.
Click on the "Set Path" button under the "Home" tab which will load the list of MATLAB search paths.
Select the path ending with `DDTBOX/libsvm3.17/matlab/` and then click "Move to Top".
Remember to save your search paths if you will use DDTBOX decoding functions across multiple sessions.

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/LIBSVM-matlab-path.png)


## Preparing your data for decoding in DDTBox

The next step is to organise your data so that it can be read by DDTBOX. 
How you do this will depend on your EEG preprocessing and analysis software, or the type of data you will be decoding (if not using EEG data). 

DDTBOX uses epoched single-trial EEG data which has undergone preprocessing and artefact rejection, as usually done for analyses of event-related potentials. 
MVPA is often performed on data that has undergone every processing step normally done for subject-averaged ERPs, except for averaging of data across epochs.
DDTBOX can also decode a large range of behavioural and neural data types, given that the data is organised in the format described below.

### Structure of epoched data used by DDTBOX

The current version of DDTBOX uses separate MATLAB (.mat) files for each participant dataset. 
Each participant data file contains a MATLAB array, with a three-dimensional matrix contained within each cell of the array. 
The data is organised as follows:

`eeg_sorted_cond{run, condition}(timepoints, channels, trials)`

- The cell array name `eeg_sorted_cond` is the default for DDTBOX, however this can be changed in the decoding configuration script.
All files for a given experiment should use the same data array name.
- For SVM classification, we often have two or more conditions which we train the classifier to discriminate between. 
Data in each `condition` is stored in a separate column of the array.  
For example, if we want to discriminate between correct and incorrect responses on a task, we would include data for correct responses in column 1, and incorrect responses in column 2.
For suppport vector regression (where we are trying to predict the value of a variable or condition label in each trial) we only need one condition in our array.
- Data may also be split by experimental block or `run`, with each run in a separate row of the data array.
Data split into blocks/runs can be averaged over each run during decoding analyses. 
These run-averaged ERPs can then be used as training and test data for classifiers.
If run-averaged ERPs are not selected in the decoding configuration settings, then data will be pooled across all runs for decoding. 
If you are not sorting your data by blocks/runs then you can put all data into the first row of the data array. 
- Each array entry contains a matrix of `timepoints`, `channels` and `trials`.
**Timepoints** refer to samples of EEG data in each epoch.
**Channels** refer to EEG channels/electrodes.
**Trials** refer to individual epochs of EEG data.

Please note that the data organisation in DDTBOX differs to that used by EEGLAB for epoched EEG data (stored in `EEG.data`).
EEGLab data matrices are organised as `(channels, timepoints, trials)`.

For an example of DDTBOX-compatible data see the [tutorial dataset](). 
*TODO: Upload and link to tutorial dataset*

*NOTE: The flanker tutorial EEG dataset is arranged as a structure. Convert the subject datasets used in the tutorial to arrays before uploading the dataset*

The DDTBOX decoding function `decoding_erp` can also accept epoched EEG data that is organised within a structure, such as:  
`eeg_sorted_cond(condition).data(timepoints, channels, trials)`  
If a MATLAB structure is detected then `decoding_erp` will automatically convert the data into the cell array format described above.
However we recommend using the cell array format when preparing your own datasets for decoding.

### Epoched EEG data from EEGLAB and ERPLAB

DDTBOX includes a function called `dd_convert_eeg_data` which converts EEG data or independent component activations epoched using [EEGLab](https://sccn.ucsd.edu/eeglab/) or [ERPLab](http://erpinfo.org/erplab) into the cell array format described above.
Support vector regression labels can also be generated using `dd_convert_eeg_data`.
This function can be added to EEGLAB and ERPLAB processing pipeline scripts to automatically extract data for use with DDTBOX.

More information about this function can be found [here](https://github.com/DDTBOX/DDTBOX/wiki/Converting-Epoched-Data-From-EEGLAB-And-ERPLAB), or by accessing the function's help page (type `help dd_convert_eeg_data` into the MATLAB command line).

*TODO Make tutorial page for EEG/IC component data conversion *

### Preprocessing EEG data

There are many approaches to preprocessing EEG data. Different preprocessing methods may be appropriate for different datasets and decoding methods. 

For a guide and example pipeline please see the workshop slides provided by Daniel Bennett in the [DDTBox tutorials repository](https://github.com/DDTBOX/tutorials).
An [example EEG preprocessing pipeline](https://github.com/danielbrianbennett/eeg-preprocessing) is also provided for use with EEGLab.

For more discussion and some personal recommendations, see the section on [Preprocessing EEG data for MVPA](https://github.com/DDTBOX/DDTBOX/wiki/Preprocessing-EEG-Data-For-MVPA).

### Independent component activations

DDTBox can also perform MVPA on epoched component activations derived from Independent Components Analysis (ICA). 
ICA is used for blind separation of multiple sources of electrical potentials which contribute to potentials observed at the scalp.
In some cases multiple distinct components can be identified that contribute to an experimental effect in the EEG data (e.g. [Onton, Delorme & Makeig, 2005](http://www.sciencedirect.com/science/article/pii/S1053811905002673)).
A tutorial on performing ICA in EEGLab can be found [here](http://sccn.ucsd.edu/wiki/Chapter_09:_Decomposing_Data_Using_ICA).
Independent components can be extracted from EEGLAB EEG data structures in the same way as epoched EEG data, however this epoched data is stored in `EEG.icaact`.

### Other types of data

DDTBox can also be used with other types of data, for example trial-by-trial patterns of eye movements, or trajectories of a participant's hand during a reaching task.
For these types of data you can substitute `timepoints` and `channels` for dimension 1 and dimension 2 of the relevant dataset.
For example, in an eye tracking experiment the first dimension `timepoints` may refer to a time after stimulus onset. 
However, two `channels` may separately record the x and y coordinates of the subject's gaze fixation at each timepoint.
By extension, a large number of predictor variables can be used by assigning each to a separate channel in the dataset.

### Support vector regression (SVR) condition labels

If you plan to perform support vector regression (prediction of ordinal or continuous condition labels for each trial) then you will also need to create files containing the condition labels that correspond to each trial (i.e. each exemplar or epoch of EEG data).
One set of labels must be created for each subject.
To do this, first create a file with the same name as the single subject epoched EEG data file, followed by `_regress_sorted_cond`.
For example, if the epoched EEG data file is called `ID1.mat` then you would create the SVR labels file as `ID1_regress_sorted_cond.mat`.

This file should contain a cell array called `SVR_labels`, which is organised as follows:

```
SVR_labels{label_set}(trial)
```

Each `label_set` corresponds to a set of condition labels linked to a set of epochs in the `eeg_sorted_cond` array.
The SVR condition label for each trial is stored in a vector within that cell.
The order of condition labels for each `trial` must correspond to the order of trials in the EEG data file `eeg_sorted_cond`.

You can create multiple sets of condition labels for the same set of epoched EEG data by entering each set of condition labels into a different cell. 
For example, in an experiment in which visual stimuli are presented to participants one may want to use SVR to predict the luminance and contrast of each stimulus.
Luminance values for each trial could be entered into `SVR_labels{1}` and contrast values into `SVR_labels{2}`.
You can select the label sets to use for analyses in the decoding configuration script (described [here]((https://github.com/DDTBOX/DDTBOX/wiki/Configuring-DDTBOX-For-Decoding))).

## Creating a channel locations file

A channel locations file is used for plotting results of feature weights and temporal decoding analyses.
Channel location information is used to produce a two-dimensional scalp map, using EEGLAB's `topoplot` function.
Channel locations files can be created from the `EEG` structure in EEGLab by coping the `EEG.chaninfo` and `EEG.chanlocs` fields into a separate MATLAB (.mat) file.
The name and location of the channel locations file is determined in the configuration scripts for group-level statistical analyses.

An example channel locations file is provided with the [tutorial dataset](). 

*TODO: link to the tutorial dataset chanlocs file once uploaded.*






