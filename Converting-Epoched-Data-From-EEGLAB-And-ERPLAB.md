## Using `dd_convert_eeg_data`

The function `dd_convert_eeg_data` allows you to extract data epoched using EEGLAB or ERPLAB for use with DDTBOX.
This function can be integrated into standard ERP processing pipeline scripts, as shown in the examples below. 

`dd_convert_eeg_data` stores the epoched datasets in a cell array `eeg_sorted_cond` with the same format as used by DDTBOX decoding functions:

`eeg_sorted_cond{run, condition}(timepoint, channel, epoch)`

The cell array data format above is further explained in the section on [preparing your data for analyses in DDTBOX](https://github.com/DDTBOX/DDTBOX/wiki/Preparing-Your-Data-For-Analyses-In-DDTBOX#structure-of-epoched-data-used-by-ddtbox).

___

**WARNING:** This function is in beta and has not been thoroughly
tested across versions of EEGLAB/ERPLAB and on different EEG data types.
Wherever possible, always check whether this script is properly
extracting the correct epochs by manually extracting epoched data from 
the EEG structure in EEGLab, and comparing this with the function output.
___

## Usage

The function is called as:

`dd_convert_eeg_data(EEG, events_by_cond, save_directory, save_filename, varargin)`

- `EEG` refers to the EEG data structure generated using EEGLAB.
Data must be epoched in EEGLAB/ERPLAB before calling the function.

- `events_by_cond` is a cell array of event codes (EEGLAB) or bin indices (ERPLAB) that correspond to each condition for DDTBOX analyses.
This needs to be defined before calling `dd_convert_eeg_data`.
This cell array is organised in a similar way to the epoched DDTBOX-compatible data:  
`events_by_cond{run, condition}(vector_of_events)`  

For example, if assigning event codes or bin indices 11 and 12 to condition 1, and codes 13 and 14 to condition 2:  

```
events_by_cond{1, 1} = [11, 12]
events_by_cond{1, 2} = [13, 14]
```

- `save_directory` is the directory in which to save the DDTBOX-compatible dataset.

- `save_filename` is the name of the .mat file for saving the DDTBOX-compatible dataset.

## Optional Inputs

`dd_convert_eeg_data` can handle optional inputs that specify the type of epoched data to extract. 
This is denoted in MATLAB function headers by `varargin`.
To use one of these optional inputs, input the name of optional input (e.g. 'channels') followed by the value for that input (e.g. [1:64]).

- `eeg_toolbox` denotes the toolbox used to epoch EEG data. 
You can input `'EEGLAB'` or `'ERPLAB'`. The default setting is `'EEGLAB'`.

- `data_type` allows you to select EEG data or independent component activations for use with DDTBOX. Input either `EEG` or `ICAACT`. Default is `EEG`.

- `channels` specifies the channels or independent components to include in the DDTBOX-compatible dataset. Input a vector of channel/component numbers for example `[1:64]` or `[2, 4, 10, 20]`, or input `'All'` to use all channels/components. Default is `'All'`.

- `timepoints` denotes the start and end points of the epochs for the DDTBOX-compatible dataset, allowing you to select a subset of the original EEG epochs for MVPA. 
Input a vector of two timepoints denoting the start and end of the epoch (in ms) relative to the event of interest, such as `[-100, 400]`, or input `'All'` to use the entire epoch length as defined in EEGLAB/ERPLAB. 
Default is `'All'`.

For example, to extract the first 15 independent component activations between 50-300ms from event onset, using data epoched in ERPLAB we could call the function as:

```
dd_convert_eeg_data(EEG, events_by_cond, 'DDTBOX-Data', 'ID1_ICs', ...
'eeg_toolbox, 'ERPLAB', ...
'data_type', 'ICAACT', ...
'channels', 1:15, ...
'timepoints', [50, 300])
```

## Creating SVR condition labels

An extra optional input, `svr_labels_vector` allows creation of support vector regression (SVR) condition labels corresponding to each epoch in the DDTBOX-compatible epoched dataset.
This input is a vector of SVR labels that is the same length as the number of epochs in the dataset epoched in EEGLAB or ERPLAB.
The first entry in this vector is the label for the first epoch, the second entry corresponds to the second epoch, and so on.
The vector of SVR labels must be equal in length to the number of epochs in the dataset.

The resulting SVR labels array is in a similar format to the epoched EEG data, organised as follows:

`SVR_labels{run, condition}(epoch_number)`

Where `epoch_number` is a vector of condition labels with one entry for each epoch in that condition/run combination.

`dd_convert_eeg_data` saves these SVR labels in a separate .mat file in the same directory as the epoched data. 
The same filename as the epoched data is used, appended with `_regress_sorted_data`.
This SVR labels file can be used with DDTBOX decoding functions.

If you plan to create multiple sets of SVR labels for different SVR analyses, you can call this function multiple times with different SVR label vectors, and save each label set to a new file.


## Example EEG processing scripts

Here are some examples of EEG data processing scripts for EEGLAB and ERPLAB that include extraction of DDTBOX-compatible data using `dd_convert_eeg_data`.
Each script begins with epoching the EEG data, either in EEGLAB or ERPLAB, and then a simple amplitude threshold-based check for bad epochs and artefacts.
Data extraction using `dd_convert_eeg_data` is usually done right before averaging of ERPs.

The event codes/bins that correspond to each condition for DDTBOX are defined in `events_by_cond`.
For example, `events_by_cond{1,1} = [11, 12]` is set to assign epochs with event codes 11 and 12 into condition 1.

### Example using EEGLAB for epoching

```

% Define settings for epoching in EEGLAB/ERPLAB
subjects = [1:30]; %IDs to process
epoch_start_end_sec = [-0.1 0.5]; % Epoch start/end from stimulus onset (sec)
epoch_start_end_ms = [-100, 500]; % Epoch start/end from stimulus onset (ms)
baseline_period = [-100 0]; % Period used for baseline correction (ms)

% Define event codes for each condition. In this example codes 11+12 
% correspond to condition 1 in DDTBOX classification analyses, 
% and codes 13+14 correspond to condition 2.
events_by_cond{1,1} = [11, 12];
events_by_cond{1,2} = [13, 14];

% Define channels and timepoints to include in DDTBOX datasets
epoch_start_end_dd_eeg = [-100, 500]; % in ms from event onset
epoch_start_end_dd_ic = [-100, 500]; % in ms from event onset
channels_eeg = 1:64; % Channels for EEG data used in MVPA
ic_components = 1:10; % components for MVPA on independent components

% Define SVR labels if performing SVR analyses
svr_labels_RTs = RTs_by_epoch; % Assumes a vector RTs_by_epoch has already been created containing reaction times for each epoch in the dataset


for sbj_todo = subjects

	% Load EEG dataset
	EEG = pop_loadset('filename', ['ID', int2str(sbj_todo), '_before_epoching.set']);

	% Epoch the data
	EEG = pop_epoch(EEG, {'11', '12', '13', '14'}, epoch_start_end_sec, 'newname', 'Epoched EEG', 'epochinfo', 'yes');
	
	% Baseline correction
	EEG = pop_rmbase( EEG, baseline_period);
	
	% Artefact detection (simple threshold of ± 100µV)
	EEG = pop_eegthresh(EEG, 1, [1:64] ,-100, 100, epoch_start_end_sec(1), epoch_start_end_sec(2), 0, 0);
	
	
	% Extract epoched EEG data for use with DDTBOX
	dd_convert_eeg_data(EEG, events_by_cond, 'DDTBOX-Data/', ...
	['ID' int2str(sbj_todo), '_EEG'], 'eeg_toolbox', 'EEGLAB', ...
	'data_type', 'EEG', 'channels', channels_eeg, ...
	'timepoints', epoch_start_end_dd_eeg, 'svr_labels_vector', svr_labels_RTs);
		
	% Extract epoched independent component activations for use with DDBOX
	%(only extract the first 10 components)
	dd_convert_eeg_data(EEG, events_by_cond, 'DDTBOX-Data/', ...
	['ID' int2str(sbj_todo), '_IC', 'eeg_toolbox', 'EEGLAB', ...
	'data_type', 'ICAACT', 'channels', ic_components, ...
	'timepoints', epoch_start_end_dd_ic, 'svr_labels_vector', svr_labels_RTs);
	
end % of for sbj_todo

```

### Example using ERPLAB for epoching

```
% Define settings for epoching in EEGLAB/ERPLAB
subjects = [1:30]; %IDs to process
epoch_start_end_ms = [-100 500]; % Epoch start/end from stimulus onset (ms)
baseline_period = [-100 0]; % Period used for baseline correction (ms)

% Define bin numbers for each condition. In this example bins 1+2 
% correspond to condition 1 in DDTBOX classification analyses, 
% and bins 3+4 correspond to condition 2.
events_by_cond{1,1} = [1, 2];
events_by_cond{1,2} = [3, 4];

% Define channels and timepoints to include in DDTBOX datasets
epoch_start_end_dd_eeg = [-100, 500]; % in ms from event onset
epoch_start_end_dd_ic = [-100, 500]; % in ms from event onset
channels_eeg = 1:64; % Channels for EEG data used in MVPA
ic_components = 1:10; % components for MVPA on independent components

% Define SVR labels if performing SVR analyses
svr_labels_RTs = RTs_by_epoch; % Assumes a vector RTs_by_epoch has already been created containing reaction times for each epoch in the dataset


for sbj_todo = subjects

	% Load EEG dataset
	EEG = pop_loadset('filename', ['ID', int2str(sbj_todo), '_before_epoching.set']);

	% Create ERPLAB eventlist
	EEG  = pop_creabasiceventlist(EEG, 'BoundaryNumeric', {-99}, 'BoundaryString', {'boundary'}, 'Eventlist', ['ID' int2str(sbj_todo) '_Elist.txt']);

	% Load ERPLAB binlist
	EEG  = pop_binlister(EEG, 'BDF', 'binlist_file.txt', 'SendEL2', 'EEG', 'UpdateEEG', 'on');
	
	% Extract bin-based epochs
	EEG = pop_epochbin( EEG, epoch_start_end_ms, baseline_period);

	% Perform artefact detection on epoched data (simple threshold of ± 100µV)
	EEG = pop_artextval( EEG , 'Channel', [1:64], 'Flag', 1, 'Threshold', [-100, 100], 'Twindow', epoch_start_end_ms);
	
	% Extract epoched EEG data for use with DDTBOX
	dd_convert_eeg_data(EEG, events_by_cond, 'DDTBOX-Data/', ...
	['ID' int2str(sbj_todo), '_EEG'], 'eeg_toolbox', 'ERPLAB', ...
	'data_type', 'EEG', 'channels', channels_eeg, ...
	'timepoints', epoch_start_end_dd_eeg, 'svr_labels_vector', svr_labels_RTs);
	
	% Extract epoched independent component activations for use with DDBOX
	%(only extract the first 10 components)
	dd_convert_eeg_data(EEG, events_by_cond, 'DDTBOX-Data/', ...
	['ID' int2str(sbj_todo), '_IC', 'eeg_toolbox', 'ERPLAB', ...
	'data_type', 'ICAACT', 'channels', ic_components, ...
	'timepoints', epoch_start_end_dd_ic, 'svr_labels_vector', svr_labels_RTs);
	
	% Create within-subject averaged ERPs (Optional, unrelated to MVPA analyses)
	ERP = pop_averager(EEG, 'Criterion', 'good', 'ExcludeBoundary', 'on', 'SEM', 'on');
		
end % of for sbj_todo

```