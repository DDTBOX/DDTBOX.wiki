
### List of configuration settings for decoding

_Update with revised list of parameters after converting to variadic input/structure input. Get from decoding configuration script._

The following configuration parameters can be set within the EEGLab GUI or in MATLAB scripts when calling DDTBox functions:

**stmode**   space/time decoding type (1=spatial / 2=temporal / 3=spatio-temporal)

**avmode**   averaging mode (1=no averaging; single-trial / 2=run averaged) 

**analysis_mode** analysis mode (1=SVM classification, 2=LDA classification, 3=SVR increments, 4=SVR continous, 5=SVM with liblinear)
*Note: Update analysis mode settings when LDA option has been removed.*

**window_width_ms**  width of sliding analysis window in milliseconds

**step_width_ms**  step size with which the sliding window is moved through the epoch.

**perm_test** choose whether to run permutation decoding analyses with randomly-assigned condition labels (0=no / 1=yes)

**display_on**  choose whether to display the decoding results in a figure (0=no / 1=yes)

**perm_disp** choose whether to display the permutation results in a figure (0=no / 1=yes)

**zscore_convert**  choose whether to convert data into z-scores before decoding (0 = no / 1 = yes)

**feat_weights_mode**  choose whether to extract feature weights (0=no / 1=yes)

**cross_val_steps**  Set the number of cross-validation steps

**n_rep_cross_val**  Set the number of repetitions of full cross-validation with randomly re-ordered data

**permut_rep**  Set the number of repetitions of full cross-validation cycles using permutation decoding



To set configuration parameters in MATLAB scripts you can add the name of the parameter as a string, followed by the value of that parameter.
For example:

*Give an example of the decoding_erp function with input argument pairs*

There are no true defaults in DDTBox, so it is a good idea to set all parameters yourself when calling DDTBox functions. 


### SVM Backend Flags (Advanced)

DDTBox uses LIBSVM and LIBLINEAR for multivariate pattern classification and support-vector regression. 
LIBSVM and LIBLINEAR require input flags to specify the type of statistical model that will be used for decoding.
More information on these input flags can be found in the [Backends](https://github.com/DDTBOX/DDTBOX/wiki/Backends) section.
 
We strongly recommend using the default flags unless you have a thorough understanding of support vector machines and how they are implemented in LIBSVM.
Do not change these flags unless you really know what you are doing!!!
