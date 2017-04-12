## When do we need to correct for multiple tests?

Before describing the multiple comparisons correction methods in DDTBox we will first describe some core concepts relating to error rate control. Readers familiar with these concepts can skip to the descriptions of each method. Error rate control is a controversial area of statistical theory and practice. We hope that this background information provides context for when you should correct for multiple comparisons in DDTBox MVPA analyses.

### Core concepts of error rate control

_describe the core idea behind error rates and why this is important in NHST_

### Defining a 'family' of tests 

A family of tests can be broadly defined as "any collection of inferences for which it is meaningful to take into account some combined measures of errors" ([Hochberg & Tamhane, 1987)](http://onlinelibrary.wiley.com/book/10.1002/9780470316672), p.5). This has led to much confusion and debate regarding how (and when) we should correct for multiple comparisons (for some recent insights on this issue see blog posts by [Daniel Lakens](http://daniellakens.blogspot.com.au/2016/02/why-you-dont-need-to-adjust-you-alpha.html) and [John Kruschke](http://doingbayesiandataanalysis.blogspot.com.au/2016/10/should-researchers-be-correcting-for.html)). 

The families of tests (and the number of comparisons) is defined by your theoretical questions, or 'inferences of interest'. In this explanation we adopt the view of [Hochberg & Tamhane (1987, p.6)](http://onlinelibrary.wiley.com/book/10.1002/9780470316672): If "inferences are unrelated in terms of their content or intended use (although they may be statistically dependent), then they should be treated separately and not jointly. If a decision (or conclusion) is to be based on these inferences and its accuracy depends on some joint measure of erroneous statements in the given set of inferences, then that collection of inferences should be considered jointly as a family". Stated differently, if you run multiple statistical tests, but each test is related to a different and unrelated hypothesis, then you do not need to correct for multiple comparisons (as each test is in it's own 'family'). However, if you have a single hypothesis that relies on a combination of tests (for example in an ANOVA model hypothesis A predicts an interaction and a main effect) then these tests are included in the same family. In exploratory research where any tested effect would be of interest you should correct for all conducted tests.

In DDTBox we often perform decoding over a large number of successive time windows. This allows us to assess the time windows at which we can differentiate patterns of EEG (or other) responses relative to a stimulus, behavioural response or other event. Because all of our tested time windows are potentially interesting (i.e. related to our hypothesis), each time window (with one test per time window) is included in the 'family'. Searching over a very large time range can involve more tests, involving more severe multiple comparisons corrections and reduced power. Restricting your time window of interest _a priori_ based on theoretical considerations is a powerful way to retain power and sensitivity in your analyses.

### Dependency of EEG signals

_Describe temporal autocorrelation and state that we can exploit this using certain multiple comparisons procedures_


## Types of error rate control

There are multiple types of error rates used in the statistics and research literature. The type of error rate control that you use will affect the sensitivity or power of your tests, but also the inferences which you can draw from your test results. Selecting an appropriate multiple comparisons correction method can be difficult, as these error rates are not often clearly differentiated in the research literature. This section is an attempt to explain each type of error rate and the associated error rate corrections available in DDTBox. 

For an accessible introduction to multiple comparisons in ERP research see [Groppe et al. (2011)](dx.doi.org/10.1111/j.1469-8986.2011.01273.x). This review contains a clear discussion of how some correction methods can take advantage of the signal features of EEG data (for example strong temporal autocorrelation). DDTBox includes many of the correction methods mentioned in the Groppe et al. paper. For a more general review of error rate control procedures see [Farcomeni (2008)](dx.doi.org/10.1177/0962280206079046).

### The family-wise error rate (FWER)


_Describe strong FWER and weak FWER control_

_Describe methods in DDTBOX to control strong and weak FWER_



### The generalised family-wise error rate (GFWER)




### The false discovery rate (FDR)



### The false discovery proprition (FDP)



## Multiple comparisons correction methods in DDTBox




