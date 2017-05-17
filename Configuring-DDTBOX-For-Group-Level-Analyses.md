
## List of configurable settings for group level analyses

*Include an overview of the analyses config script and mention that everything (settings and results) is saved in the ANALYSIS structure*

---

### Filepaths and locations of subject datasets

*Include an explanation of this section*

These settings should be the same as those in the decoding configuration script.

#### Adjustable settings

- `study_name` --- Enter the name of your experiment. This is the file name prefix for your decoding results files, and should be the same as that in the decoding configuration script.
- `bdir` --- Base directory path (where single subject EEG datasets and channel locations information are stored). This is used to find channel location information for plotting of temporal decoding and feature weights results.
- `output_dir` --- The location of the .mat files containing results of decoding analyses.


---

### Selecting subject datasets and discrimination groups for analyses

*Include an explanation of this section*


#### Adjustable settings

- `sbjs_todo` --- Vector of subject numbers to include in group-level analyses. Subject numbers correspond to decoding results using data from the `sbj_code` arrray defined in the decoding configuration script.
- `dcg_todo` --- The discrimination group(s) used for classification or regression. Two discrimination groups should be entered in a vector when cross-condition decoding analyses were performed.
- `cross` --- Select whether to analyse cross-condition decoding results.

---

### EEG dataset information

*Include an explanation of this section*

*Explain that channel information files are only needed when analysing temporal decoding or feature weights results and plotting scalp maps*

#### Adjustable settings

- `nchannels` --- Number of channels in the EEG dataset
- `channel_names_file` --- The name of the .mat file containing channel names and locations
- `channellocs` --- The path of the directory containing the channel information file
- `sampling_rate` --- The data sampling rate in Hz
- `pointzero` --- Corresponds to the time of the event of interest relative to the prestimulus baseline (in ms)

---

### Condition and discrimination group (dcg) information

*Include an explanation of this section*

#### Adjustable settings

- `cond_labels` --- This array stores the names of each condition used for classification or regression. Each number corresponds to a column of the data array used for decoding. For example, data from condition 1 or `cond_labels{1}` is stored in the first column of `eeg_sorted_cond`.
- `dcg` --- Discrimination groups are defined here. Each entry in this array contains a vector of two or more numbers corresponding to the condition labels. For example, `dcg{1} = [1, 2]` means that condition numbers 1 and 2 will be compared for this discrimination group. *Check whether SVR just needs one entry for the dcg, and modify this section accordingly*
- `dcg_labels` --- This array stores the name/label of each discrimination group. For example, if dcg{1} compares correct and incorrect task responses, then we may set `dcg_labels{1} = 'correct vs. incorrect'`.

---

### Group-level analysis and plotting parameters

*Include an explanation of this section*

Many of these settings appear in the decoding configuration script, for example `analysis_mode` and `stmode`.
These should be set to the same values as in the decoding configuration script.

#### Information about decoding settings

- `analysis_mode` --- Specify whether LIBSVM or LIBLINEAR was used for support vector machine classification or regression
- `stmode` --- Specify whether to analyse group results for spatial, temporal or spatiotemporal decoding
- `avmode` --- Specify whether the decoding analyses used single-trial or run-averaged data
- `window_width_ms` --- The width of the sliding analysis window in ms
- `step_width_ms` --- The step size with which the sliding window was moved through the epoch

**Temporal decoding analysis options**

- `allchan` --- Select whether to analyse decoding results for all channels
- `relchan` --- Specify channels to be analysed for temporal decoding results (if using all channels was not selected)


#### Group-level statistical analysis settings

- `pstats` --- Set the critical p-value for null hypothesis significance testing
- `group_level_analysis` --- Select the group-level analysis method to use. DDTBOX currently supports analyses based on paired-samples t tests, or global null testing and population prevalence estimation using the minimum statistic method.

**If using the method based on the minimum statistic**

- `P2` --- The number of second-level permutations to generate
- `minstat_multcomp` --- Select whether to correct for multiple comparisons using the [Nicholls & Holmes (2001)](dx.doi.org/10.1002/hbm.1058) method.

**If using paired-samples t tests**

- `permstats` --- Specify whether to test against theoretical chance or the permutation test results
- `drawmode` --- If testing against the permutation test results, select whether to derive the permutation results from within-subject averaged accuracies, or results of randomly-selected analyses (full sets of cross-validation) from each participant (stricter)
- `groupstats_ttest_tail` --- Select whether to use one- or two-tailed testing. If using one-tailed testing, specify the expected direction of effects (left/right tailed testing)
- `use_robust` --- Select whether to use Student's t or the more robust Yuen's t based on trimmed means and winsorized variances
- `trimming` --- Percent trimming for the trimmed mean

**Multiple comparisons correction options when using t tests**

- `multcompstats` --- Select a correction for multiple comparisons. See the [Correcting for multiple comparisons](https://github.com/DDTBOX/DDTBOX/wiki/Correcting-For-Multiple-Comparisons) page for the full list of options
- `n_iterations` --- The number of permutation or bootstrap samples generated when using resampling-based multiple comparisons correction methods
- `ktms_u` --- The u parameter of the KTMS Generalised FWER control procedure
- `cluster_test_alpha` --- The cluster inclusion p-value threshold used in the cluster-based permutation test.

**Plotting of group-level decoding accuracy results**

- `disp.on` --- Select whether to display a results figure
- `permdisp` --- Select whether to display the permutation decoding results
- `disp.sign` --- Select whether to highlight time windows with statistically-significant results
- `plot_robust` --- Choose whether to plot the group mean, median or trimmed mean of group-level decoding accuracy scores
- `plot_robust_trimming` --- If plotting the trimmed mean, select the percentage of trimming to use

**Feature weights analysis options**

- `fw.do` --- Select whether to analyse feature weights
- `fw.corrected` --- Select whether to use corrected or uncorrected feature weights
- `fw.pstats` --- The critical p-value for feature weights analyses
- `fw.use_robust` --- Select whether to use Student's t or the more robust Yuen's t for group-level analyses of feature weights
- `fw.trimming` --- If using Yuen's t, specify the percentage of trimming to use
- `fw.ttest_tail` --- Select whether to use one- or two-tailed testing, and direction of the tail. As we usually test for z-standardised absolute feature weights that are larger than zero, this should always be set to `'right'`
- `fw.multcompstats` --- Select a correction for multiple comparisons
- `fw.n_iterations` --- The number of permutation or bootstrap samples generated when using resampling-based multiple comparisons correction methods (for feature weights analyses)
- `ktms_u` --- The u parameter of the KTMS Generalised FWER control procedure (for feature weights analyses)

**Plotting of feature weights results**

- `fw.display_matrix` --- Select whether to display of matrix of group-averaged feature weights, with an entry for each channel and time window
- `fw.display_average_zmap` --- Select whether to display z-standardised average feature weights, averaged across selected time windows
- `fw.display_average_uncorr_threshmap` --- Display a significance-thresholded feature weights map, uncorrected for multiple comparisons
- `fw.display_average_corr_threshmap` --- Display a significance-thresholded feature weights map, corrected for multiple comparisons
- `fw.display_all_zmaps` --- Display z-standardised feature weights for each selected time window
- `fw.display_all_uncorr_thresh_maps` --- Display significance-thresholded feature weights maps for each selected time window, uncorrected for multiple comparisons
- `fw.display_all_corr_thresh_maps` --- Display significance-thresholded feature weights maps for each selected time window, corrected for multiple comparisons













