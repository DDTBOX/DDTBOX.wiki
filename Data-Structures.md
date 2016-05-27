# Configuration

```matlab
cfg.stmode = 3; % SPACETIME mode (1=spatial / 2=temporal / 3=spatio-temporal)
cfg.avmode = 1; % AVERAGE mode (1=no averaging; single-trial / 2=run average) 
cfg.analysis_mode = 1;% ANALYSIS mode (1=SVM classification, 2=LDA classification, 3=SVR increments, 4=SVR continous,5=SVM with liblinear)
cfg.backend = 3;

cfg.window_width_ms = 10; % width of sliding window in ms
cfg.step_width_ms = 10; % step size with which sliding window is moved through the trial

cfg.perm_test = 1; % run the permutation-decoding? 0=no / 1=yes
% permutation decoding refers to running the decoding analyses with the condition labels randomly-switched
% across conditions. For example, in the datasets used for training and testing the classifier, a 
% randomly-selected set of the condition A trials will be labelled as condition B, and vice versa. 

cfg.perm_disp = 1; % display the permutation results in figure? 0=no / 1=yes
cfg.display_on = 1; % 1=figure displayed, 0=no figure

cfg.rt_match = 0; % Use RT-matching algorithm to select trials? 0=no / 1=yes
cfg.zscore_convert = 0; % Convert data into z-scores before decoding? 0 = no / 1 = yes
cfg.feat_weights_mode = 1; % Extract feature weights? 0=no / 1=yes
cfg.cross_val_steps = 10; % How many cross-validation steps (if no runs available)?
% In the cross-validation procedure a portion of the data is used for 
% training the classifier, and the rest is used for testing the classifier.
% the cross-validation steps variable determines how the data will be split, and how 
% many rounds of cross-validation will be performed. For example, if cross_val_steps = 10 
% the data will be split into ten subsets of equal size, and the classifier will train on 90 percent of the 
% data and will be tested on the remaining 10 percent of the data. Then the decoding analyses will be run 
% again 9 more times, each time using a different 10 percent subset of the data to test the classifier. So for 
% 10 cross-validation steps the analyses will be repeated 10 times, each using a separate subset of the data 
% for testing the classifier. If run-averaged data is available, then the number of cross-validation steps will 
% be the number of runs.

cfg.n_rep_cross_val = 10; % How many repetitions of full cross-validation with randomly re-ordered data?
% This variable (n_rep_cross_val) determines how many times the cross-validation procedure will be repeated. 
% When the full cross-validation procedure is repeated, different randomly-chosen epochs will be assigned to each
% subset of the data used for training and testing the classifier. 

cfg.permut_rep = 10; % How many repetitions of full cross-validation with permutation results?
% This variable (permut_rep) determines how many times the full cross-validation procedure will be repeated 
% for the permutation decoding (i.e. with randomly-assigned condition labels). When the full cross-validation 
% procedure is repeated, different randomly-chosen epochs will be assigned to each
% subset of the data used for training and testing the classifier.

cfg.backend_flags.svm_type = 0;
cfg.backend_flags.kernel_type = 0;
cfg.backend_flags.cost = 1;
cfg.backend_flags.extra_flags = [];
```
```matlab
% define which subjects enter the second-level analysis
ANALYSIS.nsbj = size(sbjs_todo,2);
ANALYSIS.sbjs = sbjs_todo;
ANALYSIS.dcg_todo = dcg_todo;

%% specify details about analysis & plotting

%__________________________________________________________________________
if input_mode == 0 % Hard-coded input

    % define all parameters of results to analyse & Plot
    %______________________________________________________________________
    ANALYSIS.allchan = 1; % Are all possible channels analysed? 1=yes (default if spatial/spatio-temporal) / 2=no
    ANALYSIS.relchan = []; % specify channels to be analysed (for temporal only)
        
    ANALYSIS.stmode = 3; % SPACETIME mode (1=spatial / 2=temporal / 3=spatio-temporal)
    ANALYSIS.avmode = 1; % AVERAGE mode (1=no averaging; single-trial / 2=run average) 
    ANALYSIS.window_width_ms = 10; % width of sliding window in ms
    ANALYSIS.step_width_ms = 10; % step size with which sliding window is moved through the trial
    
    ANALYSIS.permstats = 2; % Testing against: 1=theoretical chance level / 2=permutation test results
    ANALYSIS.drawmode = 1; % Testing against: 1=average permutated distribution (default) / 2=random values drawn form permuted distribution (stricter)
   
    ANALYSIS.pstats = 0.05; % critical p-value
    ANALYSIS.multcompstats = 0; % Correction for multiple comparisons: 
    % 0 = no correction
    % 1 = Bonferroni correction
    % 2 = Holm-Bonferroni correction
    % 3 = Strong FWER Control Permutation Test
    % 4 = Cluster-Based Permutation Test
    % 5 = KTMS Generalised FWER Control
    % 6 = Benjamini-Hochberg FDR Control
    % 7 = Benjamini-Krieger-Yekutieli FDR Control
    % 8 = Benjamini-Yekutieli FDR Control
    ANALYSIS.n_iterations = 1000; % Number of permutation or bootstrap iterations for resampling-based multiple comparisons correction procedures
    ANALYSIS.ktms_u = 2; % u parameter of the KTMS GFWER control procedure
    ANALYSIS.cluster_test_alpha = 0.05; % For cluster-based test: Significance threshold for detecting effects at individual time windows (e.g. 0.05)
    
    ANALYSIS.disp.on = 1; % display a results figure? 0=no / 1=yes
    ANALYSIS.permdisp = 1; % display the results from permutation test in figure as separate line? 0=no / 1=yes
    ANALYSIS.disp.sign = 1; % display statistically significant steps in results figure? 0=no / 1=yes
    
    ANALYSIS.fw.do = 1; % analyse feature weights? 0=no / 1=yes
    ANALYSIS.fw.multcompstats = 1; % Feature weights correction for multiple comparisons:
    % 1 = Bonferroni correction
    % 2 = Holm-Bonferroni correction
    % 3 = Strong FWER Control Permutation Test
    % 4 = Cluster-Based Permutation Test (Currently not available)
    % 5 = KTMS Generalised FWER Control
    % 6 = Benjamini-Hochberg FDR Control
    % 7 = Benjamini-Krieger-Yekutieli FDR Control
    % 8 = Benjamini-Yekutieli FDR Control
    
        % if feature weights are analysed, specify what is displayed
        %__________________________________________________________________
        
        % 0=no / 1=yes
        ANALYSIS.fw.display_matrix = 1; % feature weights matrix
        
        % averaged maps and stats
        ANALYSIS.fw.display_average_zmap = 0; % z-standardised average FWs
        ANALYSIS.fw.display_average_uncorr_threshmap = 0; % thresholded map uncorrected t-test results
        ANALYSIS.fw.display_average_corr_threshmap = 0; % thresholded map corrected t-test results (Bonferroni)
        
        % individual maps and stats
        ANALYSIS.fw.display_all_zmaps = 0; % z-standardised average FWs
        ANALYSIS.fw.display_all_uncorr_thresh_maps = 0; % thresholded map uncorrected t-test results
        ANALYSIS.fw.display_all_corr_thresh_maps = 0; % thresholded map corrected t-test results (Bonferroni)
```