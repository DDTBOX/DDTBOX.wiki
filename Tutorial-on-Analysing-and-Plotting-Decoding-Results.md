## Tutorial Overview

This tutorial covers group-level analysis of decoding results derived in the [decoding epoched EEG data tutorial](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-Decoding-Epoched-EEG-Data) , using data from [Bode & Stahl (2014)](https://dx.doi.org/10.1016/j.biopsycho.2014.10.002).

You can complete this group-level analysis tutorial without first completing the other tutorial, however you should first read the [description of experimental methods and aims](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-on-Decoding-Epoched-EEG-Data#the-tutorial-dataset).

The group-level analyses in this tutorial will follow the analysis approach as described in the Bode & Stahl paper.
We will also use some analysis methods that have been added to DDTBOX after this paper was published.

If you have completed the tutorial on decoding epoched EEG data then you can use the single-subject decoding results produced in that tutorial for the group-level analyses here.
Otherwise, you can download this [example dataset](https://osf.io/bndjg/) which contains decoding results from the same group of subjects.

## Step 1: Organise the single subject decoding results and channel information files

The first step is to make sure that the single subject decoding results files are all located in the same directory.
In the tutorial on decoding epoched EEG data we instructed DDTBOX to save single subject results files in the directory path `output_dir`.
We can use the same folder for our group-level analyses in this tutorial.

We will also plot scalp maps of feature weights results, which require information about the location of each electrode in the EEG dataset.
This information is stored in a separate MATLAB file, which is called `channel_inf_flanker.mat`.
This file is included as part of the decoding and group analysis tutorial datasets.
This file contains two structures named `chaninfo` and `chanlocs`.

If using EEGLab for EEG data processing in your own experiments the channel information can be copied from `EEG.chaninfo` and `EEG.chanlocs`.
To do this, load a single subject EEG dataset (with channel information added) and enter the following into the command line:

```
chaninfo = EEG.chaninfo;
chanlocs = EEG.chanlocs;
```

You can then save these structures `chaninfo` and `chanlocs` into a .mat file for use with DDTBOX.
Save this file somewhere within the directory `bdir` as set in the EEG decoding configuration script, for example under the subdirectory `bdir/locations`.


## Step 2: Create a group-level analysis configuration script

Next we need to create a group-level analysis configuration script in order to tell DDTBOX how we want to run our analyses.
An example group-level analysis configuration script for the tutorial dataset is available [here](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-Config-Scripts/FLANKER_analyse_decoding_results.m).

First, make a copy of the example group-level analysis configuration script `EXAMPLE_analyse_decoding_results.m`. 
Save a copy of this script with a new name, for example `FLANKER_analyse_decoding_results.m`. 

As we did for the decoding EEG data tutorial, we will then need to adjust each setting based on the type of group-level analyses that we want to run. 
Please note that we have removed semicolons from our example settings, but you may want to include these to prevent MATLAB from printing your settings to the command line.

---

### Select subjects and discrimination groups for analyses

The first section of the configuration script allows us to select which single subject decoding results to include in the group-level analyses. 
In this study we have 40 subject datasets, so we set `sbjs_todo = [1:40]`.

We also need to specify the discrimination group that we are using for analyses.
Each discrimination group is defined later in the script and contains information about the conditions and data used for classification or regression.
In this study there is only one discrimination group (correct vs. errors), so we set `dcg_todo = [1]`.
We will not be using cross-condition decoding, so we set `cross = 0`.

```
sbjs_todo = [1:40]
dcg_todo = [1]
cross = 0
```

---

### Filepaths and locations of subject datasets

Next we should specify the location of our single subject decoding results files in `output_dir`.
For example: `output_dir = 'Users/myusername/DDTBOX tutorial/decoding results/'`.

Each single-subject decoding results file was saved with a prefix, defined by `study_name` in the single subject decoding configuration script.
Set `study_name` to be the same as that which you defined in the decoding configuration script. 
If you are using the group-level analyses tutorial dataset, set  
`study_name = 'FLANKER'`

We also need to set the base directory `bdir` in order to locate the channel information file. 
You can use the same `bdir` path that you set in the decoding EEG data tutorial. 
Otherwise, set a directory and copy the channel locations file into that directory.
For example: `bdir = '/Users/myusername/DDTBOX tutorial/'`

---

### EEG dataset information

The information entered here is used for plotting of group-level results. 
Even if not plotting your results in DDTBOX, it is usually a good idea to specify these settings as a record of your data analysis methods.

The tutorial dataset contains 61-channel EEG data recorded at 500Hz. 
The event of interest (the button press response) is 500ms from the beginning of each trial.
Accordingly, we set:

```
nchannels = 61
sampling_rate = 500
pointzero = 500
```

We also need to tell DDTBOX about the filepath of our channel locations file.
Here the channel locations file, called `channel_inf_flanker.mat` is stored in a directory named `locations` within the base directory.

```
channel_names_file = 'channel_inf_flanker.mat'
channellocs = [bdir, 'locations/']
```

---

### Condition and discrimination group (dcg) information

The condition labels and discrimination group information should be the same as set in the [EEG decoding tutorial](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-on-Decoding-Epoched-EEG-Data) configuration script. To complete this section you can just copy the settings from that script, however we will go through the settings again here.

This experiment trained classifiers to discriminate betweeen correct responses (condition 1) and error responses (condition 2), so we set our conditions as:

```
cond_labels{1} = 'correct';
cond_labels{2} = 'error';
```

The discrimination group for our analyses classified between conditions 1 and 2, or between correct and error responses. 
Accordingly, we set:

```
dcg{1} = [1, 2];
dcg_labels{1} = 'Correct vs. Error'
```

### Define the group-level analysis and plotting parameters

There is a long list of settings in this script, reflecting the range of analysis options offered by DDTBOX. 
The analysis in Bode & Stahl (2014) used paired-samples t tests for group-level analysis of classifier accuracy scores.
We will go through settings for using both t tests and the minimum statistic method, although we will use t tests for analysing the results in this tutorial. 
However, first we will go through some general settings shared by both methods.


The next group of settings was also defined in the EEG decoding configuration script. 
Remember that we used support vector classification using LIBSVM, and performed spatiotemporal decoding on single-trial data.
We used decoding analysis windows of 10ms, which were spaced 10ms apart.

```
analysis_mode = 1
stmode = 3
avmode = 1
window_width_ms = 10
step_width_ms = 10
```

We can ignore the settings `allchan` and `relchan` as these only apply to temporal decoding analyses. 

Next we must define the critical p-value. 
We will follow standard convention in psychology (alpha level 0.05) and set `pstats = 0.05`.

The value for the next setting `group_level_analysis` depends on whether we will use t tests or the minimum statistic method. 

- For the minimum statistic method set `group_level_analysis = 1`. 
- For t tests set `group_level_analysis = 2`.

We will use t tests for this tutorial, but please try re-running the analysis using the minimum statistic method for comparison (see the exercises at the end of this tutorial).

We will leave the variable `laststep` as an empty vector by setting `laststep = []`. We will be prompted to enter this later when running the group-level analysis. 

### Settings for the minimum statistic method

There are only two settings for the minimum statistic method: `P2` and `minstat_multcomp`. 

The setting `P2` determines the number of second-level permutations to generate when creating the null hypothesis distribution.
Following the example in Allefeld et al. (2016) we should use a large number such as `P2 = 10^7` second-level permutations, however it takes a long time to generate this many permutations, so you could just use `P2 = 100000` for this tutorial.

The next setting specifies whether we will plot our results with multiple comparisons corrections.
We should plot corrected results, so we set `minstat_multcomp = 1`.

### Settings for t tests

Following Bode & Stahl (2014) we will test against the permuted-labels decoding results instead of theoretical chance by setting `permstats = 2`. 
We will test against the average accuracy across all permutation analysis repetitions by setting `drawmode = 1`. 
For our analyses we are only interested in identifying decoding accuracies that are higher than those achieved using permuted-labels decoding, and so we will use right-tailed t tests by setting `groupstats_ttest_tail = 'right'`.
To follow Bode & Stahl (2014) we will use student's t rather than the more robust Yuen's t, and so set `use_robust = 0`.
The parameter `trimming` does not need to be set when using Student's t.

```
permstats = 2
drawmode = 1
groupstats_ttest_tail = 'right'
use_robust = 0
```

The next set of parameters are used to specify the multiple comparisons correction method. 
We will use the strong family-wise error rate control method based on permutation testing, with 5000 permutations to generate the null distribution. 
This number of permutations can reliably estimate the tails of the permutation (null) distribution [(Manly, 1997)](https://www.crcpress.com/Randomization-Bootstrap-and-Monte-Carlo-Methods-in-Biology-Third-Edition/Manly/p/book/9781584885412), although more permutations can be generated to get an even more reliable estimate.
The `ktms_u` and `cluster_test_alpha` settings do not need to be set for our chosen multiple comparisons correction method.

```
multcompstats = 3
n_iterations = 5000
```

### Options for plotting decoding performance results

Once we have done the hard work of data analysis we want to see our results, so we should tell DDTBOX to show us the decoding results, permuted-labels decoding results, and to indicate statistically-significant time windows (corrected for multiple comparisons). 
We will plot group mean classification accuracy scores, and so don't need to worry about the trimming parameters (trimming is used with the trimmed mean).
We also don't need to set `disp.temporal_decoding_colormap` as this is only used when running analyses on temporal decoding results (we have used spatiotemporal decoding here).

```
disp.on = 1
permdisp = 1
disp.sign = 1
plot_robust = 0
plot_robust_trimming = 20
```

### Feature weight analysis options

We are now at the last two sections in the configuration script, and almost ready to run our group-level analyses. 
Feature weights analyses are usually performed after running group-level analyses once to get the classification accuracy results. 
This is because feature weights from a given analysis time window are very difficult to interpret if we cannot determine whether there is decodable information (i.e. above-chance classification accuracy) during that time window.

In this tutorial we analyse feature weights using a different time window to that in Bode & Stahl (2014).
We will examine feature weights during the error positivity component (evident in the grand-average ERPs between 100-300ms from response onset in their study).
This analysis was chosen to show that this ERP effect, with a well-defined topography, is also reflected in the spatial distribution of feature weights results when using MVPA.

We want to analyse feature weights corrected using the [Haufe et al. (2014)](https://dx.doi.org/10.1016/j.neuroimage.2013.10.067) method, so we set `fw.do = 1` and `fw.corrected = 1`.
We will use a critical alpha of 0.05, so we set `fw.pstats = 0.05`.
Student's t test will be used for feature weights analyses, so we set `fw.use_robust = 0` and do not need to set `fw.trimming`.
As we are only interested in feature weights with z-scores above zero, we set `fw.ttest_tail = 'right'`.
We will use the strong FWER control permutation test for multiple comparisons corrections by setting `fw.multcompstats = 3`.
. For the permutation test we will generate 5000 permutations to get good probability coverage across the null hypothesis distribution, and so set `fw.n_iterations = 5000`.
As we are not using the KTMS multiple comparisons correction procedure we do not need to set `fw.ktms_u`.
For now we will leave `fw.steps_for_testing` and `fw.disp_steps` in the next section blank, as we can set these later when running our decoding analyses.

```
fw.do = 1
fw.corrected = 1
fw.steps_for_testing = [];
fw.pstats = 0.05;
fw.use_robust = 0
fw.trimming = []
fw.ttest_tail = 'right'
fw.multcompstats = 3
fw.n_iterations = 5000
fw.disp_steps = [];
```

Finally, we need to specify how to plot the feature weights results. 
We will display a matrix of feature weights results for all channels and selected analysis time windows by setting `fw.display_matrix = 1`. 
We will also plot scalp maps of the group-average of the z-standardised feature weights, averaged across all selected time windows. 
In addition, we will plot feature weights maps thresholded by statistical significance, with separate plots for results corrected and not corrected for multiple comparisons.

```
fw.display_matrix = 1
fw.display_average_zmap = 1
fw.display_average_uncorr_threshmap = 1
fw.display_average_corr_threshmap = 1
```

In this tutorial we will not plot separate feature weights results scalp maps for each selected analysis time window.
However you can plot these if you wish by changing each the following settings to 1.

```
fw.display_all_zmaps = 0
fw.display_all_uncorr_thresh_maps = 0
fw.display_all_corr_thresh_maps = 0
```

## Step 3: Run group-level analyses and plot the results

We can now run the group-level analyses by executing the configuration script.
This will pass your settings into the DDTBOX group analysis functions, which will complete statistical analyses and plot the results.

If the setting for `laststep` is left blank, then DDTBOX will print the total number of analysis time windows to the command line, and ask you to input the last analysis time window that you want to include in statistical analyses. 
For example, if we were only interested in time windows leading up to (but not following) response onset, we would select time window 49 as the last time step.
We will analyse results from all time windows, and so we will enter 90 into the command line.

Similarly, we have not defined `fw.steps_for_testing` or `fw.disp_steps` in the configuration script, and will be prompted to enter the time windows for feature weights analysis and plotting.
Usually we first look at the decoding performance results to identify time windows of interest with statistically significant above-chance decoding results, and then re-run our analyses to specify the time windows for feature weights.
This is because our feature weights results are very difficult to interpret for a time window in which the classifiers could not distinguish between correct and error responses.
For this example we will set both `fw.steps_for_testing` and `fw.disp_steps` to [60:80], corresponding to time windows spanning 100ms to 300ms from participant response onset.

### Interpreting the decoding performance results figure

After statistical analyses are completed DDTBOX will produce figures as requested in the configuration script.
The first figure displays the results of the decoding performance analyses. 
The figure below has been edited to label some important aspects of the plots, but your plot should look similar.

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/Tutorial-Accuracy-Results.png)

This figure displays the average classification accuracy across subjects for each analysis time window in the epoch, for the actual and permuted-labels decoding analyses.
Error bars are standard errors of the mean in these plots.
Time windows that are shaded yellow are those during which the actual decoding results were significantly higher than that found using permuted-labels analyses, after correction for multiple comparisons.
We can see in this plot that the response type (correct vs. error) could be decoded from multivariate EEG activity at some time windows before stimulus onset. 
These results indicate that errors can be detected even before a response has been made, leading to different patterns of EEG activity relative to that preceding correct responses.

### Interpreting the feature weight analysis results figures

Next, let's examine the feature weight analysis results. 
The first plot that DDTBOX will produce is a matrix of the Z-scored absolute feature weights at each time step, averaged over participants (plotted below).

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/FWs-Matrix.png)

This plot is useful for checking whether the feature weights are stable, or whether they vary substantially across analysis time windows.
If there are distinct sets of analysis time windows with different feature weight patterns across electrodes then statistical analyses using the average feature weight values across these time windows might not be a good idea.
The feature weights appear to be stable over time in this case, with relatively large feature weights for central and frontal electrodes.
You can also verify this by setting `fw.display_all_zmaps = 1` in the configuration script and rerunning the analyses, to plot scalp maps of feature weights at each analysis time window.

DDTBOX will also plot the feature weights averaged over all selected analysis time windows, and a map denoting the locations of feature weights that are statistically significantly above zero, as shown below.


![](https://github.com/DDTBOX/DDTBOX/wiki/Images/Group-Analyses-Tutorial-FWs.png)


The average Z-scored absolute feature weights are displayed for each electrode in the left panel. 
We can see high Z-scores at FCz (where the error positivity was prominent in this experiment) as well as across bilateral frontal electrodes.
This is very similar to the topography of the error positivity in Bode & Stahl (2014) over a similar time range, indicating that our SVM classifiers made use of information related to the ERP differences across correct and error response conditions during this time period.
While this is not surprising (as the grand average ERPs following correct and error responses were very different during this time range) it shows that feature weight maps can provide useful information regarding the topography of ERP effects.

We have also chosen to plot separate significance-thesholded maps for results that are uncorrected and corrected for multiple comparisons (center and left panels, respectively).
The map uncorrected for multiple comparisons highlights many of the electrodes with high feature weights in the scalp map of Z-scores.
The map that is corrected for multiple comparisons is much more conservative after correcting over 61 tests (one for each channel), and only a subset of these electrodes remain statistically significant.

## Step 4: Access the outputs of group-level statistical analyses

While the above figures give a nice summary of the results, we also want direct access to the results of our statistical analyses. 
To access these results first load into the MATLAB workspace the group results file, located in the output directory (where the single subject results were also saved). 
This is a .mat file created during group analyses, and will have the prefix of the study name `FLANKER` followed by `_GROUPRES_`.

The group results file contains two MATLAB structures: `ANALYSIS` and `FW_ANALYSIS`.
Structures contain different types of MATLAB data types, such as vectors, matrices and cell arrays - double click on one of these structures to see the data contained within.

The `ANALYSIS` structure contains all configuration settings for decoding performance and feature weight analyses, as well as the results of decoding performance analyses.
The `FW_ANALYSIS` structure contains the feature weight analysis results.
You can check how the group analyses were performed (as well as other aspects of the EEG dataset) by accessing the information in these structures. 

### Decoding performance analysis results

Results of decoding performance analyses are stored in the structure `RES` inside the `ANALYSIS` structure.
The relevant statistical outputs for our analyses are listed below:

- `t_ttest` - t values resulting from the paired-samples t tests at each analysis time window

- `p_ttest` - the p-value from t tests for each analysis time window

- `h_ttest_uncorrected` - results of null hypothesis tests for each analysis time window, not corrected for multiple comparisons (0 = don't reject null hypothesis / 1 = reject null hypothesis)

- `h_ttest` - results of null hypothesis tests for each analysis time window, corrected for multiple comparisons (0 = don't reject null hypothesis / 1 = reject null hypothesis)

Mean classification accuracy scores and feature weights for each subject are also stored in the `RES` structure, which you can use for custom analyses, or to check the validity of the assumptions behind your chosen statistical analysis method.

### Feature weight analysis results

Results of feature weight analyses are stored in `FW_ANALYSIS`.
As we are mainly interested in analyses of feature weights averaged across our selected analysis time windows, the following vectors are most relevant:

`p_matrix_z_averagestep_uncorr` - p-values from paired-samples t tests at each channel (not corrected for multiple comparisons).

`p_matrix_z_averagestep_corr` - p-values from paired-samples t tests at each channel (not corrected for multiple comparisons).
The strong FWER control permutation test generates corrected p-values (see the section on "permutation testing based on maximum t statistics" in the [correcting for multiple comparisons](https://github.com/DDTBOX/DDTBOX/wiki/Correcting-For-Multiple-Comparisons) section).

`h_matrix_z_averagestep_uncorr` - results of null hypothesis tests for each electrode, not corrected for multiple comparisons (0 = don't reject null hypothesis / 1 = reject null hypothesis)

`h_matrix_z_averagestep_corr` - results of null hypothesis tests for each electrode, corrected for multiple comparisons (0 = don't reject null hypothesis / 1 = reject null hypothesis)


## Tutorial summary

After completing this tutorial and the [decoding epoched EEG data tutorial](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-on-Decoding-Epoched-EEG-Data) you should have a good idea of how to run MVPA on single subject datasets and analyse these results at the group level.

If you would like to do some more MVPA practice, try different decoding or group analysis settings to that which we have used in the tutorial.

For example, you could try these exercises:

- Compare results of feature weight analyses using corrected and uncorrected feature weights. How do these results differ? Would they lead to similar or different inferences regarding the electrodes containing useful information for classifying between correct and error responses?

- Try different multiple comparisons correction methods for classification accuracy and feature weight analyses. To better understand differences between results using each correction, see the section on [correcting for multiple comparisons](https://github.com/DDTBOX/DDTBOX/wiki/Correcting-For-Multiple-Comparisons).

- Rerun analyses using the minimum statistic method instead of t-tests. How do the results differ? What extra information does the minimum statistic approach provide, that are not obtained when using t tests? (Hint: load the group results file and look in `ANALYSIS.RES`).

You could also design your own analyses based on our library of user-contributed [MVPA datasets](https://github.com/DDTBOX/DDTBOX/wiki/MVPA-Datasets).

If you are interested in running MVPA on your own data, we strongly suggest that you read the methods papers mentioned in the tutorials and the wiki.
Optimal experimental designs and analysis approaches for MVPA can have subtle differences when compared to univariate analyses.
Further discussion and recommended reading is provided in the [MVPA resources and advice](https://github.com/DDTBOX/DDTBOX/wiki/MVPA-Resources-and-Advice) section of the wiki.
You can also ask questions using the [DDTBOX mailing list](https://github.com/DDTBOX/DDTBOX/wiki/The-DDTBOX-Mailing-List).