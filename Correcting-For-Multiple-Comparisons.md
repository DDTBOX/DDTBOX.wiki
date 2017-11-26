This page provides some background information about multiple comparisons corrections and error rate control, and then lists the correction methods implemented in DDTBOX.

## Why do we correct for multiple comparisons?

Before describing the multiple comparisons correction methods in DDTBOX we will first describe some core concepts relating to error rate control. Readers familiar with these concepts as they relate to EEG and ERP analyses can safely skip this section. 

Error rate control is a surprisingly controversial area of statistical theory and practice; many researchers do not agree on exactly when and how to correct for multiple comparisons.
We hope that this section provides some context for making informed decisions about when and how you should correct for multiple comparisons in DDTBOX MVPA analyses (and in your research more generally).

The multiple comparisons correction methods in DDTBOX are written as  standalone functions, which can easily be used in analyses of other types of data.
These functions only require a vector of p-values from each test, or the data from each condition, as well as some simple configuration settings as listed in the description of each method below.

DDTBOX multiple comparisons correction functions all begin with the name `multcomp`, for example `multcomp_holm_bonferroni`.
If you would like to use these multiple comparisons corrections in your own work, see the `help` pages for each function by typing `help` followed by the function name into the MATLAB command line, e.g. `help multcomp_fdr_bh`.

### Core concepts of error rate control

Null hypothesis statistical testing (NHST) as commonly performed using frequentist statistics has a strong focus on error rate control. 
More specifically, we are usually concerned about controlling the proportion of type 1 errors (i.e. rejecting the null hypothesis when there is no real effect present).
We usually set an alpha level for each test, and p-values below this alpha level are labeled as statistically significant.
This alpha level is typically set at 0.05 by convention. 
When the data do not strongly violate the assumptions of the statistical test (and in the absence of dubious-but-prevalent research practices like [p-hacking](http://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.0020124)), we expect to see type-1 errors around 5% of the time when using this alpha level.

However, if we perform a large number of different tests in relation to a hypothesis then the probability of a false positive within this 'family' of tests rises above the error rate of each individual test.
That is, the probability that at least one of these result is a type 1 error rises above 0.05.
This probability is known as the **family-wise error rate**.

The family-wise error rate rises with the number of tests included in the family.
We can easily verify this by simulation - the figure below shows the results of a simulation in which two samples of 50 data points were generated from the same Gaussian distribition (i.e. there were no true differences in the processes that generated the data).
These samples were compared using a paired-samples t test, and the result (reject or don't reject null hypothesis) was recorded (remember that all rejected null hypotheses in this simulation are type 1 errors).
The simulation was then repeated 1000 times and then rerun using different family sizes (numbers of independent random samples and corresponding hypothesis tests, ranging from 1 to 50).

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/FWER-Sim-Results.png)

The resulting figure shows the familywise error rate as a function of the number of independent tests (note that here the y-axis value of 1 means 100%, 0.5 means 50%, etc).
We can see that the probability of making at least one type 1 error somewhere within the family of tests increases quickly as we add more tests.
For example, with 10 tests in the family the estimated familywise error rate is approximately 35%.
A central concept of multiple comparisons correction methods is to compensate for this increase in the familywise error rate.

### Defining a family of tests 

A family of tests can be broadly defined as "any collection of inferences for which it is meaningful to take into account some combined measures of errors" ([Hochberg & Tamhane, 1987](http://onlinelibrary.wiley.com/book/10.1002/9780470316672), p.5). 
There has been much confusion and debate regarding how (and when) we should correct for multiple comparisons (for some recent insights on this issue see blog posts by [Daniel Lakens](http://daniellakens.blogspot.com.au/2016/02/why-you-dont-need-to-adjust-you-alpha.html), [John Kruschke](http://doingbayesiandataanalysis.blogspot.com.au/2016/10/should-researchers-be-correcting-for.html) and [Dorothy Bishop](http://deevybee.blogspot.com.au/2013/06/interpreting-unexpected-significant.html)). 

The families of tests (and the respective numbers of comparisons) are defined by your theoretical questions, or the 'inferences of interest'.
In this explanation we adopt the view of [Hochberg & Tamhane (1987, p.6)](http://onlinelibrary.wiley.com/book/10.1002/9780470316672): If "inferences are unrelated in terms of their content or intended use (although they may be statistically dependent), then they should be treated separately and not jointly. If a decision (or conclusion) is to be based on these inferences and its accuracy depends on some joint measure of erroneous statements in the given set of inferences, then that collection of inferences should be considered jointly as a family". 
Stated differently, if you run multiple statistical tests, but each test is related to a different and unrelated hypothesis, then you do not need to correct for multiple comparisons (as each test is in it's own 'family'). 
However, if you have a single hypothesis or theory that relies on a combination of tests (for example in an ANOVA model hypothesis A predicts both an interaction and a main effect) then these tests should be included in the same family. 
In exploratory research, where any tested effect would be of interest, you should correct for all conducted tests (and then replicate these findings in a confirmatory study).

Analyses in DDTBOX often involve performing decoding analyses over a large number of successive time windows. 
This allows us to assess the time windows at which we can differentiate patterns of EEG (or other) responses relative to a stimulus, behavioural response or other event. 
Because all of our tested time windows are potentially interesting (i.e. related to our hypothesis), each time window (with one test per time window) is included in the 'family'. 
Searching over a very large time range can involve more tests, involving more severe multiple comparisons corrections and reduced statistical power. 
Restricting your time window of interest _a priori_ based on theoretical considerations is a powerful way to retain power and sensitivity in your analyses.

### Temporal autocorrelation of EEG signals

EEG amplitude data often exhibits substantial *temporal autocorrelation*, which means that EEG potential amplitudes are highly correlated across timepoints in epoched data.
By knowing the amplitude at one timepoint you can predict the range of plausible amplitudes at nearby timepoints because EEG waveforms are often somewhat smooth and continuous.
MVPA results may also be highly similar across analysis time windows due to this temporal autocorrelation.

This aspect of EEG data also means that the statistical tests that we perform are not completely independent across time windows.
Consequently, the number of truly independent tests that were are performing can be much lower than the number of analysis time windows in our decoding analyses.
Some multiple comparisons correction methods can exploit the properties of temporal autocorrelation to give us substantially more power to detect effects compared to methods like the Bonferroni correction (which assumes independence across all tests).
Such methods implemented in DDTBOX include permutation testing based on maximum t-statistics, and cluster-based permutation tests.
Both of these correction methods flexibly adapt to the level of temporal autocorrelation to consistently achieve a good balance between error rate control and sensitivity to detect real effects.

## Types of error rate control

There are several types of error rates that are widely-used in the statistics and experimental research literature. 
The type of error rate control that you use will affect the sensitivity or power of your tests, but also the inferences which you can draw from your test results. 
Selecting an appropriate multiple comparisons correction method can be difficult, as these error rates are not often clearly differentiated in the literature. 
This section is an attempt to explain each type of error rate, and list the respective corrections available in DDTBOX. 

For an accessible and highly-relevant introduction to multiple comparisons in ERP research see [Groppe et al. (2011)](https://dx.doi.org/10.1111/j.1469-8986.2011.01273.x). 
This review contains a clear discussion of how some correction methods can take advantage of the signal features of EEG data (for example strong temporal autocorrelation). 
DDTBOX includes many of the correction methods described in the Groppe et al. paper. For a more general review of error rate control procedures see [Farcomeni (2008)](https://dx.doi.org/10.1177/0962280206079046).

### The family-wise error rate (FWER)

There are two types of family-wise error rate control: strong and weak.
**Strong FWER control** methods are the most widely used understood; such corrections control the probability that there is at least one type-1 error in a family of tests.
**Weak FWER control** instead ensures that the probability of at least one type-1 error is controlled only if there are no real effects present in the data.

There are some subtle distinctions between these types of error rate control, as discussed in Groppe et al. (2011).
One important distinction is that with weak FWER control you can be confident that there is at least some effect in the data, but you can be less confident about the which statistically-significant test results represent true effects and which effects are type-1 errors.
With strong FWER control you can be more confident about each individual test result, as the probability of *any* test result being a type-1 error is controlled at the set alpha level.

In DDTBOX weak FWER corrections are useful for detecting the presence of data patterns that discriminate between conditions, but provide only an approximate estimate of the onset and duration of such effects. 
In contrast, strong FWER correction methods allow much more confidence about the exact onset and duration of decodable information, but are more conservative and more severely limit sensitivity to detect true effects.

Strong FWER control methods in DDTBOX are:

- Bonferroni
- Holm-Bonferroni
- Permutation tests based on maximum t statistics

Weak FWER control methods in DDTBOX are:

- Cluster-based permutation tests using the cluster mass statistic
- False discovery rate control procedures

### The generalised family-wise error rate (GFWER)

As described above, the FWER is defined as the probability of finding at least one false positive within a family of tests.
This concept can be viewed as a special case of the generalised FWER, which is the probability of finding at least **n** false positives within a family of tests.
By setting **n** to a value higher than 1 we can decide to tolerate some false positives, and in exchange we are able to use correction methods that less conservative, granting more sensitivity to detect real effects when they exist.

By allowing some false positives, we can often increase our power to detect real effects by a surprising amount (especially relative to strong FWER control procedures).
However, we lose the ability to discern exactly which effects are likely to be true and which are likely to be type-1 errors.
Because of this, GFWER control procedures may be most useful in identifying the approximate (but not exact) onsets and offsets of an effect in time. 

GFWER control methods in DDTBOX are:

- Generalised family-wise error rate control using permutation tests

### The false discovery rate (FDR)

A popular alternative to controlling the FWER is to instead control the false discovery proportion, or the proportion of statistically-significant results which are false positives.
This approach has been widely used in DNA microarray studies to identify certain genes (e.g. those that show different levels of expression among groups) as candidates for more intensive study.
A central idea underlying these corrections is that we retain power to detect real effects, while reducing the number of spurious results.
FDR corrections also have some very interesting connections with Bayesian approaches to large-scale multiple testing, as described in chapter 15 of [Efron & Hastie (2016)](https://web.stanford.edu/~hastie/CASI/).

False discovery rate control methods control the average proportion of false discoveries (type-1 errors) with respect to the number of detected real effects.
By extension, if there are no real effects in the data then these procedures also control the weak FWER.

One important thing to note is that FDR control measures control the *average* proportion of false discoveries; there appears to be a wide range of possible proportions of false positive results using the corrections described below, which will often exceed the nominal alpha level in individual studies.

Methods which control the false discovery rate are:

- Benjamini-Hochberg false discovery rate control
- Benjamini-Krieger-Yekutieli false discovery rate control
- Benjamini-Yekutieli false discovery rate control


## Multiple comparisons correction methods implemented in DDTBOX

DDTBOX provides several options for multiple comparisons correction procedures.
Many of these have been adopted from methods used in mass univariate analysis of ERPs, which take advantage of the signal correlations across time points and electrodes in EEG data. 

These methods differ with regard to their ability to detect real effects, but also with regard to the inferences that can be made from results of each corrected family of tests.
For more information on these methods and a useful tutorial on multiple comparisons corrections see [Groppe et al. (2011)](http://onlinelibrary.wiley.com/doi/10.1111/j.1469-8986.2011.01273.x/full).
The site for David Groppe's [Mass Univariate ERP Toolbox](http://www.openwetware.org/wiki/Mass_Univariate_ERP_Toolbox) also contains some useful advice, as well as examples of how to write up the results of tests with multiple comparisons corrections (in the tutorials section).

The options available in DDTBOX are:

1. No correction for multiple comparisons
2. Bonferroni correction
3. Holm-Bonferroni correction
4. Permutation testing based on maximum t statistics
5. Cluster-based permutation testing using cluster mass
6. Generalised family-wise error rate control using permutation tests
7. Benjamini-Hochberg false discovery rate control
8. Benjamini-Krieger-Yekutieli false discovery rate control
9. Benjamini-Yekutieli false discovery rate control

The algorithms used by each method are described below.
The outputs of each correction method are also listed, which can be accessed by loading the group results file into the MATLAB workspace.
The group results file is located in the output directory, and is prefaxed by the study name followed by `_GROUPRES`.

### No correction for multiple comparisons

This option does not control for multiple comparisons.

#### Outputs

- `ANALYSIS.RES.h_ttest` - Null hypothesis test results for each analysis time window (1 = reject / 0 = don't reject)

---

### Bonferroni correction

The Bonferroni correction (Dunn, [1959](https://dx.doi.org/10.1214/aoms/1177706374), [1961](https://dx.doi.org/10.1080/01621459.1961.10482090)) divides the critical alpha level (e.g. commonly 0.05) by the number of tests.
P-values that are smaller than this adjusted alpha level are declared statistically significant.
This method controls the family-wise error rate, but can be overly conservative when there are a large number of tests (and so may often fail to detect real effects).

This method has been popular because it controls the familywise error rate across a very wide range of conditions (many competing multiple comparisons corrections only control strong FWER control in certain situations).
However, the Holm-Bonferroni and maximum statistic permutation test methods offer the same type of error rate control under the same conditions, while being more powerful than the Bonferroni method to detect real effects.

#### Outputs

- `ANALYSIS.RES.h_ttest` - Corrected null hypothesis test results (1 = reject / 0 = don't reject)

- `ANALYSIS.RES.bonferroni_adjusted_alpha` - The corrected alpha level (p-values lower than this are declared statistically significant)


---

### Holm-Bonferroni correction

The Holm-Bonferroni correction ([Holm, 1979](http://www.jstor.org/stable/4615733)) controls the strong FWER but is less conservative than the Bonferroni correction.

The method is described as follows:

1. Conduct *m* tests (for example using paired-samples t tests or Yuen's t).

2.	Sort the resulting p-values from lowest to highest: p(1), p(2) ... p(m).
p(1) refers to the smallest p-value, and so H(1) refers to the null hypothesis test with the smallest p-value.
p(2) refers to the second smallest p-value, p(3) refers to the third smallest p-value, and so on.

3. Set *k* = 1.

4. Check whether p(k) is larger than the critical alpha level / (m + 1 - k).

5. If p(k) is larger than this value, then do not reject the null hypothesis H(k) and stop the procedure.
If the procedure is stopped then all untested null hypotheses H(k + 1) ... H(m) are also not rejected.
If p(1) is not larger than this value, then reject null hypothesis H(k).

6. If the procedure has not been stopped then repeat steps 4 and 5 for k = 2, k = 3, ... k = m.


#### Outputs

- `ANALYSIS.RES.h_ttest` - Corrected null hypothesis test results (1 = reject / 0 = don't reject)

- `ANALYSIS.RES.holm_adjusted_alpha` - The corrected alpha level (p-values lower than this are declared statistically significant)

---

### Permutation tests based on maximum t statistics

This option uses the approach described in [Blair and Karniski (1993)](https://dx.doi.org/10.1111/j.1469-8986.1993.tb02075.x) for multiple comparisons corrections using ERP data.
Their method controls the strong FWER but is usually more sensitive to detect effects compared to the Bonferroni and Holm-Bonferroni corrections.

A similar approach is used in the minimum statistic-based method, except that the minimum statistic is substituted for the t statistic. 
For more details see [Allefeld et al. (2016)](https://dx.doi.org/10.1016/j.neuroimage.2016.07.040).

The method is implemented in DDTBOX as follows:

1.	Run paired-samples t-tests for each analysis time window and record t statistics resulting from each test.
2.	For each time window generate a permutation sample of decoding accuracies (randomly switching condition labels between the actual and permuted-labels decoding results, or the actual results and the theoretical chance level).
3.	Repeat step 2 B times (B = number of permutations to use).
B should be set as at least 1000 for inferences using a critical alpha of p = 0.05, and at least 5000-10000 for inferences using a cutoff of p = 0.01.
4.	For each set of permutations (i.e. one permutation sample for each time window makes a set of tests) calculate the maximum absolute t-value (i.e. the maximum t-value, regardless of whether this is positive or negative).
For example, get the 1st permutation sample for each time window and then find the maximum absolute t-value, and then get the 2nd permutation sample for each time window and find the maximum absolute t-value, etc.
5.	Calculate the 95th percentile of the distribution of these maximum t-values. This is the adjusted statistical significance threshold.
6.	Check whether each of the original tests (not using the permutation samples) gives a t-value above the statistical signifiance threshold.
Tests yielding larger absolute t-values (positive or negative) than the threshold are declared statistically significant.
All other tests are not declared statistically-significant. 
P-values for each test are calculated as the proportion of maximum t-values from the null distribution that are larger than the observed t-value for each test.
For example, if 9% of the maximum t-values from the null distribution are larger than the t-value for a given analysis time window, then the p-value for the test on that time window is 0.09.


#### Outputs

- `ANALYSIS.RES.h_ttest` - Corrected null hypothesis test results (1 = reject / 0 = don't reject)

- `ANALYSIS.RES.p_ttest` - Adjusted p-values for each test

- `ANALYSIS.RES.critical_t` - The critical t value (results showing absolute t values larger than this declared statistically significant)

---

### Cluster-based permutation tests using the cluster mass statistic

Cluster-based permutation testing ([Bullmore et al., 1999](https://dx.doi.org/10.1109/42.750253), see also [Maris & Oostenveld, 2007](https://dx.doi.org/10.1016/j.jneumeth.2007.03.024)) is a method that is very sensitive for detecting effects that span several adjacent time windows.
It is similar to the Blair-Karniski method described above, but uses test statistics derived from clusters (i.e. groups of temporally adjacent statistically significant effects).
This approach takes advantage of the fact that real effect in EEG data are often correlated over time.
Consequently, real effects may be spread over many adjacent time windows, whereas spurious chance effects are more likely to be limited to an isolated time window.

The method is implemented in DDTBOX as follows:

1.	Run paired samples t-tests on each of the time windows and record t statistics from each test.
For adjacent t-tests which are statistically significant at some specified threshold (e.g. 0.05) add these t scores to generate a cluster statistic.
Isolated statistically significant tests are also treated as separate clusters.
2.	For each time window generate a permutation sample of decoding accuracies (randomly switching condition labels between the actual test and permutation results, or the actual results and the theoretical chance level).
3.	Repeat step 2 B times (B = number of permutations to use).
B should be set to at least 1000 for inferences using a critical alpha of p = 0.05, and at least 5000-10000 for inferences at p = 0.01.
4.	For each permutation find the maximum cluster mass (sum of t scores across adjacent statistically significant tests) within the set of tests.
Adjacent statistically-significant tests that change sign (i.e. a positive difference switching to a negative difference) are assigned to different clusters.
5.	Calculate the nth percentile of the distribution of maximum cluster mass statistics (for example 95th percentile for a critical alpha of 0.05).
This becomes the adjusted statistical significance threshold.
6.	Check whether each cluster in the original (non-permutation) tests gives a cluster mass above the threshold.
Tests in clusters with larger cluster masses than the threshold are declared statistically significant.
All other tests are not declared statistically-significant.
Cluster-level p-values are defined as the proportion of the maximum cluster mass distribution that is larger than the mass of each cluster in the oberved data. 
For example, if 7% of null distribution maximum cluster masses are larger than a given cluster, then the p-value for that cluster is 0.07.

Cluster-based permutation tests control the family-wise error rate in the weak sense.
Weak family-wise error rate control means that the type 1 error rate control is guaranteed only when all tested null hypotheses are true (i.e. there are no real effects in the data).
This means that cluster-based permutation tests are very good at detecting effects, but one cannot be sure of the exact onset or offset of the effect.
When the precise timing of an effect is important to your research question, then the Blair-Karniski method will be more appropriate (but is much more conservative).

Cluster-based permutation test results are also influenced by the critical alpha level used to determine whether individual tests are statistically significant (and so whether they are included in clusters).
A threshold of p = 0.05 is useful for detecting smaller effects that persist over many time windows, but may lack the sensitivity to detect effects that are limited to a single time window.
Stricter thresholds such as p = 0.01 are useful for detecting stronger effects isolated to a single time window when these effects give very large t statistics, but are less effective at detecting weaker broadly-distributed effects over time.
Note that the cluster-forming threshold and the critical alpha level of the test can differ (e.g. a cluster-forming threshold of 0.01 can be used with a critical alpha of 0.05).

#### Outputs

- `ANALYSIS.RES.h_ttest` - Corrected null hypothesis test results for each analysis time window (1 = reject / 0 = don't reject)

- `ANALYSIS.RES.critical_cluster_mass` - The critical cluster mass value (clusters showing absolute cluster mass values larger than this declared statistically significant)

- `ANALYSIS.RES.n_sig_clusters` - The number of statistically significant clusters in the results

- `ANALYSIS.RES.cluster_masses` - The cluster mass values of each identified cluster in the results, whether statistically significant or not

- `ANALYSIS.RES.cluster_sig` - Marks whether each identified cluster in the data is statistically significant (1 - yes / 0 = no)

- `ANALYSIS.RES.cluster_p` - The p-value assigned to each cluster

---

### Generalised family-wise error rate control using permutation tests

This method controls the generalised family-wise error rate, which means that, with probability alpha (e.g. 0.05), that the number of false discoveries does not exceed a set parameter *u*.
As *u* increases (and more false discoveries are allowed) the power of this method greatly increases, allowing more real effects to be detected.
If *u* parameter is set to 0, then this procedure is the same as the Blair-Karniski method described above.

The method used in DDTBOX is by [Korn, Troendle, McShane and Simon (2004)](http://www.sciencedirect.com/science/article/pii/S0378375803002118) as described in [Groppe, Urbach and Kutas (2011)](http://onlinelibrary.wiley.com/doi/10.1111/j.1469-8986.2011.01273.x/full).
The method is implemented as follows:

1.	For *m* tests, sort p-values from the entire family of tests from smallest to largest.
2.	Automatically reject the *u* null hypotheses with the smallest p-values. 
The p-values for the automatically-rejected null hypotheses are set to zero.
3.	For the remaining m – u hypotheses obtain the adjusted p-values and perform hypothesis tests using the Blair-Karniski permutation test, but for each permutation sample extract the u + 1th largest absolute t statistic to create the null hypothesis distribution and statistical significance theshold. 

#### Outputs

- `ANALYSIS.RES.h_ttest` - Corrected null hypothesis test results for each analysis time window (1 = reject / 0 = don't reject)

- `ANALYSIS.RES.t_values` - t values resulting from tests at each time window

- `ANALYSIS.RES.critical_t` - The critical t value (results showing absolute t values larger than this declared statistically significant)

- `ANALYSIS.RES.ktms_u` - The *u* parameter used in the KTMS method.

---

### False discovery rate control methods

False discovery rate (FDR) control is a more powerful alternative to strong family-wise error rate control, based on controlling the expected (average) proportion of false discoveries (mistakenly-rejected null hypotheses or Type 1 errors) relative to the total number of rejected null hypotheses.
These procedures provide only weak family-wise error rate control, however the number of false discoveries is usually much smaller than the number of real effects found using this procedure.

The FDR control procedures described below differ with regard to their underlying assumptions and their level of conservativeness.
The [Benjamini-Hochberg procedure](http://www.jstor.org/stable/2346101) assumes that individual analysis time windows (within the family of tests) are independent or positively correlated.
The [Benjamini-Krieger-Yekutieli procedure](https://dx.doi.org/10.1093/biomet/93.3.491) assumes that results at each time window are independent (i.e. not positively or negatively correlated).
The [Benjamini-Yekutieli procedure](https://dx.doi.org/10.1198/016214504000001907) does not make assumptions about the independence or correlations of results across time windows, but is more conservative than the other FDR control procedures.
For a more detailed discussion of the properties of false discovery rate control see [Groppe, Urbach and Kutas (2011)](http://onlinelibrary.wiley.com/doi/10.1111/j.1469-8986.2011.01273.x/full) and [Romano et al. (2008)](https://dx.doi.org/10.1177/0962280206079046).


#### Outputs

- `ANALYSIS.RES.h_ttest` - Corrected null hypothesis test results for each analysis time window (1 = reject / 0 = don't reject)

- `ANALYSIS.RES.bh_crit_alpha` - The adjusted critical alpha level for the Benjamini-Hochberg method (p-values smaller than this are declared statistically significant).

- `ANALYSIS.RES.bky_crit_alpha` - The adjusted critical alpha level for the Benjamini-Krieger-Yekutieli method 

- `ANALYSIS.RES.by_crit_alpha` - The adjusted critical alpha level for the Benjamini-Yekutieli method.


## Comparing multiple comparisons correction methods

Examples and simulation results coming soon!

