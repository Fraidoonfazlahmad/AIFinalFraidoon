# AIFinalFraidoon

## Youtube Link
https://youtu.be/EHU0a74vu_8

## Abstract
running through the models with pycaret we get the results that the best models were
- Linear regression
- Ridge regression
- Least angle regression
- Bayesian regression
However, some of the models use via pycaret are perfect, with 0 error and perfect fit which is very suspicious,
When I used non pycaret methods the best way was the random forest model which had a 0.945.


 	      Model 	                        MAE 	    MSE 	      RMSE 	  R2 	    RMSLE 	MAPE 	  TT (Sec)
lr 	    Linear Regression 	            0.0000 	  0.0000 	    0.0000 	1.0000 	0.0000 	0.0000 	0.1750
lasso 	Lasso Regression 	              0.0118 	  0.0003 	    0.0174 	1.0000 	0.0009 	0.0004 	0.1260
ridge 	Ridge Regression 	              0.0000 	  0.0000 	    0.0000 	1.0000 	0.0000 	0.0000 	0.0100
en 	    Elastic Net 	                  0.0134 	  0.0004 	    0.0201 	1.0000 	0.0009 	0.0005 	0.0110
lar 	  Least Angle Regression 	        0.0000 	  0.0000 	    0.0000 	1.0000 	0.0000 	0.0000 	0.0110
llar 	  Lasso Least Angle Regression 	  0.0138 	  0.0004 	    0.0207 	1.0000 	0.0009 	0.0005 	0.0100
br 	    Bayesian Ridge 	                0.0000 	  0.0000 	    0.0000 	1.0000 	0.0000 	0.0000 	0.0110
par 	  Passive Aggressive Regressor 	  0.0581 	  0.0050 	    0.0707 	1.0000 	0.0060 	0.0028 	0.0130
huber 	Huber Regressor 	              0.0995 	  0.0211 	    0.1272 	1.0000 	0.0080 	0.0040 	0.0470
et 	    Extra Trees Regressor 	        0.7823 	  6.2944 	    2.3275 	0.9998 	0.0073 	0.0034 	0.2380
rf 	    Random Forest Regressor 	      1.0446 	  8.4525 	    2.7769 	0.9997 	0.0105 	0.0050 	0.3840
dt 	    Decision Tree Regressor 	      2.5166 	  28.6065 	  5.3138 	0.9991 	0.0201 	0.0110 	0.0180
gbr 	  Gradient Boosting Regressor 	  3.2946 	  28.2747 	  5.3098 	0.9991 	0.0595 	0.0393 	0.1790
knn 	  K Neighbors Regressor 	        12.1033 	311.2388 	  17.6251 	0.9906 	0.3561 	0.3297 	0.0180
ada 	  AdaBoost Regressor 	            21.0056 	657.3163 	  25.6246 	0.9801 	0.7477 	1.4271 	0.0980
omp 	  Orthogonal Matching Pursuit 	  135.5199 	30500.0575 	174.5769 	0.0811 	1.5250 	7.0733 	0.0100
