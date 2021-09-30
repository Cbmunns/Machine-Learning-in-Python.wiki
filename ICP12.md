## Lab 2

Objective:  
Using the source code provided, save a fitted model and then load it to test and individual data point.

Implementation:  
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP12/Screenshots/ICP12_1.PNG)

[Example video](https://drive.google.com/file/d/1cv09jLrCbmNm4B6vx4QFYHdA1NcjyoBz/view?usp=sharing)

Conclusion:  
Being able to save a model is incredibly useful, as fitting can take hours in some cases so having something ready to run new data on is great plus it allows for portability in other applications. Here we did run it on a single new tweet that was preprocessed, but unfortunately the model at this time was not accurate enough to properly identify it.

## Lab 2

Objective:  
Implement GridsearchCV on the provided code

Implementation:  
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP12/Screenshots/ICP12_2.PNG)  

[Example video](https://drive.google.com/file/d/1_RQeMBK36g_T-Z_xwzGkym05mmnAg-Sw/view?usp=sharing)

Conclusion:  
GridsearchCV allows us to run multiple parameters on our model regarding our training set to fit which one had the best initial results. Though it doesn't validate on a test set, every model has to be custom fit for each data set and this allows for some automation on tinkering. This is provide a different amount of epoch and batches that lead to a greater accuracy.

## Lab 3

Objective:  
Apply a new data set to the model.

Implementation:  
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP12/Screenshots/ICP12_3.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP12/Screenshots/ICP12_4.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP12/Screenshots/ICP12_5.PNG)

[Video example](https://drive.google.com/file/d/1r9f-zTRUyj3Q0k6Snh6ZwK_2trE64oWi/view?usp=sharing)

Conclusion:  
Another revisit to a key lesson in being able to refit and adjust an already made model to work on a new data set. Here we adjusted the preprocessing and allocation to better fit the info and then changed the output neurons to fit the new targets. Even on a basic model we were able to achieve 98% accurate on our test set but it was higher than our training set which may be due some issues.