## Tutorial Overview

This tutorial covers group-level analysis of decoding results derived in the [Decoding epoched EEG data](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-Decoding-Epoched-EEG-Data) tutorial, using data from [Bode & Stahl (2014)](). 
You can complete this tutorial without first completing the other tutorial, however you should first read the [description of experimental methods and aims](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-Decoding-Epoched-EEG-Data#the-tutorial-dataset).

The group-level analyses in this tutorial will follow the analysis approach as described in the Bode & Stahl paper.
We will also use some analysis methods that have been added to DDTBOX after this paper was published.

If you have completed the tutorial on decoding epoched EEG data then you can use these single-subject decoding results for the group-level analyses here.
Otherwise, you can download this [example dataset]() which contains decoding results from the same group of subjects. *TODO: Make and upload this dataset. I can convert the files to single precision before uploading, and state that here (so that they can be downloaded more quickly). Remember to include SVR regression labels and channel locations files*

## Step 1: Organise the single subject decoding results and channel information files

The first step is to make sure that the single subject decoding results files are in a single directory.
In the tutorial on decoding epoched EEG data we instructed DDTBOX to save single subject results files in the directory path denoted `output_dir`.
We can use the same folder for our group-level analyses in this tutorial.
If you are using the downloaded tutorial dataset, you can use the tutorial dataset directory or create a new directory and copy your results into that.

We will also plot scalp maps of feature weights results, which require information about the location of each electrode in the EEG dataset.
This information is stored in a separate MATLAB file, which is by default called `channel_inf.mat`.
This file contains two structures, called `chaninfo` and `chanlocs`.
An example of a channel locations file is supplied with both of the EEG tutorial datasets.

If using EEGLab for EEG data processing, this information can be copied from `EEG.chaninfo` and `EEG.chanlocs`.
To do this, load a single subject EEG dataset (with channel information added) and enter the following into the command line:

```
chaninfo = EEG.chaninfo;
chanlocs = EEG.chanlocs;
```

You can then save these structures `chaninfo` and `chanlocs` into a .mat file for use with DDTBOX.
Save this file somewhere within the directory `bdir` as set in the EEG decoding configuration script, for example under the subdirectory `locations`.


## Step 2: Create a group-level analysis configuration script

Next we need to create a group-level analysis configuration script, to tell DDTBOX how we want to run our analyses. 

The easiest way to do this is to make a copy of the example group-level analysis configuration script `EXAMPLE_analyse_decoding_results.m`. 
Save a copy of this script with a new name, for example `FLANKER_analyse_decoding_results.m`. 

As we did for the decoding EEG data tutorial, we will then need to adjust each setting based on the type of group-level analyses that we want to run. 
Please note that we have removed semicolons from our example settings, but you may want to include these to prevent MATLAB from printing your settings to the command line.

First we should specify the location of our single subject decoding results files in `output_dir`.
For example: `output_dir = 'Users/myusername/DDTBOX tutorial/decoding results/'`

Each single-subject decoding results file was saved with a prefix, defined by `study_name` in the single subject decoding configuration script.
Set `study_name` to be the same as that which you defined in the decoding configuration script. 
If you are using the group-level analyses tutorial dataset, set  
`study_name = 'FLANKER'`

We also need to set the base directory `bdir` as the channel information files are located within this directory. 
You can use the same `bdir` path that you set in the decoding EEG data tutorial. 
Otherwise, set a directory and copy the channel locations file into that directory.
For example: `bdir = '/Users/myusername/DDTBOX tutorial/'`

### Selecting subjects and discrimination groups for analyses

The next section of the configuration script allows us to select which single subject decoding results to include in the group-level analyses. 
In this study we have 40 subject datasets, so we set `sbjs_todo = [1:40]`.

We also need to specify the discrimination group that we are using for analyses.
Each discrimination group is defined later in the script and contains informations about the conditions and data used for classification or regression.
In this study there is only one discrimination group (correct vs. errors), so we set `dcg_todo = [1]`.
We will not be using cross-condition decoding, so we set `cross = 0`.

### Specifying information about the EEG data

EEG dataset information is used for plotting of group-level results. 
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
Here the channel locations file, called `channel_inf.mat` is stored in a directory named `locations` within the base directory.

```
channel_names_file = 'channel_inf.mat'
channellocs = [bdir, 'locations/']
```

### Defining conditions and discrimination groups

The condition labels and discrimination group information should be the same as set in the [EEG decoding tutorial configuration script](). *Link to the page with this script example*
To complete this section you can just copy the settings from that script, however we will go through the settings again here.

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
We will go through settings for using both t tests and the minimum statistic method, so that we can compare the results using each method later in the tutorial. 
However, first we will go through some general settings shared by both methods.

In the `group level analysis and plotting parameters` section we can ignore the first two settings, `allchan` and `relchan` as these only apply to temporal decoding. 
We can just set `allchan = 1` and `relchan = []`.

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

Next we must define the critical p-value. 
We will follow standard convention in psychology (alpha level 0.05) and set `pstats = 0.05`.

The value for the next setting `group_level_analysis` depends on whether we will use t tests or the minimum statistic method. 

- For the minimum statistic method set `group_level_analysis = 1`. 
- For t tests set `group_level_analysis = 2`.


### Settings for the minimum statistic method

There are only two settings for the minimum statistic method: `P2` and `minstat_multcomp`. 

The setting `P2` determines the number of second-level permutations to generate when creating the null hypothesis distribution.
Following the example in Allefeld et al. (2016) we will use `P2 = 10^7` second-level permutations, however this many permutations takes a long time to generate, so you could just use `P2 = 100000` for this tutorial.

The next setting specifies whether we will plot our results with multiple comparisons corrections.
We plot corrected results, so we set `minstat_multcomp = 1`.

### Settings for t tests

Following Bode & Stahl (2014) we will test against the permutation decoding results instead of theoretical chance by setting `permstats = 2`. 
We will test against the average accuracy across all permutation analysis repetitions and set `drawmode = 1`. 
For our analyses we are only interested in identifying decoding accuracies that are above the accuracies in the permutation distribution, and so we will use right-tailed t tests by setting `groupstats_ttest_tail = 'right'`.
To follow Bode & Stahl (2014) we will use student's t rather than the more robust Yuen's t, and so set `use_robust = 0`.
The parameter `trimming` does not need to be set when using Student's t.

```
permststs = 2
drawmode = 1
groupstats_ttest_tail = 'right'
use_robust = 0
```

The next set of parameters refer to multiple comparisons corrections. 
We will use the strong family-wise error rate control method based on permutation testing, with 5000 permutations to generate the null distribution.
The `ktms_u` and `cluster_test_alpha` settings do not need to be set for our chosen multiple comparisons correction method.

```
multcompstats = 3
n_iterations = 5000
```

### Options for plotting classifier accuracy results

Once we have done the hard work of data analysis we want to see our results, so we tell DDTBOX to show us the decoding results, permutation decoding results, and to indicate statistically-significant time windows (corrected for multiple comparisons). 
We will plot group mean classification accuracy scores, and so don't need to worry about the trimming parameters.

```
disp.on = 1
permdisp = 1
disp.sign = 1
plot_robust = 0
plot_robust_trimming = 20
```

### Options for feature weights analyses

We are now at the last section in the configuration script, and almost ready to run our group-level analyses. 
We just need to configure our feature weights analyses.
Feature weights analyses are usually performed after running group-level analyses once to get the classification accuracy results. 
For example, Bode & Stahl analysed feature weights only for those time windows which showed statistically significantly above chance decoding accuracy; feature weights are very difficult to interpret if we cannot determine whether there is decodable information present in the first place.

We want to analyse feature weights corrected using the [Haufe et al. (2014)](dx.doi.org/10.1016/j.neuroimage.2013.10.067) method, so we set `fw.do = 1` and `fw.corrected = 1`.
We will use a critical alpha of 0.05, so we set `fw.pstats = 0.05`.
Student's t test will be used for feature weights analyses, so we set `fw.use_robust = 0` and do not need to set `fw.trimming`.
As we are only interested in feature weights with z-scores above zero, we set `fw.ttest_tail = 'right'`.
We will use the permutation test for multiple comparisons corrections by setting `fw.multcompstats = 3`.
. For the permutation test we will generate 5000 permutations to get good probability coverage across the null hypothesis distribution, and so set `fw.n_iterations = 5000`.
As we are not using the KTMS multiple comparisons correctio procedure we do not need to set `fw.ktms_u`.

```
fw.do = 1
fw.corrected = 1
fw.pstats = 0.05;
fw.use_robust = 0
fw.trimming = []
fw.ttest_tail = 'right'
fw.multcompstats = 3
fw.n_iterations = 5000
```

Finally, we need to specify how to plot the feature weights results. 
We will display a matrix of feature weights across all channels, averaged over selected time windows by setting `fw.display_matrix = 1`. 
We will also plot scalp maps of the group-average of the z-scored feature weights, averaged across all selected time windows. 
We will also plot feature weights maps thresholded by statistical significance, with separate plots for results corrected and not corrected for multiple comparisons.

```
fw.display_matrix = 1
fw.display_average_zmap = 1
fw.display_average_uncorr_threshmap = 1
fw.display_average_corr_threshmap = 1
```

In this tutorial we will not plot separate feature weights results scalp maps for each selected time window.
However you can plot these if you wish by changing each the following settings to 1.

```
fw.display_all_zmaps = 0
fw.display_all_uncorr_thresh_maps = 0
fw.display_all_corr_thresh_maps = 0
```

## Step 3: Run group-level analyses and plot the results

We are now ready to run the group-level analyses.

*Go through group-level analyses and record the prompted input settings - explain these and what to enter for each.*

*Include what to input when prompted after running the group-level analyses script (i.e. the last time window to analyse - just analyse them all)*


*Show examples of outputs from each analysis method, and annotate the results figures. Also explain the statistical outputs in the GROUPRES file. Perhaps write an example results section to show how these outputs are integrated into results text in a manuscript*

















