Below is a list of features and extensions that we plan to add to DDTBOX.
New DDTBOX releases and new features will be announced via the [DDTBOX mailing list](https://github.com/DDTBOX/DDTBOX/wiki/The-DDTBOX-Mailing-List).

User-contributed features and feature requests are welcome and encouraged.
If you would like to request or implement a new feature please see our guidelines for [Contributing to DDTBOX](https://github.com/DDTBOX/DDTBOX/wiki/Contributing-to-DDTBOX). 


## List of proposed features

### EEGLAB Plugin

Functions are being developed that allow DDTBOX to be used as an EEGLAB plugin.
Toolbox functions will be accessible via EEGLAB menus and will include GUIs for configuring decoding and group-level analysis settings. 
Plotting functions will also be accessible through the EEGLAB GUI.

### Temporal generalisation

We plan to implement the temporal generalisation method, as described in [King & Dehaene (2014)](https://dx.doi.org/10.1016/j.tics.2014.01.002).
This involves training the classifier on one time window of EEG or other data, and testing the classifier on other time windows within the epoch.

### MVPA on time-frequency data

DDTBOX can currently be used for MVPA of time-frequency data, however we plan to implement better support for this data and easier conversion into DDTBOX-compatible datasets.
GUI options for MVPA of time-frequency data will be incorporated into the EEGLAB plugin.

### Optimisation procedures

Options for optimisation of classifier/regression performance while minimising circularity (e.g. using nested cross-validation and finding optimal classifier settings) will be implemented in a future version of DDTBOX.

### OCTAVE compatibility

We plan to make our toolbox compatible with OCTAVE (an open-source alternative to MATLAB) in the future.

### Support for other classifiers/backends

DDTBOX could easily be extended to support other classifiers, for example linear discriminant analysis or naive bayes.
If you believe that a particular method would be useful for your research (or have implemented this method) please let us know.