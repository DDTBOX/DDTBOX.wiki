# 2. Getting Started

## Installing and configuring DDTBox

To use DDTBox as an EEGLab plugin copy the folder containing DDTBOX code into the "plugins" folder in EEGLab.
When you initialise EEGLab in MATLAB the DDTBox plugin should automatically load, and can then be found in the "Tools" menu of the EEGLab GUI.

To use DDTBox independently of EEGLab you can specify the path to the code in MATLAB.
To do this click "Set Path" then click "Add Folder" and specify the folder containing the DDTBox code.

*Briefly describe installation instructions for LibSVM and make DDTBox installation instructions clearer*


## Preparing your data for decoding in DDTBox

### Epoched EEG data

DDTBox accepts epoched EEG data which has been preprocessed in EEGLab (if you use programs other than EEGLab to prepare your data then please see the 'Other types of data (Advanced)' section).
DDTBox can also be used with data that has been epoched using [ERPLab](http://erpinfo.org/erplab).
There are many approaches to preprocessing EEG data. Different preprocessing methods may be appropriate for different datasets. 
For a guide and example pipeline please see the workshop slides provided by Daniel Bennett in the [DDTBox tutorials repository](https://github.com/DDTBOX/tutorials).
Also, an [example EEG preprocessing pipeline](https://github.com/danielbrianbennett/eeg-preprocessing) is provided for use with EEGLab.

#### Creating a channel locations file

A channel locations file is used for plotting the feature weights results as a two-dimensional scalp map.
Channel locations files can be created from the EEG structure in EEGLab by coping the EEG.chaninfo and EEG.chanlocs fields into a separate MATLAB file.

A function for creating channel locations files from loaded EEGLab datasets is provided.
Before using this function you must load an EEGLab dataset with channel locations information into the MATLAB workspace.
Then, you can call the function as follows:
<div>
make_chanlocs_file(EEG, 'save_filepath', location at which the channel locations file will be saved) 
</div>


### Independent component activations

DDTBox can also perform MVPA on epoched component activations derived from Independent Components Analysis (ICA). 
ICA is used for blind separation of multiple sources which contribute to potentials observed at the scalp.
In some cases multiple distinct components can be identified that contribute to an experimental effect in the EEG data (e.g. [Onton, Delorme & Makeig, 2005](http://www.sciencedirect.com/science/article/pii/S1053811905002673)).
A tutorial on performing ICA in EEGLab can be found [here](http://sccn.ucsd.edu/wiki/Chapter_09:_Decomposing_Data_Using_ICA).

### Other types of data (Advanced)

DDTBox can also be used with epoched EEG data processed using custom scripts or other software packages.
It can also be used with other types of data, for example patterns of eye movements or the trajectory of a participant's hand.
This can be achieved by converting the data into the format accepted by DDTBox.

The EEG data format used by DDTBox is a MATLAB array with a three-dimensional matrix contained within each cell of the array:

example_data{run, condition}(timepoints, channels, trials)

The timepoint x channel x trial matrices are stored in each cell denoting a different condition/run combination.
A run refers to a set of trials.
For example, for one condition each block of trials in an experiment might be counted as a separate run.
For other types of data you can substitute timepoints and channels for dimension 1 and dimension 2 of the relevant dataset.
For example, in an eye tracking experiment the dimension "timepoints" may still refer to a time after stimulus onset, whereas one could use two "channels" to record the x and y coordinates of the subject's gaze fixation.









<br/><br/>

## Navigation

<<< [Introduction to DDTBOX]()

[Multivariate decoding methods]() >>>

[Navigation page](https://github.com/DDTBOX/tutorials/blob/master/Navigation.md)