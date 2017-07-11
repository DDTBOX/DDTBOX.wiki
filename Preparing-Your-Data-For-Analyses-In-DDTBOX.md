The next step is to organise your epoched data so that it can be read by DDTBOX. 
How you do this will depend on your EEG preprocessing and analysis software, or the type of data you will be decoding (if not using EEG data). 

MVPA in DDTBOX is usually performed on epoched single-trial EEG data which has undergone preprocessing and artefact rejection, as usually done for analyses of event-related potentials. 
DDTBOX can also perform MVPA on a large range of behavioural and neural data types, given that the data is organised in the format described below.

## Structure of epoched data used by DDTBOX

The current version of DDTBOX uses separate MATLAB (.mat) files for each participant dataset. 
Each participant data file contains a MATLAB cell array. 
A three-dimensional matrix is contained within each cell of the array.
The data is organised as follows:

`eeg_sorted_cond{run, condition}(timepoints, channels, epochs)`

- The cell array name `eeg_sorted_cond` is the default for DDTBOX, however this can be changed in the decoding configuration script (see the section on [configuring DDTBOX for decoding analyses](https://github.com/DDTBOX/DDTBOX/wiki/Configuring-DDTBOX-For-Decoding-Analyses)).
All files for a given experiment should use the same data array name.
- For SVM classification, we train a classifier to discriminate between two or more conditions. 
Data in each `condition` are stored in a separate column of the array.  
For example, if we want to discriminate between correct and incorrect responses on a task, we would include data for correct responses in column 1, and incorrect responses in column 2.
For suppport vector regression (where we are trying to predict the value of a continuous or ordinal variable in each trial) we only need one condition in our array.
- Data may also be split by experimental block or `run`, with each run in a separate row of the data array.
EEG data split into blocks/runs can be averaged over each run during decoding analyses. 
These run-averaged ERPs can then be used as training and test data for classifiers.
If run-averaged ERPs are not selected in the decoding configuration settings, then single trial EEG data will be pooled across all runs for decoding. 
If you are not sorting your data by blocks/runs then you can put all data into the first row of the data array. 
- Each array entry contains a matrix of `timepoints`, `channels` and `trials`.
**Timepoints** refer to samples of EEG data in each epoch.
**Channels** refer to EEG channels/electrodes.
**Epochs** refer to individual epochs of EEG data.

Please note that the data organisation in DDTBOX differs to that used by EEGLAB for epoched EEG data (stored in `EEG.data`).
EEGLab data matrices are organised as `(channels, timepoints, trials)`.

Examples of DDTBOX-compatible data can be found in the [decoding tutorial dataset](https://osf.io/bndjg/).

DDTBOX can also accept epoched EEG data that is organised within a structure, such as:  

`eeg_sorted_cond(condition).data(timepoints, channels, epochs)` 
 
If this structure is detected then `decoding_erp` will automatically convert the data into the cell array format described above.
However we recommend using the cell array format when preparing your own datasets for decoding.

## Epoched EEG data from EEGLAB and ERPLAB

DDTBOX includes a function called `dd_convert_eeg_data` which converts EEG data or independent component activations epoched using [EEGLab](https://sccn.ucsd.edu/eeglab/) or [ERPLab](http://erpinfo.org/erplab) into the cell array format described above.
Support vector regression labels can also be generated using `dd_convert_eeg_data`.
This function can be added to EEGLAB and ERPLAB processing pipeline scripts to automatically extract data for use with DDTBOX.

More information about this function can be found in the section on [converting epoched data from EEGLAB and ERPLAB](https://github.com/DDTBOX/DDTBOX/wiki/Converting-Epoched-Data-From-EEGLAB-And-ERPLAB), or by accessing the function's help page (type `help dd_convert_eeg_data` into the MATLAB command line).

## Preprocessing EEG data

There are many approaches to preprocessing EEG data. Different preprocessing methods may be appropriate for different datasets and MVPA methods. 

For a guide and example processing pipeline please see the workshop slides provided by Daniel Bennett in the [DDTBox tutorials repository](https://github.com/DDTBOX/tutorials).
An [example EEG preprocessing pipeline](https://github.com/danielbrianbennett/eeg-preprocessing) is also provided for use with EEGLab.

For more discussion and some personal recommendations, see the section on [Preprocessing EEG data for MVPA](https://github.com/DDTBOX/DDTBOX/wiki/Preprocessing-EEG-Data-For-MVPA).

## Independent component activations

DDTBox can also perform MVPA on epoched component activations derived from Independent Components Analysis (ICA). 
ICA is used for blind separation of multiple sources of electrical potentials which contribute to potentials observed at the scalp.
In some cases multiple distinct components can be identified that contribute to an experimental effect in the EEG data (e.g. [Onton, Delorme & Makeig, 2005](http://www.sciencedirect.com/science/article/pii/S1053811905002673)).
A tutorial on performing ICA in EEGLab can be found in [the EEGLAB wiki](http://sccn.ucsd.edu/wiki/Chapter_09:_Decomposing_Data_Using_ICA).

Independent components can be extracted from EEGLAB EEG data structures in the same way as epoched EEG data, however this epoched data is stored in `EEG.icaact`.
The included function `dd_convert_eeg_data` can be used to organise prepare component activation data for decoding, which is further described in the section on [converting epoched data from EEGLAB and ERPLAB](https://github.com/DDTBOX/DDTBOX/wiki/Converting-Epoched-Data-From-EEGLAB-And-ERPLAB).

## Other types of data

DDTBOX can also be used with other types of data, for example patterns of eye movements over trials, trajectories of a participant's hand during a reaching task, or steady-state evoked potential (SSEP) phase and amplitude values.
For these types of data you can substitute `timepoints` and `channels` for dimension 1 and dimension 2 of the relevant dataset.
For example, in an eye tracking experiment the first dimension `timepoints` may refer to time after stimulus onset. 
However, two `channels` may separately record the x and y coordinates of the subject's gaze fixation at each timepoint.
By extension, a large number of predictor variables can be used by assigning each to a separate 'channel' in the dataset.

## Support vector regression (SVR) condition labels

If you plan to perform support vector regression (prediction of ordinal or continuous condition labels for each trial) then you will also need to create files containing the condition labels that correspond to each trial (i.e. each exemplar or epoch of EEG data).
One set of labels must be created for each subject.
To do this, first create a MATLAB (.mat) file with the same name as the single subject epoched EEG data file, followed by `_regress_sorted_cond`.
For example, if the epoched EEG data file is called `ID1.mat` then you would create the SVR labels file as `ID1_regress_sorted_cond.mat`.

This file should contain a cell array called `SVR_labels`, which is organised as follows:

```
SVR_labels{1, condition}(epoch, 1)
```

Each `condition` cell contains a set of condition labels linked to a set of epochs with the same `condition` number in the `eeg_sorted_cond` array.
The SVR condition labels for each epoch are stored in a vector within that cell.
Note that for SVR analyses all epochs for a `condition` need to be stored within a single `run` in the epoched EEG data file.
The order of condition labels for each `epoch` must be the same as the order of the associated trials in the EEG data file `eeg_sorted_cond`.
The data conversion function `dd_convert_eeg_data` can also create SVR labels when converting data epoched in EEGLAB or ERPLAB.

You can select the label sets to use for analyses in the decoding configuration script (described [here]((https://github.com/DDTBOX/DDTBOX/wiki/Configuring-DDTBOX-For-Decoding))).


## Creating a channel locations file

Channel locations files are used for plotting scalp maps of results from feature weights analyses and temporal decoding analyses.
Channel locations files can be created from the `EEG` structure in EEGLab by copying the `EEG.chaninfo` and `EEG.chanlocs` fields into a separate MATLAB (.mat) file.

An example channel locations file is provided with the [tutorial dataset](https://osf.io/bndjg/).
