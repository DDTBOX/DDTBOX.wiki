
This page contains some general advice regarding how to run multivariate pattern classification/regression analyses, as well as some examples of published articles using DDTBOX.

We will update this page regularly with new pieces of advice and publications relevant to MVPA methodology and neuroimaging.


## Advice on running multivariate pattern classification/regression analyses

A tutorial review on MVPA methods for EEG/MEG can be found in [Grootswagers et al., (2016)](https://dx.doi.org/10.1162/jocn_a_01068).
Their paper contains a nice overview of key methodological issues, as well as advice regarding how to optimise the performance of multivariate classifiers.

A discussion of how to interpret feature weights from multivariate classifiers is in [Haufe et al. (2014)](https://dx.doi.org/10.1016/j.neuroimage.2013.10.067).
The central point of this article is that feature weights, as derived directly from classifiers, are influenced by both the sources of data patternst that differ between experimental conditions, and sources of noise that co-occur across such conditions.
The authors provide a useful feature weights correction method to account for this issue, which is also implemented in DDTBOX.
For an overview and some examples of corrected and uncorrected feature weights, see the section in the wiki on [Feature weight analyses](https://github.com/DDTBOX/DDTBOX/wiki/Feature-Weight-Analyses#corrected-and-uncorrected-feature-weights).

[van Driel et al. (2019)](https://www.biorxiv.org/content/10.1101/530220v1.abstract) highlight some unintended consequences that high-pass filtering artefacts can have on decoding accuracy measures, and show that high-pass filter settings that are conventional in ERP analyses can be problematic in some applications of MVPA to event-related EEG responses.

[Quax et al. (2019)](doi.org/10.1016/j.neuroimage.2019.03.069) highlight instances whereby eye movements can lead to above-chance decoding accuracy and particular patterns in temporal generalisation matrices. They also show an instance in which these effects can occur for centrally-presented stimuli, and offer a discussion of how eye movements can influence responses at both frontal and occipital channels in EEG data.

[Hosseini et al. (2020)](https://www.sciencedirect.com/science/article/pii/S0149763420305868) show that optimisation of the decoding algorithm parameters (e.g., the cost value, various kernel settings) can lead to spurious decoding results, and that cross-validation does not provide a safeguard against this overfitting by parameter optimisation. 

## Interpreting results from multivariate decoding analyses

This paper by [Hebart and Baker (2017)](http://www.biorxiv.org/content/early/2017/07/02/158493) discusses the inferences that can be made using univariate analyses (an 'activation-based' approach) compared to multivariate decoding (using an 'information-based' approach).
Their paper also discusses how these approaches have been partly conflated in the neuroimaging literature, and how this conflation can lead to erroneous inferences of decoding results.

Another paper by [Ritchie, Kaplan and Klein (2017)](http://www.biorxiv.org/content/early/2017/04/15/127233) covers an important distinction between a) the ability to detect patterns of activity that differ across experimental conditions, and b) the presence of information that is actually used in the brain to discriminate between such conditions.
They show,using examples, that a) does not necessarily imply b), a point which is often overlooked in the MVPA neuroimaging literature.

## General reading on machine learning and multivariate classification techniques

A clear, accessible introduction to a range of machine learning techniques can be found in [James, Witten, Hastie & Tibshirani (2013)](http://www-bcf.usc.edu/~gareth/ISL/). More detailed treatments of these methods can be found in statistical learning / machine learning textbooks such as [Hastie, Tibshirani & Friedman (2009; free download)](https://web.stanford.edu/~hastie/Papers/ESLII.pdf), [Murphy (2012)](https://mitpress.mit.edu/books/machine-learning-0) and [Bishop (2009)](http://www.springer.com/gp/book/9780387310732). An engaging history of methods for machine learning (and statistical inference more generally) can be found in [Efron & Hastie (2016)](https://web.stanford.edu/~hastie/CASI/).

## Examples of MVPA of EEG data using DDTBOX

Here are some examples of MPVA using DDTBOX in the published literature:

[Bode, S. & Stahl, J. (2014)](http://doi.org/10.1016/j.biopsycho.2014.10.002). Predicting errors from patterns of event-related potentials preceding an overt response. *Biological Psychology*, 103, 357-369.

[Bode, S., Bennett, D., Stahl, J., & Murawski, C. (2014)](http://dx.doi.org/10.1371/journal.pone.0109070). Distributed patterns of event-related potentials predict subsequent ratings of abstract stimulus attributes. *PLoS ONE*, 9(10), e109070.

[Bode, S., Sewell, D.K., Lilburn, S., Forte, J.D., Smith, P.L., & Stahl, J. (2012)](https://doi.org/10.1523/JNEUROSCI.1708-12.2012). Predicting perceptual decision biases from early brain activity. *Journal of Neuroscience*, 32(36), 12488-12498.

[Quek, G. L., & Rossion, B. (2017)](https://doi.org/10.1016/j.neuropsychologia.2017.08.010). Category-selective human brain processes elicited in fast periodic visual stimulation streams are immune to temporal predictability. *Neuropsychologia*, 104, 182-200.

[Chan, Y.M., Pianta, M.J., Bode, S., & McKendrick, A.M. (2017)](https://doi.org/10.1016/j.neurobiolaging.2017.03.011). Spatio-temporal patterns of event-related potentials related to audiovisual synchrony jugdgments in older adults. *Neurobiology of Aging*, 55, 38-48.

[Turner, W.F., Johnston, P., de Boer, K., Morawetz, C., & Bode, S. (2017)](https://doi.org/10.1016/j.concog.2017.07.006). Multivariate pattern analysis of event-related potentials predicts the subjective relevance of everyday objects. *Consciousness and Cognition*, 55, 46-58.

[Billig, A.J., Davis, M.H., & Clayton, R.P. (2017)](https://doi.org/10.1523/JNEUROSCI.3022-17.2018). Neural decoding of bistable sounds reveals an effect of intention on perceptual organisation. *Journal of Neuroscience*, 38(11), 2844-2853.  

[Ham, K., Kim, K.P., Jeong, H., & Yoo, S.H.(2018)](https://doi.org/10.7580/kjlm.2018.42.2.62). The assessment of eyewitness memory using electroencephalogram: Application of machine learning algorithm. *Korean Journal of Legal Medicine*, 42(2), 62-70.

[Muukkonen, I., Olander, K., Numminen, J., & Selmela, V. (2019)](https://doi.org/10.1101/550038). Spatio-temporal dynamics of face perception. *BioRxiv Preprint*.

