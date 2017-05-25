*Plan how to explain this function, and provide some examples of how it would be called. Also include some excerpts of EEGLAB and ERPLAB EEG processing scripts with this function inlcuded.*








## Example EEG processing scripts

Here are some extracts of processing scripts for EEGLAB and ERPLAB including `dd_convert_eeg_data`.
Each script begins with epoching the EEG data, either in EEGLAB or ERPLAB.
Data extraction using `dd_convert_eeg_data` is usually done right before averaging of ERPs.

These scripts are for example purposes only and should not be copied for use with your own datasets.
For example, the calls to epoching functions do not define many optional parameters usually used with EEGLAB and ERPLAB.

### Example using EEGLAB for epoching

```

% Define settings for epoching in EEGLAB/ERPLAB
subjects = [1:30]; %IDs to process
epoch_start_end = [-0.1 0.5]; % Epoch start/end from stimulus onset (sec)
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


for sbj_todo = subjects

	% Epoch the data
	EEG = pop_epoch(EEG, {'11', '12', '13', '14'}, [-0.1, 0.5], 'newname', 'Epoched EEG', 'epochinfo', 'yes');
	
	% Baseline correction
	EEG = pop_rmbase( EEG, baseline_period);
	
	% Artefact detection (simple threshold of ± 100µV)
	EEG = pop_eegthresh(EEG, 1, [1:64] ,-100, 100, epoch_start_end(1), epoch_start_end(2), 0, 0);
	
	
	% Extract epoched EEG data for use with DDTBOX
		dd_convert_eeg_data(EEG, events_by_cond, 'DDTBOX-Data/', ['ID' int2str(sbj_todo), '_EEG'], 'eeg_toolbox', 'EEGLAB', 'data_type', 'EEG', 'channels', 1:64, 'timepoints', [-100, 500]);
		
		% Extract epoched independent component activations for use with DDBOX
		%(only extract the first 10 components)
		dd_convert_eeg_data(EEG, events_by_cond, 'DDTBOX-Data/', ['ID' int2str(sbj_todo), '_IC', 'eeg_toolbox', 'EEGLAB', 'data_type', 'ICAACT', 'channels', 1:10, 'timepoints', [-100, 500]);
	
end % of for sbj_todo

```



### Example using ERPLAB for epoching

```
% Define settings for epoching in EEGLAB/ERPLAB
subjects = [1:30]; %IDs to process
epoch_start_end = [-100 500]; % Epoch start/end from stimulus onset (ms)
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

for sbj_todo = subjects

	% Create ERPLAB eventlist
	EEG  = pop_creabasiceventlist(EEG, 'BoundaryNumeric', {-99}, 'BoundaryString', {'boundary'}, 'Eventlist', ['ID' int2str(sbj_todo) '_Elist.txt']);

	% Load ERPLAB binlist
	EEG  = pop_binlister(EEG, 'BDF', 'binlist_file.txt', 'SendEL2', 'EEG', 'UpdateEEG', 'on');
	
	% Extract bin-based epochs
	EEG = pop_epochbin( EEG, epoch_start_end, baseline_period);

	% Perform artefact detection on epoched data (simple threshold of ± 100µV)
	EEG = pop_artextval( EEG , 'Channel', [1:64], 'Flag', 1, 'Threshold', [-100, 100], 'Twindow', epoch_start_end);
	
	% Extract epoched EEG data for use with DDTBOX
	dd_convert_eeg_data(EEG, events_by_cond, 'DDTBOX-Data/', ['ID' int2str(sbj_todo), '_EEG'], 'eeg_toolbox', 'ERPLAB', 'data_type', 'EEG', 'channels', 1:64, 'timepoints', [-100, 500]);
	
	% Extract epoched independent component activations for use with DDBOX
	%(only extract the first 10 components)
	dd_convert_eeg_data(EEG, events_by_cond, 'DDTBOX-Data/', ['ID' int2str(sbj_todo), '_IC', 'eeg_toolbox', 'ERPLAB', 'data_type', 'ICAACT', 'channels', 1:10, 'timepoints', [-100, 500]);
	
	% Create within-subject averaged ERPs (Optional, unrelated to MVPA analyses)
	ERP = pop_averager(EEG, 'Criterion', 'good', 'ExcludeBoundary', 'on', 'SEM', 'on');                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          

end % of for sbj_todo

```