## Common Issues

**1.** *MATLAB crashes during decoding analyses when attempting to call the svmtrain function*

Some versions of MATLAB (from 2013a onwards) include a function in the Statistics and Machine Learning Toolbox called `svmtrain.m`. 
DDTBOX calls a function in LIBSVM which is also named svmtrain.
On some computers MATLAB will select the svmtrain function from the statistics toolbox instead of the one from LIBSVM, causing MATLAB to crash while running decoding analyses.
You can check which svmtrain function MATLAB uses by entering `which svmtrain` into the command line. 

To fix this you can move the folder containing LIBSVM functions to the top of the MATLAB search path.
Click on the "Set Path" button under the "Home" tab which will load the list of MATLAB search paths.
Select the path ending with `DDTBOX/libsvm3.17/matlab/` and then click "Move to Top".
Remember to save your search paths if you will use DDTBOX decoding functions across multiple sessions.

![](https://github.com/DDTBOX/DDTBOX/wiki/Images/LIBSVM-matlab-path.png)

## Frequently asked questions






## Contact information

_Set up an email account for dvelopers of the toolbox, and a mailing list for bugs and announcements. Would a gmail address suffice for the toolbox?_

## How to ask questions and report bugs



## Contributing to DDTBox

To make modifications to DDTBox you can [fork the repository](https://help.github.com/articles/fork-a-repo/) which creates a separate copy of the repository. 

If you have identified and fixed a bug, please submit a [pull request](https://help.github.com/articles/about-pull-requests/) with detailed information about the bug and what you have done to fix it. 

If you are interested in adding a new feature to the toolbox, this can be done by forking the repository and submitting a pull request, with a detailed description of your new feature. Please also email the developers at _______ beforehand (to ensure that multiple people are not developing the same feature).
