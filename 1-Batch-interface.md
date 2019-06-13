## 1.1. General information

To run the analysis in the batch mode, use RuleKit JAR package (see Release tab for download):
```
java -jar RuleKit experiments.xml
```
where *experiments.xml* is an XML file with experimental setting description. The batch mode allows investigating multiple datasets with many induction parameters. The general XML structure is as follows:

```xml
</experiment>
	<parameter_sets>
		<parameter_set name="paramset_1">...</parameter_set>
		<parameter_set name="paramset_2">...</parameter_set>
		...
	</parameter_sets>

	<datasets>
		<dataset>...</dataset>
        	<dataset>...</dataset>
   		...
  	</datasets>
</experiment>
```

## 1.2. Parameter set definition

This section allows user to specify induction parameters. The package enables testing multiple parameter sets in a single run. The definition of a single parameter is presented below. Every parameter has its default value, thus only selected may be specified by the user. 

```xml
<parameter_set name="paramset_1">
  	<param name="min_rule_covered">...</param>
  	<param name="max_uncovered_fraction">...</param>
	<param name="max_growing">...</param>
  	<param name="induction_measure">...</param>
	<param name="pruning_measure">...</param>
  	<param name="voting_measure">...</param>
	<param name="user_induction_equation">...</param>
	<param name="user_pruning_equation">...</param>
	<param name="user_voting_equation">...</param>
	<param name="ignore_missing">...</param>
</parameter_set>
```    

where:

* `min_rule_covered` - positive integer representing minimum number of previously uncovered examples to be covered by a new rule (positive examples for classification problems); default: 5,
* `max_uncovered_fraction` - floating-point number from [0,1] interval representing maximum fraction of examples that may remain uncovered by the rule set; default: 0,
* `max_growing` - non-negative integer representing maximum number of conditions which can be added to the rule in the growing phase (use this parameter for large datasets if execution time is prohibitive); 0 indicates no limit; default: 0,
* `induction_measure`/`pruning_measure`/`voting_measure` - name of the [rule quality measure](./4-Quality-and-evaluation#41-rule-quality) used during growing/pruning/voting (ignored in the survival analysis where log-rank statistics is used); default: *Correlation*, 
* `user_induction_equation`/`user_pruning_equation`/`user_voting_equation` - equation of user-defined quality measure; applies only when the corresponding measure parameter has value *UserDefined*; the equation must be a mathematical expression with *p, n, P, N* literals (elements of confusion matrix), operators, numbers, and library functions (sin, log, etc.).
* `ignore_missing` - boolean telling whether missing values should be ignored (by default, a missing value of given attribute is always considered as not fulfilling the condition build upon that attribute); default: false. 

Additional parameters concerning user-guided generation of rules are described [in this section](./6-User-guided-induction). 


## 1.3. Dataset definition

Definition of a dataset has the following form. 

```xml
<dataset>
     <label>...</label>							
     <out_directory>...</out_directory>			
     <weight>...</weight>                       
     <survival_time>...</survival_time>         
    
    <training> 
          <report_file>...</report_file>         
	  <train>
             <in_file>...</in_file>            
             <model_file>...</model_file>      
         </train>
         ...
    </training>
    
    <prediction>
	 <report_file>...</report_file>   	 
         <predict>
             <model_file>...</model_file>      	
             <test_file>...</test_file>         
             <predictions_file>...</predictions_file>  
         </predict>
         ...
    </prediction>
    
</dataset>
```
There are three main parts of the dataset definition: the general properties, the `traning` section, and the `prediction` section. General parameters and at least one of the two latter sections must be specified. 

### General properties

The general dataset properties are:
* `label` - label attribute,
* `out_directory` - output directory for storing results, subdirectories for all parameter sets are created automatically inside it,
* `weight` - optional weight attribute,
* `survival_time` - name of the survival time attribute, its presence indicates survival analysis problems.

### Training section

The `training` section allows generating models on specified training sets. It consists of the `report_file` field and any number of `train` subsections. Each `train` subsection is defined by:
* `in_file` - full path to the training file (in ARFF, CSV, XLS format),
* `model_file` - name of the output model file (without full path); for each parameter set, a separate model is generated under location *<out_directory>/<parameter_set name>/<model_file>*.

The `report_file` is created for each parameter set under *<out_directory>/<parameter_set name>/<report_file>* location. It contains a common text report for all training files: rule sets, model characteristics, detailed coverage information, training set prediction quality, KM-estimators (for survival problems), etc. Details on its content can be found [here](./5-Output-files#51-training-report).

### Prediction section

The `prediction` section allows making predictions on specified testing sets using models generated by the `training` section. It consists of the `performance_file` field and any number of `predict` subsections. Each `predict` subsection is defined by:
* `model_file` - name of the input binary model file generated in the `training` part; for each parameter set, a model is searched under location *<out_directory>/<parameter_set name>/<model_file>*, 
* `test_file` - full path to the testing file (in ARFF, CSV, XLS format),
* `predictions_file` - output data file with predictions (without full path); for each parameter set, a prediction is generated under location *<out_directory>/<parameter_set name>/<predictions_file>*.

The `performance_file` is created for each parameter set under *<out_directory>/<parameter_set name>/<performance_file>* location. It contains a common CSV report for all testing files with values of performance measures. [In this section](./5-Output-files#52-prediction-performance-report) one can find all the information concerning performance report.
 

## 1.4. Example

Here we present how to prepare the XML experiment file for an example classification analysis. The investigated dataset named *deals* concerns a problem of predicting whether a person making a purchase will be a future customer. The entire dataset in is split in train and test parts and can be found [here](../tree/master/data/data/deals).

Let the user be interested in two parameter sets:
* *mincov = 5* with *RSS* measure used for growing, pruning, and voting,
* *mincov = 8* with *BinaryEntropy* measure used for growing, user-defined measure described by the equation *2p/n* for pruning, and *C2* for voting.

The corresponding parameter set definition is as follows:
```xml
<parameter_sets>
	<parameter_set name="mincov=5, RSS">
		<param name="min_rule_covered">5</param>
		<param name="induction_measure">RSS</param>
		<param name="pruning_measure">RSS</param>
		<param name="voting_measure">RSS</param>
	</parameter_set>
	
	<parameter_set name="mincov=8, Entropy_User_C2">
		<param name="min_rule_covered">8</param>
		<param name="induction_measure">BinaryEntropy</param>
		<param name="pruning_measure">UserDefined</param>
		<param name="user_pruning_equation">2 * p / n</param>
		<param name="voting_measure">C2</param>
	</parameter_set>
	
</parameter_sets>
```    

The experiment will be performed according to the scheme below:
* name of the label attribute: `class`,
* no weighting,
* output directory: *./results-deals* 
* training set: *../data/deals/deals-train.arff*
* training log file: *training.log*
* testing set: *../data/deals/deals-test.arff*
* testing performance file: *performance.csv*

The corresponding dataset definition is as follows:
```xml
<dataset>
	<label>Future Customer</label>
	<out_directory>./results-deals</out_directory>		
	<training>  
		<report_file>training.log</report_file>           		
		<train>
			<in_file>../data/deals/deals-train.arff</in_file>               	
			<model_file>deals.mdl</model_file> 
		</train>
	</training>
	<prediction>
		<performance_file>performance.csv</performance_file>  
		<predict>
			<model_file>deals.mdl</model_file>      	
			<test_file>../data/deals/deals-test.arff</test_file>            			
			<predictions_file>deals-pred.arff</predictions_file>  	  
		</predict>
	</prediction>
</dataset>
```

In the training phase, RuleKit generates a subdirectory in the output directory for every investigated parameter set. 
Each of these subdirectories contains models (one per training file) and a common text report. 
Therefore, the following files are produced as a result of the training:
* *./results-seismic-bumps/mincov=5, RSS/deals.mdl*
* *./results-seismic-bumps/mincov=5, RSS/training.log*
* *./results-seismic-bumps/mincov=8, Entropy_User_C2/deals.mdl*
* *./results-seismic-bumps/mincov=8, Entropy_User_C2/training.log*

In the prediction phase, previously-generated models are applied on the specified testing sets producing the following files:
* *./results-seismic-bumps/mincov=5, RSS/deals-pred.arff*
* *./results-seismic-bumps/mincov=5, RSS/performance.csv*
* *./results-seismic-bumps/mincov=8, Entropy_User_C2/deals-pred.arff*
* *./results-seismic-bumps/mincov=8, Entropy_User_C2/performance.csv*  

The complete experiment definition in the XML format is available [here](../tree/master/examples/classification-deals.xml). 

Presented aproach can be easily suited to cross-validation experiment with existing splits by specifying multiple `train` and `predict` sections . E.g., let us assume the following scheme:
* trainig sets: *deals-train-1.arff*, *deals-train-2.arff*, ..., *deals-train-10.arff*,
* testing sets: *deals-test-1.arff*, *deals-test-2.arff*, ..., *deals-test-10.arff*,

The corresponding dataset definition is as follows:

```xml
<dataset>
     <label>class</label>
     <out_directory>./results-deals</out_directory>		
    
    <training>  
         <report_file>training.log</report_file>           		
         <train>
             <in_file>../data/deals/deals-train-0.arff</in_file>               	
             <model_file>deals-0.mdl</model_file> 
         </train>
		 
		 <train>
             <in_file>../data/deals/deals-train-1.arff</in_file>               	
             <model_file>deals-1.mdl</model_file> 
         </train>
         ...
		 <train>
             <in_file>../data/deals/deals-train-9.arff</in_file>               		
             <model_file>deals-9.mdl</model_file>  
         </train>
    </training>
    
    <prediction>
     	<performance_file>performance.csv</performance_file>  
         <predict>
             <model_file>deals-0.mdl</model_file>      	
             <test_file>../data/deals/deals-test-0.arff</test_file>            			
             <predictions_file>deals-pred-0.arff</predictions_file>  	  
         </predict>
		 
		  <predict>
             <model_file>deals-1.mdl</model_file>      	
             <test_file>../data/deals/deals-test-1.arff</test_file>            			
             <predictions_file>deals-pred-1.arff</predictions_file>  	  
         </predict>
		 ...
	 
		<predict>
             <model_file>deals-9.mdl</model_file>      	
             <test_file>../data/deals/deals-test-9.arff</test_file>            			
             <predictions_file>deals-pred-9.arff</predictions_file>   	
         </predict>
    </prediction>
    
</dataset>
```

The following files are produced as a result of the training:
* *./results-deals/mincov=5, RSS/deals-0.mdl*
* *./results-deals/mincov=5, RSS/deals-1.mdl*
* *...*
* *./results-deals/mincov=5, RSS/deals-9.mdl*
* *./results-deals/mincov=5, RSS/training.log*
* *./results-deals/mincov=8, Entropy_User_C2/deals-0.mdl*
* *./results-deals/mincov=8, Entropy_User_C2/deals-1.mdl*
* *...*
* *./results-deals/mincov=8, Entropy_User_C2/deals-9.mdl*
* *./results-deals/mincov=8, Entropy_User_C2/training.log*

and prediction:
* *./results-deals/mincov=5, RSS/deals-pred-0.arff*
* *./results-deals/mincov=5, RSS/deals-pred-1.arff*
* *...*
* *./results-deals/mincov=5, RSS/deals-pred-9.arff*
* *./results-deals/mincov=5, RSS/performance.csv*
* *./results-deals/mincov=8, Entropy_User_C2/deals-pred-0.arff*
* *./results-deals/mincov=8, Entropy_User_C2/deals-pred-1.arff*
* *...*
* *./results-deals/mincov=8, Entropy_User_C2/deals-pred-9.arff*
* *./results-deals/mincov=8, Entropy_User_C2/performance.csv*   
