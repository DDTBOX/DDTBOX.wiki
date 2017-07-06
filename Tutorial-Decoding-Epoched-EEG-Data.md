## The tutorial dataset

The dataset for this tutorial is from the experiment described in [Bode & Stahl (2014)](dx.doi.org/10.1016/j.biopsycho.2014.10.002) and is available [here](https://osf.io/bndjg/). Experiment methods and EEG data are described as relevant to this tutorial; for further information please see their original publication. 

Their experiment employed a digit flanker task while recording EEG data.
DDTBOX was used to test for multivariate patterns of EEG activity that contained information about whether a response in a given trial was correct or an error. In each trial a number between 1-8 was presented for 67ms. 
The participant's task was to press a button with either their left or right index finger, depending on whether this number was odd (1, 3, 5, 7) or even (2, 4, 6, 8).
This target number was accompanied by two 'distractor' numbers: one each on the left and right of the target number.
The distractor numbers could either be associated with the same response (e.g. 424 or 151) or the opposite response (e.g. 525 or 676), but could never be the same as the target number (e.g. 111, 777).
Presentation of target and distractor stimuli was followed by a 1133ms response window.
The inter-trial interval was 1500ms.

Characteristics of the epoched EEG dataset are as follows:

- Data are from 61 scalp channels, referenced against the left mastoid at recording
- Sample rate 500Hz
- Low-pass filter (70Hz) applied during recording; no filtering performed offline
- Epoched from -500ms to +400ms from response onset
- Epochs baseline-corrected to the average amplitude of the 100ms prestimulus interval for each trial
- Epochs with amplitudes of ≥100µV at any channel were excluded from analyses
- Current source density (CSD) estimates were derived from the EEG data and used for decoding analyses

## The decoding approach

The aim of the experiment in Bode & Stahl (2014) was to identify the earliest timepoint following stimulus onset which allowed decoding of whether participants made a correct response or an error within a trial.
To do this the EEG epochs were sorted into two sets, based on whether the response was correct or an error. 
This was done for congruent (flankers associated with same response as target, e.g. 575) and incongruent (flankers associated with opposite response, e.g. 272) conditions separately.
For each trial type (congruent and incongruent) they used SVM classification based on spatiotemporal patterns of EEG data to discriminate between correct and error response trials.
For decoding analyses in this tutorial we will use data pooled across congruent and incongruent conditions.

To assess the times at which decodable information was present in the EEG signal, decoding analyses were performed on a series of non-overlapping 10ms time windows of EEG data.
For example, the first decoding time window spanned -500 to -491ms from response onset, the second window spanned -490 to -381ms, and so on until the end of the epoch.

To identify channels that contained information used for decoding, feature weights were also extracted for each channel and timepoint within a decoding window. 
As spatiotemporal decoding was used, feature weights were averaged across timepoints for each channel for group-level analyses.

## Step 1: Prepare the data for MVPA

First, the EEG datasets must be converted into a format that is compatible with DDTBOX.
The tutorial dataset has already been converted to this format, so this step can be skipped. 

We have supplied a function that automatically converts data epcohed in EEGLAB or ERPLAB into DDTBOX-compatible datasets, described in more detail [here](https://github.com/DDTBOX/DDTBOX/wiki/Converting-Epoched-Data-From-EEGLAB-And-ERPLAB). 
If you have epoched your data in a format other than EEGLAB/ERPLAB, then you can adapt the code to convert your epoched dataset.

## Step 2: Create a decoding configuration script

The next step is to define all of the settings related to decoding analyses. 
An example of this configuration script for the tutorial can be found [here](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-Config-Scripts/FLANKER_run_decoding_analyses.m).

We begin by making a copy of the example configuration script `EXAMPLE_run_decoding_analyses.m` for our own experiment. 
Save a copy of this script with a new name, for example `FLANKER_run_decoding_analyses.m`. 

We will then need to adjust each setting based on the type of analyses that we want to run. 
These settings are covered here in the order that they appear in the decoding configuration script. 
Please note that we have removed semicolons from our example settings, but you may want to include these to prevent MATLAB from printing your settings to the command line.

First we need to specify the single subject datasets on which we will run decoding analyses.
We have 40 subject datasets in this tutorial dataset, however each single subject decoding analysis can take a long time, so for now we will set `sbj_todo = [1:5]`.
If you have time you can rerun analyses using all 40 subjects, provided that you also add the EEG data filepaths for each subject (see below).

We will only define one discrimination group, and we can select to use this dcg for analyses by setting `dcgs_for_analyses = [1]`.
We will not be performing cross-condition decoding, so we can set `cross = 0`.

Next we need to define a study name, used as a prefix for our decoding results files.
Here we will set `study_name = 'FLANKER'`.

We also need to set the path to the base directory, where single subject data files and channel locations files are stored. 
Enter the path of the directory where your data files are stored, for example `bdir = '/Users/myusername/DDTBOX tutorial/'`.
Also, specify the directory in which the decoding results will be stored, for example `output_dir = 'Users/myusername/DDTBOX tutorial/decoding results/'`

Next we will need to specify the paths of all single subject datasets relative to the base directory.
We will store all of our single subject datasets in one folder named `EEG data` within the `bdir` directory, and label the EEG data files as `sbjX_data` for the Xth participant dataset.
We can use code comments (text following the % symbol) to label each dataset. 
For example, here each subject is labeled 'subject 1', 'subject 2', 'subject 3', ... 'subject n'.

```
sbj_code = {...

    ['EEG data/sbj1'];... % subject 1
    ['EEG data/sbj2'];... % subject 2 
    ['EEG data/sbj3'];... % subject 3
    ['EEG data/sbj4'];... % subject 4
    ['EEG data/sbj5'];... % subject 5

    };
```

Each of these single subject data files contains an EEG data array called `eeg_sorted_cond`. 
We will tell MATLAB to use this array for decoding analyses by setting `data_struct_name = 'eeg_sorted_cond'`.

Next we need to enter some information related to the EEG data.
As described above, this dataset has 61 channels sampled at 500Hz, and the time of the event of interest (the button press response) is 400ms from the start of the epoch.
So we set:

```
nchannels = 61
sampling_rate = 500
pointzero = 500
```

Next we need to label our conditions.
We are aiming to classify between correct and error responses, so we set our conditions as:

```
cond_labels{1} = 'correct';
cond_labels{2} = 'error';
```

If using these labels the first column in our EEG data array `eeg_sorted_cond` should contain data for correct response epochs, and the second column should contain error response epochs.

Once we have specified our two conditions, we can define and name the discrimination group (dcg) for our analyses. 
Our discrimination group will compare condition 1 (correct responses) against condition 2 (errors), so we define: 

```
dcg{1} = [1, 2];
dcg_labels{1} = 'Correct vs. Error'
```

Next, we need to enter some parameters related to how we will perform MVPA.
We will use the settings as defined in Bode & Stahl (2014).
They performed support vector classification using LIBSVM and performed spatiotemporal decoding on single-trial data with 10ms analysis window durations. 
These analysis windows were spaced 10ms apart (this is called the step width). 
Their analyses also used 10-fold cross-validation with ten full repetitions of cross-validated decoding analyses.
This was also done for permutation decoding using the same data but with shuffled condition labels.
Feature weights were also extracted in their decoding analyses.

The settings for this analysis are listed below:

```
analysis_mode = 1
stmode = 3
avmode = 1
window_width_ms = 10
step_width_ms = 10
zscore_convert = 0
cross_val_steps = 10
n_rep_cross_val = 10
perm_test = 1
permut_rep = 10
feat_weights_mode = 1
```

We will choose to display the average classification accuracy scores over time windows for individual subjects.
We will also display the results of the permutation decoding analyses for comparison. 

To do this we set:

```
display_on = 1
perm_disp = 1
```

## Step 3: Run the classification analyses

The next step is to run the decoding configuration script containing all of your settings, which also runs the DDTBOX function `decoding_erp`. 
If all of your settings have been entered correctly and your data files are stored in the locations specified by your `bdir` and `sbj_code` filepaths, then DDTBOX will perform decoding analyses and show the decoding results for each single subject dataset.

You may want to run decoding analyses on a single subject dataset and then plot the results (see step 4) before running decoding analyses on all subjects.
Plotting single subject decoding results is useful to identify problems with the dataset and analysis settings.

If MATLAB cannot find `decoding_erp` or other functions, make sure that the folder containing DDTBOX MATLAB functions has been added to your search path (see this [MATLAB help page](http://au.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html) for an tutorial on how to set search paths).


## Step 4: Plot the single subject results

After running decoding analyses it is a good idea to plot some single subject results. 
This is useful for checking for problems related to the EEG dataset or analysis settings.
Plotting single subject results can also give an idea of the variability in results across the sample, which is important as MVPA results can be highly variable across subjects for some datasets.

In the decoding configuration script the variables `display_on` and `perm_disp` were both set to 1, meaning that DDTBOX will automatically plot the single subject results for the actual analyses and permuted-labels decoding.
The plot for spatiotemporal decoding results should look something like this:

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/Spatiotemporal-indiv-plot.jpg)

Classification accuracy is plotted on the Y axis, and the timepoint marking the start of each analysis time window (in ms from response onset) is marked on the X axis.
The black line shows the decoding accuracy score for the actual decoding analyses, averaged across all cross-validation steps and analysis repetitions.
The blue line represents decoding accuracy scores for the permuted-labels analyses.
The red line denotes the timing of participants' button press responses, which were the events to which the epochs of EEG data were time-locked.

Here we see that classification accuracy for this subject is not much different from chance (50%) and similar to the permuted-labels decoding results for the first part of the epoch, but then steadily rises for analysis windows that are closer to the behavioural response time.
Decoding accuracy peaks at about 30ms after the response onset, and remains above chance for the remainder of the epoch.

By inspecting these plots we can also check for potential problems with our data or analysis settings. 
For example, with EEG data there is usually a lot of noise in the data in addition to the signal of interest.
Because of this, the SVM classifiers are likely to incorrectly classify at least some of the exemplars in the test dataset.
Because of this, extremely high classification accuracy scores (e.g. 95-100%) that persist across the epoch are rare, and may indicate problems with how the EEG datasets were prepared.

Conversely, decoding accuracy scores that are consistently below chance level (here below 50%) may also indicate problems with your data or EEG preprocessing. 
While below-chance accuracy is plausible in cross-decoding (training on datasets from one set of conditions, and testing on different data from another set of conditions), it is more likely to be a result of mislabeled conditions, or mixtures of EEG data epochs that are generated by different underlying probability distributions. 
Some further discussion on below-chance accuracy can be found in this [blog post](http://mvpa.blogspot.com.au/2013/04/below-chance-classification-accuracy.html) by Jo Etzel, and also in [Allefeld et al. (2016)](https://dx.doi.org/10.1016/j.neuroimage.2016.07.040).

Here we have two time windows (at about -410ms and -300ms from response onset) that have classification accuracy scores of about 40%. 
However, these scores do not necessarily indicate problems with the dataset, as classification accuracy scores from individual time windows can vary substantially for single subject datasets, especially when there are not many trials used for training and testing.
It would be more concerning if classification accuracy was below-chance for many consecutive time windows.






