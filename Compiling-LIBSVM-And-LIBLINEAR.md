LIBSVM and LIBLINEAR functions for MATLAB are written in the programming language C, so we need to create .mex (MATLAB executable) files that allow MATLAB to call these C scripts as functions. 
A script for doing this called `make.m` is provided with LIBSVM and LIBLINEAR within the `LIBSVM/matlab` or `LIBLINEAR/matlab` directory.
The script `make.m` will not run properly unless you have a MATLAB-supported compiler installed. 
Here is a [list of supported compilers](https://au.mathworks.com/support/sysreq/previous_releases.html) for recent MATLAB releases.

*TODO: Test with a couple of compilers, and recommend some free ones* 

A free compiler available for mac users is [Xcode](https://developer.apple.com/xcode/).

Once you have compiled your .mex files, add the directory containing these files to the MATLAB search path.
