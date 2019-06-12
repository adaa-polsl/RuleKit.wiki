# RuleKit

Rule-based models are of large interest in data analysis as they combine interpretability with high predictive power. We present RuleKit, a versatile tool for rule learning. Based on a sequential covering induction algorithm, it is suitable for classification, regression, and survival problems. The software is equipped with user-guided induction mode, which is particularly useful in verifying hypotheses concerning data. The powerful and flexible experimental environment allows straightforward investigation of different induction schemes. The analysis can be performed in batch mode, through RapidMiner plugin, or R package. A well-documented Java API is also provided for convenience.

# Table of contents

1. [Batch interface](#1-batch-interface)
    1. [General information](#11-general-information)
    2. [Parameter set definition](#12-parameter-set-definition)
    3. [Dataset definition](#13-dataset-definition)
    4. [Example](#14-example)
2. [RapidMiner plugin](#2-rapidminer-plugin)
	1. [Installation](#21-installation)
	2. [Usage](#22-usage)
	3. [Example](#23-example)
3. [R package](#3-r-package)
	1. [Installation](#31-installation)
	2. [Usage](#32-usage)
	3. [Example](#33-example)
4. [Quality and evaluation](#4-quality-and-evaluation)
    1. [Rule quality](#41-rule-quality)
	2. [Model characteristics](#42-model-characteristics)
	2. [Performance metrices](#43-performance-metrices)
5. [Output files](#4-output-files)
    1. [Training report](#51-training-report)
    2. [Prediction performance report](#52-prediction-performance-report)    	
6. [User-guided induction](#6-user-guided-induction)
7. [Library API](#7-library-api)
   
   [References](#references)
