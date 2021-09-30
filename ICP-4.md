## Lab 1  

Description: Find correlations between features and targets

Objective: find the correlation between ‘survived’ (target column) and ‘sex’ column for the Titanic use case in class. Do you think we should keep this feature?

Implementation:
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%204/Screenshots/Lab%201.PNG)

Video: [Lab 1](https://drive.google.com/file/d/1Y77E1Lwq0ZDLhCskpbrKwSnEK46OArNK/view?usp=sharing)

Conclusion:
1. Learning how to identify key features can help refine the learning of the algorithm either by either removing them or targeting them.
2. Sex should definitely be kept as it was still 70%+ accurate just by using the one point.

## Lab 2  

Description: Implement Naive Bayes on a data set

Objective: Using Naive Bayes use train_test_split to separate a whole data file and then find the score and classification_report of the test/prediction data.

Implementation:
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%204/Screenshots/Lab%202.PNG)

Video: [Lab 2](https://drive.google.com/file/d/15sN7J7tx8UpcNLz1Du5uO9NfrIvAzygw/view?usp=sharing)

Conclusion:
1.  Learning how different methods work on data is important and in this case this was the better option most likely because it doesn't work on the data points corresponding to each other and this is a small amount of data.

2. Going through and playing with the train_test_split was a little tricky at first but was great for learning.  

## Lab 3  

Description: Implement linear SVM on a data set

Objective Using linear SVM use train_test_split to separate a whole data file and then find the score and classification_report of the test/prediction data.

Implementation:
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%204/Screenshots/Lab%203.PNG)

Video: [Lab 3](https://drive.google.com/file/d/1ujAKSvkMukRr4QvMNHae2Kv1GVPdEQh-/view?usp=sharing)

Conclusion:
1. This is a case where I can see the the data set needs to be much larger or isn't great for this purpose. The ingredients needed to find individual types of glasses weren't divergent from each other enough to separate them into distinct groups.

2. I ran into some issues where shown in the pictures certain types were over represented and had some issues with scores and the report couldn't be shown fully because the model didn't predict multiple of the true results.