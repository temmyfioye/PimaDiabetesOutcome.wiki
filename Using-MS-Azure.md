Multiple algorithms were employed through Azure's platform, and after rigorous evaluation, the voting ensemble model emerged as the most effective, achieving a remarkable normalized root mean square error of 38.9%. This ensemble model combined the power of MaxAbsScaler with Random Forest and MaxAbsScaler with LightGBM algorithms.

To provide a visual representation of the entire process, I have included the comprehensive diagram illustrating the crucial steps involved. These steps encompassed data pre-processing, feature engineering and scaling techniques that ultimately produced this exceptional model.
![image](https://github.com/temmyfioye/PimaDiabetesOutcome/assets/26744249/5763f6c1-5fcf-47cf-8389-5217ffe3e954)

Furthermore, through the feature importance analysis, the top four predictors were identified as Glucose, age, BMI, and Diabetes Pedigree Function. The image below vividly presents the relative importance of these features within the logistic regression model.

![chart](https://github.com/temmyfioye/PimaDiabetesOutcome/assets/26744249/78cd396c-b3c8-4a53-bafc-b6a9e66405b9)

The provided dependence plot of the Glucose variable below confirms a positive relationship between the variable and its corresponding feature importance. This indicates that as the value of the Glucose feature increases, its importance in predicting the target variable also tends to increase.
![chart (1)](https://github.com/temmyfioye/PimaDiabetesOutcome/assets/26744249/e3be101e-d411-4840-843e-696bd463bb49)

The positive relationship between the Glucose variable and feature importance suggests that higher values of Glucose have a stronger impact on the predictions made by the model. This implies that the Glucose level plays a significant role in determining the target variable and is an influential factor in the overall performance of the model.

When interpreting the predictions or analyzing the dataset, paying close attention to the Glucose variable can provide valuable insights and contribute to more accurate and reliable results. Overall, this project demonstrates my expertise in utilizing MS Azure Automated ML, evaluating algorithm performance, and effectively interpreting and visualizing model outputs.

Lastly, it is important that domain knowledge is considered and sought before making conclusions.

