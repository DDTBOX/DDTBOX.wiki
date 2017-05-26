# DDTBox Documentation and Tutorials

Welcome to the DDTBOX wiki!

This documentation explains the main features of the Decision Decoding ToolBOX (DDTBOX) and how this toolbox can be used to perform multivariate pattern analyses (MVPA) on EEG and other data. The documentation contains explanations and tutorials for those who want to use MVPA on their data. Advanced sections contain information about the code structure for those who would like to perform nonstandard analyses or add new features to the toolbox. 

## Contents

[**1. Introduction to DDTBOX**](https://github.com/DDTBOX/DDTBOX/wiki/Introduction-to-DDTBOX)

- The Decision Decoding ToolBOX (DDTBOX)
- External dependencies

[**2. Getting started**](https://github.com/DDTBOX/DDTBOX/wiki/Getting-Started)

- What is DDTBOX, and what does it do?
- Installing and configuring DDTBOX
- Setting up LIBSVM and LIBLINEAR
- Preparing your data for decoding in DDTBOX
- Creating a channel locations file

[**3. Preparing your data for analyses in DDTBOX**](https://github.com/DDTBOX/DDTBOX/wiki/Preparing-Your-Data-For-Analyses-In-DDTBOX)

[**4. Multivariate decoding methods**](https://github.com/DDTBOX/DDTBOX/wiki/Multivariate-Decoding-Methods)

- An overview of MVPA in DDTBOX
- Decoding approaches for EEG data

[**5. Configuring DDTBOX for decoding**](https://github.com/DDTBOX/DDTBOX/wiki/Configuring-DDTBOX-For-Decoding)

- The decoding configuration script
- List of configurable settings for decoding
- SVM backend flags (advanced)

[**6. Tutorial: Decoding epoched EEG data with DDTBOX**](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-Decoding-Epoched-EEG-Data)

- The tutorial dataset
- The decoding approach
- Step 1: Converting data for use with DDTBOX
- Step 2: Create a decoding configuration script
- Step 3: Run the decoding analyses

[**7. Tutorial: Decoding non-EEG data with DDTBOX**](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-Decoding-Non-EEG-Data)

*TODO: Decide whether we will include this section for the first release*

[**8. Analysing decoding results**](https://github.com/DDTBOX/DDTBOX/wiki/Analysing-Decoding-Results)

- Overview of group-level analyses in DDTBOX
- Decoding performance measures
- Group-level testing of decoding performance

[**9. Feature weights analyses**](https://github.com/DDTBOX/DDTBOX/wiki/Feature-Weights-Analyses)

- What are SVM feature weights?
- Group-level analyses of feature weights
- Corrections for multiple comparisons
- Custom analyses of feature weights (advanced)

[**10. Plotting and interpreting your decoding results**](https://github.com/DDTBOX/DDTBOX/wiki/Plotting-And-Interpreting-Your-Decoding-Results)

*Still to complete*

[**11. Configuring DDTBOX for group level analyses**](https://github.com/DDTBOX/DDTBOX/wiki/Configuring-DDTBOX-For-Group-Level-Analyses)

- List of configurable settings for group-level analyses

[**12. Tutorial: Analysing and plotting decoding results**](https://github.com/DDTBOX/DDTBOX/wiki/Tutorial-Analysing-and-Plotting-Decoding-Results)

- Tutorial overview
- Step 1: Organise the single subject decoding results and channel information files
- Step 2: Create a group-level analysis configuration script
- Step 3: Run group-level analyses and plot the results

[**MVPA resources and advice**](https://github.com/DDTBOX/DDTBOX/wiki/MVPA-Resources-and-Advice)

- Examples of MVPA on EEG data using DDTBOX
- Advice on running multivariate pattern classification/regression analyses

[**Troubleshooting and support**](https://github.com/DDTBOX/DDTBOX/wiki/Troubleshooting-and-Support)

- Common issues
- Frequently asked questions
- How to ask questions and report bugs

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

[**(Extra) Converting epcohed data from EEGLAB and ERPLAB**](https://github.com/DDTBOX/DDTBOX/wiki/Converting-Epoched-Data-From-EEGLAB-And-ERPLAB)

[**(Extra) Correcting for multiple comparisons**](https://github.com/DDTBOX/DDTBOX/wiki/Correcting-For-Multiple-Comparisons)

- Why do we need to correct for multiple tests?
- Types of error rate control
- Multiple comparisons correction methods in DDTBOX
- Comparing multiple comparisons correction methods

[**Features under development**](https://github.com/DDTBOX/DDTBOX/wiki/Features-Under-Development)

[**Release history**](https://github.com/DDTBOX/DDTBOX/wiki/Release-history)

[**Glossary**](https://github.com/DDTBOX/DDTBOX/wiki/Glossary)

[**MVPA datasets**](https://github.com/DDTBOX/DDTBOX/wiki/MVPA-Datasets)