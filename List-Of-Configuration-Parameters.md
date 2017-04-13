
## Config Script Settings

#### File paths and project directories

- `bdir` (base directory)
- `output_dir` (output directory)
- `sbj_code` (filepaths of single subject datasets)

#### EEG recording setup information 

- `SLIST.nchannels` (number of EEG channels)
- `SLIST.channels` (**???**)
- `SLIST.channel_names_file` (matlab file with channel names)
- `SLIST.channellocs` (??? location of channel names file?)
- `SLIST.sampling_rate` (sampling rate in Hz)
- `SLIST.pointzero` (timepoint from the beginning of the epoch, corresponding to zero ms from the event/trigger code)

#### Condition labels and discrimination group information

- `SLIST.cond_labels` (condition label names)
- `SLIST.dcg` (conditions in each discrimination group)
- `SLIST.dcg_labels` (names of each discrimination group)



## `DECODING_ERP` Configuration Settings

### Input arguments
- `study_name` (name of the config file)
- `vconf` (version of the config file)
- `input_mode` (use hardcoded parameters or prompt user for input)
- `sbj` (subject number to decode)
- `dcg_todo` (discrimination group to use for decoding. Sets the conditions to be discriminated. Vector of two values, e.g. [1, 2] when using cross-condition decoding)
- `cross` (determine whether to use cross-condition decoding)

### Hard-coded parameters

#### MVPA analysis parameters 

- `STUDY.analysis_mode` (choice of SVM/SVR and backend combination)
- `STUDY.stmode` (spatial/temporal/spatiotemporal decoding)
- `STUDY.avmode` (single-trial or run-averaged data)
- `STUDY.window_width_ms` (width of the sliding window in ms)
- `STUDY.step_width_ms` (step size with which sliding window is moved through the trial)
- `STUDY.perm_test` (choose whether to run decoding with permuted labels)
- `STUDY.zscore_convert` (choose whether to convert data to Z-scores before decoding)
- `STUDY.feat_weights_mode` (choose whether to extract feature weights)
- `STUDY.cross_val_steps` (number of cross-validation steps)
- `STUDY.n_rep_cross_val` (number of repetitions of full cross-validation with re-ordered data)
- `STUDY.permut_rep` (number of repetitions of full cross-validation with re-ordered data for permutation decoding)

#### Individual subject results plotting options

- `STUDY.display_on` (choose whether to display individual subject results)
- `STUDY.perm_disp` (choose whether to display permutation results for individual subjects)

### SVM Backend Options
See Github DDTBOX wiki page for list of SVM backend flag options. These backend flags are hard-coded (intention is that the user should not change them).

- `STUDY.backend_flags.svm_type` (SVM type)
- `STUDY.backend_flags.kernel_type` (kernel type)
- `STUDY.backend_flags.cost` (cost parameter)
- `STUDY.backend_flags.extra_flags` (any extra input arguments to SVM functions)


## `ANALYSE_DECODING_ERP` Configuration Settings

### Input arguments
- `study_name` (name of the config file)
- `vconf` (version of the config file)
- `input_mode` (use hardcoded parameters or prompt user for input)
- `sbjs_todo` (subjects to include in group-level analyses, denoted by subject numbers in config script)
- `dcg_todo` (discrimination group results to analyse)


### Hard-coded parameters

#### Group-level decoding accuracy analyses

- `ANALYSIS.allchan` (choose whether to analyse all channels for temporal decoding results)
- `ANALYSIS.relchan` (specify channels to be analysed (temporal decoding results only)
- `ANALYSIS.analysis_mode` (choice of SVM/SVR and backend combination used to decode data)
- `ANALYSIS.stmode` (specify whether spatial/temporal/spatiotemporal decoding was used)
- `ANALYSIS.avmode` (single-trial or run-averaged data)
- `ANALYSIS.window_width_ms` (width of the sliding window in ms)
- `ANALYSIS.step_width_ms` (step size with which sliding window is moved through the trial)
- `ANALYSIS.pstats` (critical p-value or alpha level)
- `ANALYSIS.group_level_analysis` (select t tests or the minimum statistic method for group-level analyses)
- `ANALYSIS.P2` (the number of second-level permutations to use in the minimum statistic method)
- `ANALYSIS.minstat_multcomp` (choose whether to correct for multiple comparisons using the minimum statistic method)
- `ANALYSIS.permstats` (choose whether to test against chance or permutation results when using t tests)
- `ANALYSIS.drawmode` (testing against average permutated distribution or random values drawn form permuted distribution)
- `ANALYSIS.groupstats_ttest_tail` (choose between two-tailed or one-tailed t tests)
- `ANALYSIS.use_robust` (choose whether to use Yuen's t, a robust alternative to the t test)
- `ANALYSIS.trimming` (select the amount of trimming for trimmed means when using Yuen's t)
- `ANALYSIS.multcompstats` (select the multiple comparisons correction method)
- `ANALYSIS.n_iterations` (the number of permutation or bootstrap iterations for resampling-based multiple comparisons correction procedures)
- `ANALYSIS.ktms_u` (the u parameter of the KTMS generalised family-wise error rate control procedure)
- `ANALYSIS.cluster_test_alpha` (significance threshold for inclusion into clusters when using cluster-based permutation tests)

#### Classifier accuracy results display options

- `ANALYSIS.disp.on` (choose whether to display group-level results figure for classification accuracy)
- `ANALYSIS.permdisp` (choose whether to display group-level permutation decoding results)
- `ANALYSIS.disp.sign` (choose whether to highlight statistically-significant time steps in the figure)
- `ANALYSIS.plot_robust` (select the estimate of location for plotting group-level decoding accuracy, mean/median/trimmed mean)
- `ANALYSIS.plot_robust_trimming` (select the amount of trimming if plotting group-level trimmed mean decoding accuracy)

#### Feature weights analysis options

- `ANALYSIS.fw.do` (choose whether to analyse feature weights)
- `ANALYSIS.fw.corrected` (choose whether to analyse corrected or uncorrected feature weights, according to Haufe et al. method)
- `ANALYSIS.use_robust_fw` (choose whether to use Yuen's t for analyses of feature weights)
- `ANALYSIS.trimming_fw` (choose amount of trimming when using Yuen's t for feature weights analyses)
- `ANALYSIS.fw_ttest_tail` (select one- or two-tailed t tests for feature weights analyses) 
- `ANALYSIS.fw.multcompstats` (select multiple comparisons correction method for feature weights analyses)

#### Feature weights results plotting options

- `ANALYSIS.fw.display_matrix` (choose whether to display a window-by-channel feature weights matrix)
- `ANALYSIS.fw.display_average_zmap` (choose whether to display z-standardised FWs averaged over selected time windows)
- `ANALYSIS.fw.display_average_uncorr_threshmap` (choose whether to display significance-thresholded maps not corrected for multiple comparisons)
- `ANALYSIS.fw.display_average_corr_threshmap` (choose whether to display significance-thresholded maps corrected for multiple comparisons)
- `ANALYSIS.fw.display_all_zmaps` (choose whether to display z-standardised FWs for each selected time window)
- `ANALYSIS.fw.display_all_uncorr_thresh_maps` (choose whether to display uncorrected z-standardised FWs for each selected time window)
- `ANALYSIS.fw.display_all_corr_thresh_maps` (choose whether to display corrected z-standardised FWs for each selected time window)

















