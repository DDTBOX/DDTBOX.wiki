DDTBOX supports several backends for multivariate pattern classification and regression, currently including [LibSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvm/) and [LibLINEAR](https://www.csie.ntu.edu.tw/~cjlin/liblinear/).

LibSVM was the original backend and as such is the most extensively tested. 
Both LibSVM and LibLINEAR require installing additional libraries, including correctly configuring your `MATLABPATH`.


## MATLAB
The MATLAB backend is currently under development and will use MATLAB internal functions.
To avoid issues with naming collisions, the new function names `fitcsvm` (introduced in R2014a) and `fitrsvm` (introduced in R2015b) and their corresponding prediction functions will be used instead of the old `svmtrain` (introduced R2013a), which collide with the LibSVM-provided functions for SVM.

## LibSVM

The citation for LibSVM is as follows:

Chih-Chung Chang and Chih-Jen Lin, LIBSVM : A library for support vector machines. ACM Transactions on Intelligent Systems and Technology, 2:27:1--27:27, 2011. 

LibSVM is available at [https://www.csie.ntu.edu.tw/~cjlin/libsvm](https://www.csie.ntu.edu.tw/~cjlin/libsvm) 

### Backend flags

Here is a list of backend flags for use with LibSVM, along with the DDTBOX default settings. These are currently hard-coded and can be modified in the decoding_erp.m script. Further information on these settings for support vector machines can be found in machine learning textbooks such as [Hastie, Tibshirani & Friedman (2009)](http://statweb.stanford.edu/~tibs/ElemStatLearn/printings/ESLII_print10.pdf), [Bishop (2006)](http://www.springer.com/gp/book/9780387310732) and [Murphy (2012)](https://mitpress.mit.edu/books/machine-learning-0). 

**WARNING:** Do not change these unless you know exactly what you are doing!

```
-c cost : cost parameter
-s svm_type : set the type of support vector machine
	0 -- C-Support Vector Classification
	1 -- nu-Support Vector Classification
	2 -- one-class Support Vector Machine
	3 -- epsilon-Support Vector Regression
	4 -- nu-Support Vector Regression
 -t kernel_type : set type of kernel function
	0 -- linear: u'*v
	1 -- polynomial: (gamma*u'*v + coef0)^degree
 	2 -- radial basis function: exp(-gamma*|u-v|^2)
 	3 -- sigmoid: tanh(gamma*u'*v + coef0)
```
```
Default flags in DDTBOX:
 Support Vector Classification with libsvm - '-s 0 -t 0 -c 1'
 Support Vector Regression with libsvm - '-s 3 -t 0 -c 0.1'
 Support Vector Regression (continuous) with libsvm - '-s 3 -t 0 -c 0.1'
```

## LibLINEAR

The citation for LibLINEAR is as follows:

R.-E. Fan, K.-W. Chang, C.-J. Hsieh, X.-R. Wang, and C.-J. Lin. LIBLINEAR: A library for large linear classification. Journal of Machine Learning Research 9(2008), 1871--1874. 

LibLINEAR is available at [https://www.csie.ntu.edu.tw/~cjlin/liblinear/](https://www.csie.ntu.edu.tw/~cjlin/liblinear/)

### Backend Flags

Here is a list of backend flags for use with LibLINEAR, along with the DDTBOX default settings. These are currently hard-coded and can be modified in the decoding_erp.m script. 

**WARNING:** Do not change these unless you know exactly what you are doing!

```
 -c cost : cost parameter
 -s svm_type:
	 0 -- L2-regularized logistic regression (primal)
	 1 -- L2-regularized L2-loss support vector classification (dual)
	 2 -- L2-regularized L2-loss support vector classification (primal)
	 3 -- L2-regularized L1-loss support vector classification (dual)
	 4 -- support vector classification by Crammer and Singer
	 5 -- L1-regularized L2-loss support vector classification
	 6 -- L1-regularized logistic regression
	 7 -- L2-regularized logistic regression (dual)
	11 -- L2-regularized L2-loss support vector regression (primal)
	12 -- L2-regularized L2-loss support vector regression (dual)
	13 -- L2-regularized L1-loss support vector regression (dual)
```

```
Default flags in DDTBOX:
 Support Vector Classification with liblinear - '-s 2 -c 1'
```