
## The decoding configuration script

*Include description of this script, including how it is used to interface with DDTBOX, and how it can be copied and renamed for different experiments.*


## List of configurable settings for decoding

The decoding configuration script is organised into several sections, each containing a list of adjustable settings. 
An example list of settings with DDTBOX default parameters can be found in the `EXAMPLE_run_decoding_analyses.m` script.

All of these parameters will be saved into the `cfg` (configuration) structure, which is saved with the decoding results for each participant. 
This allows you to check which settings you had used for previous decoding analyses.

---

### Filepaths and locations of subject datasets

#### Explanation

Single subject datasets are stored within the base directory `bdir`, whereas decoding results are stored in a separate output directory called `output_dir`. 
Filepaths of single subject EEG data files relative to the base directory are stored in an array called `sbj_code`. 
Each of these data files should contain an array of EEG/other data which is the same as the `data_struct_name`. 
Regression labels are stored in a separate structure, denoted by `regress_struct_name`. *TODO: Check whether this is how DDTBOX uses this structure*

#### Adjustable settings

- `study_name` --- The name of your experiment. Saved decoding results files will include the study name as a prefix.
- `bdir` --- Base directory path (where single subject EEG datasets and channel locations information will be stored)
- `output_dir` --- Output directory (where decoding results will be saved)
- `sbj_code` --- Filepaths of single subject datasets (relative to the base directory)
- `data_struct_name` --- MATLAB workspace name for single subject data arrays and structures. The default is `eeg_sorted_cond`
- `regress_struct_name` --- Name of the data structure with support vector regression labels *TODO: check if this is correct in the code*

---

### EEG dataset information 

#### Explanation

This section contains information about basic features of the EEG data, such as the number of channels and the sampling rate.
You can also specify the time of the event (e.g. stimulus onset, response) relative to the beginning of the epoch, which is useful for creating plots of group-level results.
*TODO: Check whether I need the pointzero, channel_names_file and chanlocs settings when decoding - I might just be able to include this in the analysis config script*

#### Adjustable settings

- `nchannels` --- Number of channels in the EEG dataset
- `channel_names_file` --- The name of the .mat file containing channel names and locations
- `channellocs` --- The path of the directory containing the channel information file
- `sampling_rate` --- The data sampling rate in Hz
- `pointzero` --- Corresponds to the time of the event of interest relative to the prestimulus baseline (in ms)

**For non-EEG data**

If you are not using epoched EEG data, you may not necessarily have a sampling rate for your measurements.
For example, DDTBOX could be used to decode patterns of SSVEP harmonic amplitudes in Fourier-transformed EEG data (for example as done by [Jacques et al. 2016](doi.org/10.1016/j.neuroimage.2016.04.045)).
In this case, each 'sample' would be the amplitude of a different frequency domain harmonic evoked by the periodic stimuli. 
You can adjust your sampling rate and analysis window width to specify which data are used in each time window for decoding. 
For example, with the frequency domain harmonics data, if you set the sampling rate to 1000Hz (1ms per sample), and the window width to 3ms, then each DDTBOX analysis time window will use a set of 3 harmonic amplitudes for MVPA.

---

### Condition and discriminaton group (dcg) information

#### Explanation




#### Adjustable settings

- `cond_labels` --- This array stores the names of each condition that you will use for classification or regression. Each number corresponds to a column of the data array used for decoding. For example, data from condition 1 or `cond_labels{1}` is stored in the first column of `eeg_sorted_cond`.
- `dcg` --- Discrimination groups are defined here. Each entry in this array contains a vector of two or more numbers corresponding to the condition labels. For example, `dcg{1} = [1, 2]` means that condition numbers 1 and 2 will be compared for this discrimination group. *Check whether SVR just needs one entry for the dcg, and modify this section accordingly*
- `dcg_labels` --- This array stores the name/label of each discrimination group. For example, if dcg{1} compares correct and incorrect task responses, then we may set `dcg_labels{1} = 'correct vs. incorrect'`.

---

### Multivariate classification/regression parameters

#### Explanation



#### Adjustable settings

- `analysis_mode` --- Select whether to perform support vector machine classification or support vector regression. If performing classification, you can choose whether to use LIBSVM or LIBLINEAR.
- `stmode` --- Select whether to perform spatial, temporal or spatiotemporal decoding
- `avmode` --- Choose whether to use run-averaged ERPs or single trials for decoding
- `window_width_ms` --- The width of the sliding analysis window in ms
- `step_width_ms` --- The step size with which the sliding window is moved through the epoch
- `zscore_convert` --- Select whether to convert data to z-scores before decoding
- `cross_val_steps` - The number of cross-validation steps to use for single-trial decoding. If run-averaged data is used, the number of cross-validation steps is automatically set to the number of runs in the dataset. *TODO: check whether this is correct*
- `n_rep_cross_val` --- The number of repetitions of the entire cross-validated analysis to perform. In each repetition the trials assigned to each cross-validation set will be randomly assigned.
- `perm_test` --- Select whether to also run decoding analyses using permuted (randomly-shuffled) condition labels
- `permut_rep` --- The number of repetitions of the permutation (shuffled condition labels) analyses to perform. In each repetition the trials assigned to each cross-validation set will be randomly assigned.
- `feat_weights_mode` --- Select whether to extract feature weights. Both corrected and uncorrected feature weights will automatically be extracted.
- `display_on` --- Select whether to display decoding results for individual subjects. 
- `perm_disp` --- Select whether to also display the results of permutation decoding analyses (with randomly-shuffled labels) in the individual subject plots.

---

### Selecting subjects and discrimination groups for decoding

#### Explanation



#### Adjustable settings

- `sbj_todo` --- Select which subject datasets to decode. Each subject number corresponds to an entry in the `sbj_code` array (the list of subject EEG data files). For example, if `sbj_todo = [2]` then DDTBOX will perform decoding analyses using the data file specified in the second entry of `sbj_code`.
- `dcgs_for_analyses` --- Select the discrimination group for decoding analyses. If you are using cross-condition decoding then you can enter a vector of two discrimination groups.
- `cross` --- Select whether to perform cross-condition decoding. If enabled, DDTBOX will use data from the first discrimination group for training, and data from the second discrimination group for testing the classifier.


## SVM Backend Flags (Advanced)

DDTBox uses LIBSVM and LIBLINEAR for multivariate pattern classification and support-vector regression. 
LIBSVM and LIBLINEAR require input flags to specify the type of statistical model that will be used for decoding.
These flags are not set in the decoding configuration script, but are instead defined in the `decoding_erp.m` function.
More information on these input flags can be found in the [Backends](https://github.com/DDTBOX/DDTBOX/wiki/Backends) section.

We strongly recommend using the default flags unless you have a thorough understanding of support vector machines and how they are implemented in LIBSVM.
Do not change these flags unless you really know what you are doing!!!
