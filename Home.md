Welcome to the PimaDiabetesOutcome wiki!
In this project, my objective was to develop a logistic regression model using Python and MS Azure Automated ML with the renowned Pima Diabetes dataset. 
For the Python two versions three versions were created.
1. The main one was created using the missing values (represented as 0s) in the features columns. This can be found [here](https://www.kaggle.com/code/apttemi/predicting-diabetes-outcome)
2. A branch version that was created in which all the feature rows with missing values were dropped. This can be found [here](https://www.kaggle.com/code/apttemi/fork-of-predicting-diabetes-outcome)
3. A third branch which was create in which the missing values in the features columns were processed by using random imputation on the feature column to replace zero values. This can be found [here](https://www.kaggle.com/code/apttemi/fork-of-fork-of-predicting-diabetes-outcome)
4. A fourth branch was created using Azure. Detailed information about it can be found here
Multiple algorithms were employed through Azure's platform, and after rigorous evaluation, the voting ensemble model emerged as the most effective, achieving a remarkable normalized root mean square error of 38.9%. This ensemble model combined the power of MaxAbsScaler with Random Forest and MaxAbsScaler with LightGBM algorithms.

To provide a visual representation of the entire process, I have created a comprehensive diagram illustrating the crucial steps involved. These steps encompassed data pre-processing, feature engineering, scaling techniques, and the utilization of the Automated ML algorithm that ultimately produced this exceptional model.


Furthermore, through the feature importance analysis, the top four predictors were identified as Glucose, age, BMI, and DiabetesPedigreeFunction. The image below vividly presents the relative importance of these features within the logistic regression model.
![chart](https://github.com/temmyfioye/PimaDiabetesOutcome/assets/26744249/78cd396c-b3c8-4a53-bafc-b6a9e66405b9)

Overall, this project demonstrates my expertise in utilizing MS Azure Automated ML, evaluating algorithm performance, and effectively interpreting and visualizing model outputs.