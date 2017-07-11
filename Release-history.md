v1.0
===

This is the first official release of DDTBOX. This release provides many new features, as listed below. 

The code has been restructured so that all EEG dataset and decoding analysis parameters are defined within a single configuration script, which is also used to run MVPA. Group-level analysis functions have been restructured in the same way.

This release includes LIBSVM v3.17 and LIBLINEAR v1.94 packages for support vector machine (SVM) classification and regression. MATLAB executable files for these packages are supplied for linux/windows/mac users.

New features and improvements include:

- A function for automatically converting data epoched in EEGLAB/ERPLAB into DDTBOX-compatible data files. This function an be easily added to most EEG data processing pipelines, and can also be used to create support vector regression (SVR) labels.
- SVM feature weight corrections as described in Haufe et al. (2014).
- Group-level analyses of decoding performance based on the minimum statistic, as described in Allefeld et al. (2016). This method also provides estimates of the prevalence of decodable information in the population.
- Easy configuration and execution of decoding analyses using dedicated configuration scripts.
- Scripts for creating customised plots of single subject and group results.
- A comprehensive wiki providing explanations of how to configure DDTBOX analyses, as well as general advice on good practices for MVPA.

v0.2
====
- Compatibility with LIBLINEAR (for much faster decoding) ([#3](https://github.com/DDTBOX/DDTBOX/pull/3))
- Z-score conversion of input data ([#19](https://github.com/DDTBOX/DDTBOX/pull/19))
- Multiple comparisons corrections for decoding accuracies and feature weights (8 different options) ([#21](https://github.com/DDTBOX/DDTBOX/pull/21))
- Trimmed mean ERPs and Robust versions of paired-samples t-test ([#18](https://github.com/DDTBOX/DDTBOX/pull/18))
- Added a v 7.3 save flag to handle large files (> 2 GB) ([#15](https://github.com/DDTBOX/DDTBOX/pull/15))
- BUGFIX: chance level was used as alpha level ([#11](https://github.com/DDTBOX/DDTBOX/pull/11))
- BUGFIX: when doing cross categorisation, the same trials cannot end up in both the training set and the test set ([#20](https://github.com/DDTBOX/DDTBOX/pull/20))


v0.1
=====
- First public release
- [Zenodo](http://zenodo.org/) used for DOI generation