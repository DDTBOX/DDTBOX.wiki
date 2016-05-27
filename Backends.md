DDTBOX supports several backends. 

LibSVM was the original backend and as such is the most extensively tested. 
Both LibSVM and LibLINEAR require installing additional libraries, including correctly configuring your `MATLABPATH`. 


# MATLAB
The MATLAB backend is currently under development and will use MATLAB internal functions.
To avoid issues with naming collisions, the new function names `fitcsvm` (introduced in R2014a) and `fitrsvm` (introduced in R2015b) and their corresponding prediction functions will be used instead of the old `svmtrain` (introduced R2013a), which collide with the LibSVM-provided functions for SVM.

# LibSVM

Chih-Chung Chang and Chih-Jen Lin, LIBSVM : a library for support vector machines. ACM Transactions on Intelligent Systems and Technology, 2:27:1--27:27, 2011. Software available at [https://www.csie.ntu.edu.tw/~cjlin/libsvm](https://www.csie.ntu.edu.tw/~cjlin/libsvm) 

```

% -s svm_type : set the type of support vector machine
% 	0 -- C-Support Vector Classification
% 	1 -- nu-Support Vector Classification
% 	2 -- one-class Support Vector Machine
% 	3 -- epsilon-Support Vector Regression
% 	4 -- nu-Support Vector Regression
% -t kernel_type : set type of kernel function
% 	0 -- linear: u'*v
% 	1 -- polynomial: (gamma*u'*v + coef0)^degree
% 	2 -- radial basis function: exp(-gamma*|u-v|^2)
% 	3 -- sigmoid: tanh(gamma*u'*v + coef0)
```

# LibLINEAR

 R.-E. Fan, K.-W. Chang, C.-J. Hsieh, X.-R. Wang, and C.-J. Lin. LIBLINEAR: A library for large linear classification Journal of Machine Learning Research 9(2008), 1871--1874.  Software available at [https://www.csie.ntu.edu.tw/~cjlin/liblinear/](https://www.csie.ntu.edu.tw/~cjlin/liblinear/)

```
% -c cost : cost parameter
% -s svm_type:
%	 0 -- L2-regularized logistic regression (primal)
%	 1 -- L2-regularized L2-loss support vector classification (dual)
%	 2 -- L2-regularized L2-loss support vector classification (primal)
%	 3 -- L2-regularized L1-loss support vector classification (dual)
%	 4 -- support vector classification by Crammer and Singer
%	 5 -- L1-regularized L2-loss support vector classification
%	 6 -- L1-regularized logistic regression
%	 7 -- L2-regularized logistic regression (dual)
%	11 -- L2-regularized L2-loss support vector regression (primal)
%	12 -- L2-regularized L2-loss support vector regression (dual)
%	13 -- L2-regularized L1-loss support vector regression (dual)

```

```
% Defaults:
% Support Vector Classification with libsvm - '-s 0 -t 0 -c 1'
% Support Vector Regression with libsvm - '-s 3 -t 0 -c 0.1'
% Support Vector Regression (continuous) with libsvm - '-s 3 -t 0 -c 0.1'
% Support Vector Classification with liblinear - '-s 2 -c 1'

if STUDY.analysis_mode == 1 % SVM classification with libsvm
    STUDY.backend_flags.svm_type = 0;
    STUDY.backend_flags.kernel_type = 0;
    STUDY.backend_flags.cost = 1;
    STUDY.backend_flags.extra_flags = []; % To input extra flag types
elseif STUDY.analysis_mode == 2 % LDA classifcation
    % to be implemented in future version
elseif STUDY.analysis_mode == 3 % SVR (regression)  with libsvm
    STUDY.backend_flags.svm_type = 3;
    STUDY.backend_flags.kernel_type = 0;
    STUDY.backend_flags.cost = 0.1;
    STUDY.backend_flags.extra_flags = []; 
elseif STUDY.analysis_mode == 4 % SVR (regression continuous)  with libsvm
    STUDY.backend_flags.svm_type = 3;
    STUDY.backend_flags.kernel_type = 0;
    STUDY.backend_flags.cost = 0.1;
    STUDY.backend_flags.extra_flags = [];
elseif STUDY.analysis_mode == 5 % SVM with liblinear
    STUDY.backend_flags.svm_type = 2;
    STUDY.backend_flags.kernel_type = -1; % not valid for liblinear
    STUDY.backend_flags.cost = 1;
    STUDY.backend_flags.extra_flags = [];
end

```