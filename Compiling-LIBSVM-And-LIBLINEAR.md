LIBSVM and LIBLINEAR libraries for MATLAB are written in the programming language C. This means that we need to create .mex (MATLAB executable) files that allow MATLAB to run the code in these libraries. 
A script for doing this called `make.m` is provided with LIBSVM and LIBLINEAR within the `LIBSVM/matlab` or `LIBLINEAR/matlab` directory.

The script `make.m` will not run properly unless you have a MATLAB-supported compiler installed. 
Here is a [list of supported compilers](https://au.mathworks.com/support/sysreq/previous_releases.html) for recent MATLAB releases.

Here are some free compilers available for different platforms:

- Windows: 
- Mac: [Xcode](https://developer.apple.com/xcode/).
- Linux: 

Once you have compiled your .mex files, add the directory containing these files to the MATLAB search path.
