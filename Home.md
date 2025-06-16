# RuleKit2

Rule-based models are often used for data analysis as they combine interpretability with predictive power. We present RuleKit2, a versatile tool for rule learning. Based on a sequential covering induction algorithm, it comes with a set of useful features:
* Suitability for different kind of problems:    
    * classification,
    * regression,
    * survival. 
* User-guided induction for verifying hypotheses concerning data dependencies which are expected or of interest.
* Contrast set mining.
* Different experimental environments:   
    * standalone command line tool implemented in Java,
    * Python package: [https://github.com/adaa-polsl/RuleKit-python](https://github.com/adaa-polsl/RuleKit-python),
    * browser application  with a graphical user interface: [https://ruleminer.github.io/rulekit-gui](https://ruleminer.github.io/rulekit-gui).
* Documented Java API: [https://adaa-polsl.github.io/RuleKit](https://adaa-polsl.github.io/RuleKit). 
  
Unlike the first revision, RuleKit2 does not depend on RapidMiner. Running RuleKit as a RapidMiner plugin and R package is no longer supported in version 2. The overview of RuleKit2 architecture is presented below.

<img src="https://github.com/adaa-polsl/RuleKit/raw/master/img/architecture-v3.png" alt="RuleKit2 architecture" width="800">

RuleKit provides latest versions of our algorithms (some of them were initially published as independent packages and integrated later):
* LR-Rules ([Wróbel et al, 2017](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-017-1693-x)) - survival rules induction,
* GuideR ([Sikora et al, 2019](https://www.sciencedirect.com/science/article/abs/pii/S0950705119300802?dgcid=coauthor)) - user-guided induction.
* RuleKit-CS ([Gudyś et al, 2024](https://www.sciencedirect.com/science/article/pii/S0957417424002410?dgcid=author)) - contrast set mining.

# Prerequisites

The software requires Java Development Kit in version 8 to work properly. In Windows one can download the installer from Oracle webpage. In Linux, a system package manager should be used instead. For instance, in Ubuntu 16.04 execute the following command:
```
sudo apt-get install default-jdk
``` 

# References

[Gudyś, A, Maszczyk, C, Badura, J, Grzelak, A, Sikora, M, Wróbel, Ł (2025) RuleKit 2: Faster and simpler rule learning, arXiv:2504.20650](https://arxiv.org/abs/2504.20650)

[Gudyś, A, Sikora, M, Wróbel, Ł (2024) Separate and conquer heuristic allows robust mining of contrast sets in classification, regression, and survival data, Expert Systems with Applications, 248: 123376](https://www.sciencedirect.com/science/article/pii/S0957417424002410?dgcid=author)

[Gudyś, A, Sikora, M, Wróbel, Ł (2020) RuleKit: A comprehensive suite for rule-based learning, Knowledge-Based Systems, 194: 105480](https://doi.org/10.1016/j.knosys.2020.105480)

[Sikora, M, Wróbel, Ł, Gudyś, A (2019) GuideR: a guided separate-and-conquer rule learning in classification, regression, and survival settings, Knowledge-Based Systems, 173:1-14.](https://www.sciencedirect.com/science/article/abs/pii/S0950705119300802?dgcid=coauthor)

[Wróbel, Ł, Gudyś, A, Sikora, M (2017) Learning rule sets from survival data, BMC Bioinformatics, 18(1):285.](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-017-1693-x) 
