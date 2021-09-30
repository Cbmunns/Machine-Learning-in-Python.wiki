## Lab 1  

Description: Find and remove outliers with visual aids

Objectives: Delete all the outlier data for the GarageArea field (for the same data set in the use case: House Prices).
* for this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies. 

Implementation:
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%205/Screenshots/Lab1_1.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%205/Screenshots/Lab1_2.PNG)

[Video example](https://drive.google.com/file/d/1LDEpa1opmyJtc3oOSGDlpmXwUVNEcBLV/view?usp=sharing)

Conclusions:
1. Something learned is that identifying data that may skew results can't be removed by just a simple algorithm, sometimes just having a visual representation can help tremendously
2. Something hard about this was finding how to adjust the data based on one or two columns but it was easier than I thought.


## Lab 2  

Description: Implement and evaluate Multiple Regression

Objective: Create Multiple Regression for the “Restaurant Revenue Prediction” dataset.
Evaluate the model using RMSE and R2 score.

Implementation:
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%205/Screenshots/Lab2.PNG)

[Video example](https://drive.google.com/file/d/1Qz5Lr97DBuLuSoc5at-M7V_oGI_i8R3k/view?usp=sharing)

Conclusions: 
1. Something learned was using a regression model and change word answers to numbers to help process it
2. Something hard was trying to figure out why R2 was showing negative and ultimately after research it usually happens when the model isn't properly fitted or has so little info that it over trains.

## Lab 3  

Description: Create a regression model by using highly correlated data

Objective: Find top 5 most correlated features to the target label(revenue) and then build a model on top of those 5 features. Evaluate the model using RMSE and R2 score and then compare the result with the RMSE and R2 you achieved in question 2

Implementation:
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%205/Screenshots/Lab3.PNG)

[Video example](https://drive.google.com/file/d/1m82d5QOYupmB0s2RC-S66h3nLSRdwSKd/view?usp=sharing)

Conclusion:
1. Something I learned was how to help refine data when you don't have a surplus and choosing correlated data to help. Mainly R2 still remained negative but it was significantly closer to zero then it was before and RMSE was 1/3 of what it was before.
2. Something hard was how I found the correlated data. I chose a way that that was a bit too clunky that required manual scrubbing and there is probably a better way of doing it. 

