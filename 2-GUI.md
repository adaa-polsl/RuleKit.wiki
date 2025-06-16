In contrast to RuleKit 1, where the graphical user interface was provided by the RapidMiner plug-in, the second revision includes a browser application wrapping RuleKit-python. This made configuration of algorithms' parameters and defining expert knowledge more intuitive. New functionalities like visualization of survival function estimates were also added.

The RuleKit 2 GUI is available at [https://ruleminer.github.io/rulekit-gui](https://ruleminer.github.io/rulekit-gui)

## Example

In the following subsection we show an example train-test analysis with a use of RuleKit 2 GUI. The investigated dataset is named *bone-marrow* and describes survival of pediatric patients with several hematologic diseases, who were subject to the unmanipulated allogeneic unrelated donor hematopoietic stem cell transplantation. The set in the CSV format required by GUI can be downloaded from ([here](../tree/master/data/bone-marrow-uci.csv)).

The analysis consists of several steps performed on consecutive tabs:
* Dataset - loading dataset,
* Model - setting model parameters and, optionally, expert's knowledge,
* Rules - investigating resulting rules,
* Evaluation - model evaluation on training and testing sets.

The screenshots of the analysis performed step-by-step was shown below.

![](images/gui-dataset.png)

---

![](images/gui-model.png)

---

![](images/gui-rules.png) 

---

![](images/gui-evaluation.png)

