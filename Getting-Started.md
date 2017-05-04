## Downloading, installing and configuring DDTBox

DDTBOX can be used as a standalone toolbox, as well as a plugin for the popular EEG data processing toolbox [EEGLab](https://sccn.ucsd.edu/eeglab/). 
The setup process is slightly different depending on whether you want to use DDTBOX as an EEGLAB plugin. 

In both cases, you first need to download a copy of DDTBOX from the Github repository [releases page](https://github.com/DDTBOX/DDTBOX/releases). 

### To use DDTBOX as a standalone toolbox

Add the directory containing the DDTBOX code to your list of directories in the MATLAB search path. If you don't know how to do this, please see this this [MATLAB help page](http://au.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html).

### To use DDTBox as an EEGLab plugin

Copy the directory containing DDTBOX code into the **plugins** directory in EEGLab (EEGLab/plugins).
When you initialise EEGLab in MATLAB the DDTBox plugin should automatically load, and can then be found in the **Tools** menu of the EEGLab GUI.

## Setting up LIBSVM and LIBLINEAR

LIBSVM and LIBLINEAR are used for support vector machine classification and regression in DDTBOX. 
You can download LIBSVM from the [LIBSVM Github releases page](https://github.com/cjlin1/libsvm/releases) and LIBLINEAR from the [LIBLINEAR Github releases page](https://github.com/cjlin1/liblinear/releases).

LIBLINEAR often performs support vector classification and regression much faster than LIBSVM, however LIBSVM offers some capabilities that are not available in LIBLINEAR. 
Some more information on the differences between LIBSVM and LIBLINEAR can be found [here](https://www.csie.ntu.edu.tw/~cjlin/liblinear/index.html).
We recommend that beginners first install LIBSVM and learn how to use DDTBOX before installing LIBLINEAR.

*TODO/Note: Do we want to provide precompiled mex files for win32, win64, maci64 version .mex files? Will these work on others' computers? Test this on some computers in the lab*

LIBSVM and LIBLINEAR functions for MATLAB are written in the programming language C, so we need to create .mex (MATLAB executable) files that allow MATLAB to call these C scripts as functions. 
A script for doing this called `make.m` is provided with LIBSVM and LIBLINEAR within the `LIBSVM/matlab` or `LIBLINEAR/matlab` directory.
The script `make.m` will not run properly unless you have a MATLAB-supported compiler installed. 
Here is a [list of supported compilers](https://au.mathworks.com/support/sysreq/previous_releases.html) for recent MATLAB releases.

*TODO: Test with a couple of compilers, and recommend some free ones* 

A free compiler available for mac users is [Xcode](https://developer.apple.com/xcode/).

Once you have compiled your .mex files, add the directory containing these files to the MATLAB search path.

## Preparing your data for decoding in DDTBox

The next step is to organise your data so that it can be read by DDTBOX. 
How you do this will depend on your EEG preprocessing and analysis software, or the type of data you will be decoding (if not using EEG data). 

DDTBOX uses epoched single-trial EEG data which has undergone preprocessing and artefact rejection, as usually done for event-related potentials. 
MVPA is often performed on data that has undergone every processing step normally done for ERPs, but before a trial-averaged ERP is derived.
DDTBOX can also decode a large range of behavioural and neural data types, given that the data is organised in the format described below.

The current version of DDTBOX uses separate MATLAB (.mat) files for each participant dataset. 
Each participant data file contains a MATLAB array, with a three-dimensional matrix contained within each cell of the array. 
The data is organised as follows:

`eeg_sorted_cond{run, condition}(timepoints, channels, trials)`

- The array name `eeg_sorted_cond` is the default for DDTBOX, however this can be changed in the decoding configuration script.
All files for a given experiment should use the same data array name.
- For SVM classification, we often have two or more conditions which we train the classifier to discriminate between. 
Data in each `condition` is stored in a separate column of the array.  
For example, if we want to discriminate between correct and incorrect responses on a task, we would include data for correct responses in column 1, and incorrect responses in column 2.
For suppport vector regression (where we are trying to predict the value of a variable in each trial) we only need one condition in our array.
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
*TODO: Link to an appropriate tutorial dataset directory so that the .mat files are easily accessible*


### Epoched EEG data from EEGLAB and ERPLAB

*TODO Note: Will be implemented in a future release. Find a way to note this in sections that refer to EEGLAB plugin functions*

DDTBOX EEGlab plugin functions convert epoched EEG data which has been preprocessed in EEGLab and/or [ERPLab](http://erpinfo.org/erplab) into a useable format for decoding.
These functions will be added to a future release.

*TODO: Include a quick tutorial on extracting epoched data from EEGLAB manually, or using an example script provided with DDTBOX*


### Preprocessing EEG data

There are many approaches to preprocessing EEG data. Different preprocessing methods may be appropriate for different datasets and decoding methods. 

For a guide and example pipeline please see the workshop slides provided by Daniel Bennett in the [DDTBox tutorials repository](https://github.com/DDTBOX/tutorials).
An [example EEG preprocessing pipeline](https://github.com/danielbrianbennett/eeg-preprocessing) is also provided for use with EEGLab.

For more information and some personal recommendations, see the section on [Preprocessing EEG data for MVPA](https://github.com/DDTBOX/DDTBOX/wiki/Preprocessing-EEG-Data-For-MVPA).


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

## Creating a channel locations file

A channel locations file is used for plotting results of feature weights and temporal decoding analyses.
Channel location information is used to produce a two-dimensional scalp map, using EEGLAB's `topoplot` function.
Channel locations files can be created from the `EEG` structure in EEGLab by coping the `EEG.chaninfo` and `EEG.chanlocs` fields into a separate MATLAB (.mat) file.
The name and location of the channel locations file is determined in the configuration scripts for group-level statistical analyses.

An example channel locations file is provided with the [tutorial dataset](). 

*TODO: create a chanlocs file for the tutorial dataset and link to it here.*






