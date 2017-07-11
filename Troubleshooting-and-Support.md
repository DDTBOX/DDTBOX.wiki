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

We haven't had any questions of notable frequency yet, but will add any that we come across. 
Plenty of exciting and frequent questions coming soon!


## How to ask questions and report bugs

To ask a question please subscribe to the [DDTBOX mailing list](https://www.freelists.org/list/ddtbox) and post your question there, so that the community of DDTBOX users can benefit from discussion of the issue.
If you would like to request a new feature, please provide a detailed description of the feature using the [DDTBOX Issue Tracker](https://github.com/DDTBOX/DDTBOX/issues).

If you encounter a bug, please first read the MATLAB command line error messages to determine whether you may be able to solve the problem yourself.
To report bugs please use the [DDTBOX Issue Tracker](https://github.com/DDTBOX/DDTBOX/issues) on our Github page.
Please provide a detailed description of the bug, including the conditions in which it has been found, and the versions of MATLAB and any toolboxes that may have interacted with DDTBOX. 

If you have identified and fixed a bug, please submit a [pull request](https://help.github.com/articles/about-pull-requests/) with detailed information about the bug and what you have done to fix it. 
Please log a description of the bug in the [DDTBOX Issue Tracker](https://github.com/DDTBOX/DDTBOX/issues) beforehand, so that we can be aware of the issue and notify users.
