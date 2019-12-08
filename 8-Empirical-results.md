Experiments were performed in stratified 10-fold cross validation scheme on 50 classification and 48 regression datasets. Following software packages were evalulated.

Classification:

* RuleKit,
* RIPPER,
* CN2,
* AQ,

Regression:

* RuleKit,
* M5Rules.

 All algorithms were run with default parameters except M5Rules for which `-R` switch was used to force constants in conclusions instead of linear models. This was due to fact, that RuleKit also generates constant conclusions. Detailed results of all investigated algorithms on particular datasets can be found [here](../tree/master/examples/multiple-sets-summary.xlsx).
