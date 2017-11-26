# DDTBOX Documentation and Tutorials

Welcome to the DDTBOX wiki!

This documentation explains the core features of the Decision Decoding ToolBOX (DDTBOX) and how this toolbox can be used to perform multivariate pattern analyses (MVPA) on EEG and other types of data.
 
Tutorials on running MVPA and group-level analyses of decoding results are also included. 
The (advanced) sections contain information about the code structure for those who would like to perform nonstandard analyses or contribute to the toolbox.
Other sections contain advice on running MVPA analyses on neuroimaging data, example datasets, and links to relavant literature.

## Contents

[**1. Introduction to DDTBOX**](https://github.com/DDTBOX/DDTBOX/wiki/Introduction-to-DDTBOX)

- The Decision Decoding ToolBOX (DDTBOX)
- External dependencies

[**2. Getting started**](https://github.com/DDTBOX/DDTBOX/wiki/Getting-Started)

- What is DDTBOX, and what does it do?
- Downloading, installing and configuring DDTBOX
- Setting up LIBSVM and LIBLINEAR

[**3. Preparing your data for analyses in DDTBOX**](https://github.com/DDTBOX/DDTBOX/wiki/Preparing-Your-Data-For-Analyses-In-DDTBOX)

- Structure of epoched data used by DDTBOX
- Epoched EEG data from EEGLAB and ERPLAB
- Preprocessing EEG data
- Independent component activations
- Other types of data
- Support vector regression (SVR) condition labels
- Creating a channel locations file

[**4. Multivariate decoding methods**](https://github.com/DDTBOX/DDTBOX/wiki/Multivariate-Decoding-Methods)

- An overview of MVPA methods in DDTBOX
- Decoding approaches for EEG data

[**5. Configuring DDTBOX for decoding analyses**](https://github.com/DDTBOX/DDTBOX/wiki/Configuring-DDTBOX-For-Decoding-Analyses)

- The decoding configuration script
- List of configurable settings for decoding
- SVM backend flags (advanced)

[**6. Tutorial: Decoding epoched EEG data with DDTBOX**](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-on-Decoding-Epoched-EEG-Data)

- Tutorial overview
- The tutorial dataset
- The decoding approach
- Step 1: Prepare the data for MVPA
- Step 2: Create a decoding configuration script
- Step 3: Run the classification analyses
- Step 4: Plot the single subject results
- Tutorial summary

[**7. Analysing decoding results**](https://github.com/DDTBOX/DDTBOX/wiki/Analysing-Decoding-Results)

- Overview of group-level analyses in DDTBOX
- Decoding performance measures
- Group-level testing of decoding performance

[**8. Feature weight analyses**](https://github.com/DDTBOX/DDTBOX/wiki/Feature-Weight-Analyses)

- What are SVM feature weights?
- Group-level analyses of feature weights
- Corrections for multiple comparisons
- Custom analyses of feature weights (advanced)

[**9. Plotting and interpreting your decoding results**](https://github.com/DDTBOX/DDTBOX/wiki/Plotting-And-Interpreting-Your-Decoding-Results)

- Single subject decoding results plots
- Group decoding results plots
- Using the custom plotting scripts
- Changing default plotting settings

[**10. Configuring DDTBOX for group level analyses**](https://github.com/DDTBOX/DDTBOX/wiki/Configuring-DDTBOX-For-Group-Level-Analyses)

- List of configurable settings for group-level analyses

[**11. Tutorial: Analysing and plotting decoding results**](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-on-Analysing-and-Plotting-Decoding-Results)

- Tutorial overview
- Step 1: Organise the single subject decoding results and channel information files
- Step 2: Create a group-level analysis configuration script
- Step 3: Run group-level analyses and plot the results
- Step 4: Access the outputs of group-level statistical analyses
- Tutorial summary

[**MVPA resources and advice**](https://github.com/DDTBOX/DDTBOX/wiki/MVPA-Resources-and-Advice)

- Examples of MVPA of EEG data using DDTBOX
- Advice on running multivariate pattern classification/regression analyses

[**Troubleshooting and support**](https://github.com/DDTBOX/DDTBOX/wiki/Troubleshooting-and-Support)

- Common issues
- Frequently asked questions
- How to ask questions and report bugs

[**Workshops**](https://github.com/DDTBOX/DDTBOX/wiki/Workshops)

- Past workshops
- Upcoming workshops

[**The DDTBOX mailing list**](https://github.com/DDTBOX/DDTBOX/wiki/The-DDTBOX-Mailing-List)

[**(Advanced) DDTBOX code structure**](https://github.com/DDTBOX/DDTBOX/wiki/DDTBOX-Code-Structure)

- Decoding/MVPA functions
- Group-level analysis functions

[**(Advanced) DDTBOX Backends**](https://github.com/DDTBOX/DDTBOX/wiki/Backends)

- LIBSVM
- LIBLINEAR
- MATLAB Backend

[**(Advanced) Contributing to DDTBOX**](https://github.com/DDTBOX/DDTBOX/wiki/Contributing-to-DDTBOX)

- New features and extensions
- Bugfixes

[**(Extra) Preprocessing EEG data for MVPA**](https://github.com/DDTBOX/DDTBOX/wiki/Preprocessing-EEG-Data-For-MVPA)

- Resources for optimising classification performance

[**(Extra) Converting epoched data from EEGLAB and ERPLAB**](https://github.com/DDTBOX/DDTBOX/wiki/Converting-Epoched-Data-From-EEGLAB-and-ERPLAB)

- Using `dd_convert_eeg_data`
- Creating SVR condition labels
- Example EEG processing scripts

[**(Extra) Correcting for multiple comparisons**](https://github.com/DDTBOX/DDTBOX/wiki/Correcting-For-Multiple-Comparisons)

- Why do we correct for multiple comparisons?
- Types of error rate control
- Multiple comparisons correction methods implemented in DDTBOX
- Comparing multiple comparisons correction methods

[**Features under development**](https://github.com/DDTBOX/DDTBOX/wiki/Features-Under-Development)

- List of proposed features

[**Release history**](https://github.com/DDTBOX/DDTBOX/wiki/Release-history)

[**Glossary**](https://github.com/DDTBOX/DDTBOX/wiki/Glossary)

[**MVPA datasets**](https://github.com/DDTBOX/DDTBOX/wiki/MVPA-Datasets)

- EEG datasets
- Other types of datasets