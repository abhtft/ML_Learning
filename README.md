# ML_Learning
Learning points and reference ML (supervised _learning)



--> Fundamentals: Focus topics
1.Regression:
	1.distribution of input features->correlation with output ->jointplot importance.(optional  but higly recommended):genereal
	2.feature selection (based on correlation & normal understanding)->milticollinearity understanding.(optional  but higly recommended)
	3.Causation and correlation (extremelly important): https://www.coursera.org/learn/data-analytics-for-lean-six-sigma/lecture/FF1ip/m4-v3-causality
	4.data cleaning (optional  but higly recommended):any place chatgpt
	5.test train split(other types kfold split ,stratified kfold,...)[random shuffle] (critical): importance of (bias- variance tradeoff or underfit/overfit):
	
	#next steps
	6.scaling of input features(types and importance):standard scaler most important
	7.understanding of gradient descent to reduce error (types gradient descent): 
	8.modelling different models(hit and trial with diff model)->fintune good models further(hyperparameter tuning)
	9.metric evaluation (R2,MSE,MAE,...)
	10.Verification of model assumption[depends on model type]: (yactual and ypred compare),(residual vs yactual dist),(residual dis:normal expected).
	11.Accepting limitations and finalising best possible model. (limitation: high ranom noise/bimodal target,violation in point 10).
	
    ######Advanced(never tried but read only,just knowdge is fine)
	12.people use different models in large dataset (ex. 70% -model1),(30%-model2) and so based on data visualisation by experts(ex. when bimodality occurs)
	13.ensembling methods: (people use many hit and trial to avoid overfit: randomforest,adaboost)etc, and so (part of decision trees).
	14.regularization(avoid overfitting)
	
	
	
-->Reference
	Book: aurelin geron chapter 4
	https://www.coursera.org/learn/data-analytics-for-lean-six-sigma/lecture/FF1ip/m4-v3-causality   (few vedios topic wise)
	https://www.coursera.org/learn/machine-learning-with-python      (few vedios topic wise)
