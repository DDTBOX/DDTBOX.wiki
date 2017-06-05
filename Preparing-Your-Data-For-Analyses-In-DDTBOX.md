The next step is to organise your epoched data so that it can be read by DDTBOX. 
How you do this will depend on your EEG preprocessing and analysis software, or the type of data you will be decoding (if not using EEG data). 

MVPA in DDTBOX is usually performed on epoched single-trial EEG data which has undergone preprocessing and artefact rejection, as usually done for analyses of event-related potentials. 
DDTBOX can also perform MVPA on a large range of behavioural and neural data types, given that the data is organised in the format described below.

## Structure of epoched data used by DDTBOX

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

Examples of DDTBOX-compatible data can be found in the [tutorial dataset](). 
*TODO: Upload and link to tutorial dataset*

**Note:** The DDTBOX decoding function `decoding_erp` can also accept epoched EEG data that is organised within a structure, such as:  
`eeg_sorted_cond(condition).data(timepoints, channels, trials)`  
If this structure is detected then `decoding_erp` will automatically convert the data into the cell array format described above.
However we recommend using the cell array format when preparing your own datasets for decoding.

## Epoched EEG data from EEGLAB and ERPLAB

DDTBOX includes a function called `dd_convert_eeg_data` which converts EEG data or independent component activations epoched using [EEGLab](https://sccn.ucsd.edu/eeglab/) or [ERPLab](http://erpinfo.org/erplab) into the cell array format described above.
Support vector regression labels can also be generated using `dd_convert_eeg_data`.
This function can be added to EEGLAB and ERPLAB processing pipeline scripts to automatically extract data for use with DDTBOX.

More information about this function can be found [here](https://github.com/DDTBOX/DDTBOX/wiki/Converting-Epoched-Data-From-EEGLAB-And-ERPLAB), or by accessing the function's help page (type `help dd_convert_eeg_data` into the MATLAB command line).

## Preprocessing EEG data

There are many approaches to preprocessing EEG data. Different preprocessing methods may be appropriate for different datasets and decoding methods. 

For a guide and example pipeline please see the workshop slides provided by Daniel Bennett in the [DDTBox tutorials repository](https://github.com/DDTBOX/tutorials).
An [example EEG preprocessing pipeline](https://github.com/danielbrianbennett/eeg-preprocessing) is also provided for use with EEGLab.

For more discussion and some personal recommendations, see the section on [Preprocessing EEG data for MVPA](https://github.com/DDTBOX/DDTBOX/wiki/Preprocessing-EEG-Data-For-MVPA).

## Independent component activations

DDTBox can also perform MVPA on epoched component activations derived from Independent Components Analysis (ICA). 
ICA is used for blind separation of multiple sources of electrical potentials which contribute to potentials observed at the scalp.
In some cases multiple distinct components can be identified that contribute to an experimental effect in the EEG data (e.g. [Onton, Delorme & Makeig, 2005](http://www.sciencedirect.com/science/article/pii/S1053811905002673)).
A tutorial on performing ICA in EEGLab can be found [here](http://sccn.ucsd.edu/wiki/Chapter_09:_Decomposing_Data_Using_ICA).

Independent components can be extracted from EEGLAB EEG data structures in the same way as epoched EEG data, however this epoched data is stored in `EEG.icaact`.
The included function `dd_convert_eeg_data` can be used to organise prepare component activation data for decoding, which is further described [here](https://github.com/DDTBOX/DDTBOX/wiki/Converting-Epoched-Data-From-EEGLAB-And-ERPLAB).

## Other types of data

DDTBox can also be used with other types of data, for example trial-by-trial patterns of eye movements, or trajectories of a participant's hand during a reaching task.
For these types of data you can substitute `timepoints` and `channels` for dimension 1 and dimension 2 of the relevant dataset.
For example, in an eye tracking experiment the first dimension `timepoints` may refer to a time after stimulus onset. 
However, two `channels` may separately record the x and y coordinates of the subject's gaze fixation at each timepoint.
By extension, a large number of predictor variables can be used by assigning each to a separate 'channel' in the dataset.

## Support vector regression (SVR) condition labels

If you plan to perform support vector regression (prediction of ordinal or continuous condition labels for each trial) then you will also need to create files containing the condition labels that correspond to each trial (i.e. each exemplar or epoch of EEG data).
One set of labels must be created for each subject.
To do this, first create a file with the same name as the single subject epoched EEG data file, followed by `_regress_sorted_cond`.
For example, if the epoched EEG data file is called `ID1.mat` then you would create the SVR labels file as `ID1_regress_sorted_cond.mat`.

This file should contain a cell array called `SVR_labels`, which is organised as follows:

```
SVR_labels{label_set}(trial, 1)
```

Each `label_set` corresponds to a set of condition labels linked to a set of epochs in the `eeg_sorted_cond` array.
The SVR condition label for each trial is stored in a vector within that cell.
The order of condition labels for each `trial` must correspond to the order of trials in the EEG data file `eeg_sorted_cond`.

You can create multiple sets of condition labels for the same set of epoched EEG data by:

1. Creating a separate SVR labels file for each type of condition label. This is useful when you have multiple conditions in your dataset, as each cell in a single SVR labels file can correspond to the same cell containing the corresponding epoched data in `eeg_sorted_cond`. This is how the automatic data converter `dd_convert_eeg_data` creates SVR labels.
2. Entering each set of condition labels into a different cell.
For example, in an experiment in which visual stimuli are presented to participants one may want to use SVR to predict the luminance and contrast of each stimulus.
Luminance values for each trial could be entered into `SVR_labels{1}` and contrast values into `SVR_labels{2}`.
This strategy is useful when you have many sets of SVR labels paired with epochs from a single condition in `eeg_sorted_cond`.

You can select the label sets to use for analyses in the decoding configuration script (described [here]((https://github.com/DDTBOX/DDTBOX/wiki/Configuring-DDTBOX-For-Decoding))).

## Creating a channel locations file

Channel locations files are used for plotting scalp maps of results from feature weights and temporal decoding analyses.
Channel locations files can be created from the `EEG` structure in EEGLab by copying the `EEG.chaninfo` and `EEG.chanlocs` fields into a separate MATLAB (.mat) file.

An example channel locations file is provided with the [tutorial dataset](). 

*TODO: link to the tutorial dataset chanlocs file once uploaded.*
