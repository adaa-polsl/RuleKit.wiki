
# 4. Quality and evaluation
 
## 4.1. Rule quality

An important factor determining performance and comprehensibility of the resulting model is a selection of a rule quality measure. RuleKit provides user with a number of state-of-art measures calculated on the basis of the confusion matrix. Additionally, there is a possibility to define own measures. The confusion matrix consists of the number of positive and negative examples in the entire training set (*P* and *N*) and the number of positive and negative examples covered by the rule (*p* and *n*). The measures based on the confusion matrix can be used for classification and regression problems (note, that for the former *P* and *N* are fixed for each analyzed class, while for the latter *P* and *N* are determined for every rule on the basis of covered examples). In the case of survival problems, log-rank statistics is always used for determining rules quality (for simplicity, all examples are assumed positive, thus *N* and *n* equal to 0). Below one can find all built-in measures together with formulas. 

| Quality measure 			| Formula |
| :--- 						| :--- |
| Accuracy 					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=p-n) | 
| BinaryEntropy				| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=-\sum_{x{\in}X}P(x)\sum_{y{\in}Y}P(y\|x)\log_2{P(y\|x)}), where ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=X=\left{\textrm{covered},\quad\textrm{uncovered}\right},{\quad\quad}Y=\left{\textrm{positive},\quad\textrm{negative}}) <br> the probabilities can be calculated straightforwardly from the confusion matrix [X]
| C1						| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=Coleman\cdot\frac{2%2BKappa}{3})  |  
| C2						| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=Coleman\cdot\frac{P%2Bp}{2P})|  
| CFoil						| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=p\left({{\log}_{2}}\left(\frac{p}{p%2Bn}\right)-{{\log}_{2}}\left(\frac{P}{P%2BN}\right)\right))|  
| CNSignificnce				| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=2\left(p\ln\left(\frac{p}{\left(p%2Bn\right)\frac{P}{P%2BN}}\right)%2Bn\ln\left(\frac{n}{\left(p%2Bn\right)\frac{N}{P%2BN}}\right)\right))| 
| Coleman					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{Np-Pn}{N(p%2Bn)})|  
| Correlation				| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{pN-Pn}{\sqrt{PN(p%2Bn)(P-p%2BN-n)}})|  
| Coverage					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=p/P) |  
| FBayesianConfirmation		| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{pN-nP}{pN%2BnP})|  
| FMeasure					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{(\beta^2%2D1)\left(\frac{p}{p%2Dn}\right)\left(\frac{p}{P}\right)}{\beta^2\left(\frac{p}{p%2Dn}\right)%2B\frac{p}{P}},{\quad\quad}\beta=2)|  
| FullCoverage				| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=(p%2Bn)/(P%2BN))|  
| GeoRSS					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\sqrt{\frac{p}{P}\left(1-\frac{n}{N}\right)})|  
| GMeasure					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=p/(p%2Bn%2Bg),{\quad\quad}g=2) | 
| InformationGain			| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=Info\left(P,N\right)-Inf{{o}_{pn}}\left(P,N\right),Info\left(P,N\right)=-\left[\frac{P}{P+N}{{\log}_{2}}\frac{P}{P+N}+\frac{N}{P+N}{{\log}_{2}}\frac{N}{P+N}\right])Inf{{o}_{pn}}\left(P,N\right)=\frac{p+n}{P+N}Info\left(p,n \right)+\frac{P+N-p-n}{P+N}Info\left(P-p,N-n\right))|  
| JMeasure					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{1}{P%2BN}\left(p\ln\left(\frac{p\left(P%2BN\right)}{\left(p%2Bn\right)P}\right)%2Bn\ln\left(\frac{n\left(P%2BN\right)}{\left(p%2Bn\right)N}\right)\right))|  
| Kappa						| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{\left(P%2BN\right)\left(\frac{p}{p%2Bn}\right)-P}{\left(\frac{P%2BN}{2}\right)\left(\frac{p%2Bn%2BP}{p%2Bn}\right)-P})|  
| Klosgen					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\left(\frac{p%2Bn}{P%2BN}\right)^{\omega}\left(\frac{p}{p%2Bn}-\frac{P}{P%2BN}\right),{\quad\quad}\omega=1)|  
| Laplace					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=(p%2B1)/(p%2Bn%2B2)) | 
| Lift						| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{p\left(P%2BN\right)}{\left(p%2Bn\right)P})|  
| LogicalSufficiency		| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{pN}{nP})|  
| MEstimate					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{p%2Bm\frac{P}{P%2BN}}{p%2Bn%2Bm},{\quad\quad}m=2 )|  
| MutualSupport				| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{p}{n%2BP})|  
| Novelty					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{p}{P%2BN}-\left(\frac{P\left(p%2Bn\right)}{{{\left(P%2BN\right)}^{2}}}\right))|  
| OddsRatio					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{p\left(N-n\right)}{n\left(P-p\right)})|  
| OneWaySupport				| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{p}{p%2Bn}\ln\left(\frac{p\left(P%2BN\right)}{\left(p%2Bn\right)P}\right))|  
| PawlakDependencyFactor	| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{p\left(P%2BN\right)-P\left(p%2Bn\right)}{p\left(P%2BN\right)%2BP\left(p%2Bn\right)})|  
| Q2						| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\left(\frac{p}{P}-\frac{n}{N}\right)\left(1-\frac{n}{N}\right))|  
| Precision					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=p/(p%2Bn))| 
| RelativeRisk				| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{p}{p%2Bn}\left(\frac{P%2BN-p-n}{P-p}\right))|  
| Ripper					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=(p-n)/(p%2Bn))|  
| RuleInterest				| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{p\left(P%2BN\right)-\left(p%2Bn\right)P}{P%2BN})|  
| RSS						| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=p/P-n/N)|  
| SBayesian					| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{p}{p%2Bn}-\frac{P-p}{P-p%2BN-n})|  
| Sensitivity				| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=p/P)|  
| Specificity				| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=(N-n)/n)|  
| TwoWaySupport				| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{p}{P%2BN}\ln\left(\frac{p\left(P%2BN\right)}{\left(p%2Bn\right)P}\right))|  
| WeightedLaplace			| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{\left(p%2B1\right)\left(P%2BN\right)}{\left(p%2Bn%2B2\right)P})|  
| WeightedRelativeAccuracy	| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\frac{p%2Bn}{P%2BN}\left(\frac{p}{p%2Bn}-\frac{P}{P%2BN}\right))|  
| YAILS						| ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=(0.5%2B0.25{\cdot}Precision)\frac{p}{p%2Bn}%2B{(0.5-0.25{\cdot}Precision)}\frac{p}{P}) |

## 4.2. Model characteristics

These indicators are common for all types of problems and their values are established during model construction.

* `time_total_s` - algorithm execution time in seconds,
* `time_growing_s` - growing time in seconds, 
* `time_pruning_s` - pruning time in seconds,
* `#rules` - number of rules,
* `#conditions_per_rule` - average number of conditions per rule,
* `#induced_conditions_per_rule` - average number of induced conditions per rule (before pruning),
* `avg_rule_coverage` - average rule full coverage defined as (*p* + *n*) / (*P* + *N*),
* `avg_rule_precision` - average rule precision defined as *p* / (*p* + *n*),
* `avg_rule_quality` - average value of voting measure,
* `avg_pvalue` - average rule *p*-value (see below the details),
* `avg_FDR_pvalue` - average rule *p*-value after false discovery rate (FDR) correction,
* `avg_FWER_pvalue` - average rule *p*-value after family-wise error (FWER) correction,
* `fraction_0.05_significant` - fraction of significant rules at &alpha = 0.05,
* `fraction_0.05_FDR_significant` - fraction of significant rules at 0.05 level (with FDR correction),
* `fraction_0.05_FWER_significant` - fraction of significant rules at 0.05 level (with FWER correction).

Rule *p*-values are determined during model construction using following tests:
* classification: Fisher's exact test for for comparing confusion matrices,
* regression: &Chi;<sup>2</sup>- test for comparing label variance of covered vs. uncovered examples,
* survival: log-rank for comparing survival functions of covered vs. uncovered examples. 

## 4.3. Performance metrices

Performance metrices are established on the basis of model outcome and real example labels. They are specific for investigated problem.

### Classification

* `accuracy` - relative number of correctly classified examples among all examples,
* `classification_error` - equal to 1 minus accuracy,
* `balanced_accuracy` - averaged relative numbers of correctly classified examples from all classes,
* `kappa`  - kappa statistics for multi class problems,
* `#rules_per_example` - average number of rules covering an example,
* `#voting_conflicts` - number of voting conflicts (example covered by rules pointing to different classes),
* `#negative_voting_conflicts` - number of voiting conflicts resolved incorrectly,
* `cross-entropy` - cross-entropy for the predictions of a classifier,
* `margin` - the margin of a classifier, defined as the minimal confidence for the correct label,
* `soft_margin_loss` - the soft margin loss of a classifier, defined as the average over all *1 - y * f(x)*,
* `logistic_loss` - the logistic loss of a classifier, defined as the average over all *ln(1 + exp(-y * f(x)))*.

In binary classification problems some additional metrices are computed :

* `precision` (positive predictive value, PPV) - relative number of correctly as positive classified examples among all examples classified as positive,
* `sensitivity` (recall, true positive rate, TPR) - relative number of correctly as positive classified examples among all positive examples,  
* `specificity` (selectivity, true negative rate, TNR) - relative number of correctly as negative classified examples among all negative examples,
* `negative_predictive_value` (NPV) - relative number of correctly as negative classified examples among all examples classified as negative,
* `fallout` (false positive rate, FPR) - relative number of incorrectly as positive classified examples among all negative examples,
* `youden` - the sum of sensitivity and specificity minus 1,
* `geometric_mean` - geometric mean of sensitivity and specificity,
* `psep` - the sum of the positive predicitve value and the negative predictive value minus 1,
* `lift` - the lift of the positive class,
* `f_measure` - F1-score; combination of precision and recall: *F1 = 2 * PPV * TPR / (PPV + TPR)*,
* `false_positive` - absolute number of incorrectly as positive classified examples,
* `false_negative` - absolute number of incorrectly as negative classified examples,
* `true_positive` - absolute number of correctly as positive classified examples,
* `true_negative` - absolute number of correctly as negative classified examples.



### Regression
* `absolute_error` - the average of the difference between predicted and actual value, ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\sum_i{\left(|label_i-predicted_i|\right)}{\quad}/{\quad}%23examples)
* `relative_error` - ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\sum_i{\left(|label_i-predicted_i|{\quad}/{\quad}label_i\right)}{\quad}/{\quad}%23examples); the relative error of label 0 and prediction 0 is defined as 0, the relative error of label 0 and prediction != 0 is infinite,
* `relative_error_lenient` - ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\sum_i{\left(|label_i-predicted_i|{\quad}/{\quad}\max(label_i,predicted_i)\right)}{\quad}/{\quad}%23examples)
* `relative_error_strict` -  ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\sum_i{\left(|label_i-predicted_i|{\quad}/{\quad}\min(label_i,predicted_i)\right)}{\quad}/{\quad}%23examples)
* `normalized_absolute_error` - absolute error normalized by the error simply predicting the average of the actual values, ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl={\sum_i(|label_i-predicted_i|)}{\quad}/{\quad}{\sum_i(|\overline{label}-predicted_i|)})
* `squared_error` - ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\sum_i{(label_i-predicted_i)^2}{\quad}/{\quad}%23examples)
* `root_mean_squared_error` - ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\sqrt{\sum_i{(label_i-predicted_i)^2}{\quad}/{\quad}%23examples})
* `root_relative_squared_error` - the total squared error made relative to what the error would have been
 * if the prediction had been the average of the absolute value, ![](https://chart.googleapis.com/chart?cht=tx&chf=bg,s,00000000&chl=\sqrt{{\sum_i(label_i-predicted_i)^2}{\quad}/{\quad}{\sum_i(\overline{label}-predicted_i)^2}})
* `correlation` - empirical corelation coefficient *r* between label and prediction,
* `squared_correlation` - the square of the empirical corellation coefficient *r* between label and prediction.

### Survival

* `integrated_brier_score` (IBS) - the Brier score (BS) represents the squared difference between true event status at time T and predicted event status at that time; the integrated Brier score summarizes the prediction error over all observations and over all times in a test set.