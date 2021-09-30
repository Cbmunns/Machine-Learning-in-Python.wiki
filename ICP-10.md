## Lab 1

Objective:   
In the code provided, there are three mistakes which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run

Mistakes found:  
1.) Half the data set was indeterminate data that could heavily skew the data so we remove it  
2.) The input dimension for the first layer was not declared, which is important so we get the shape of the data set to set it  
3.) Sigmoid was improper for this particular model so we switch it to softmax with the output layer of size 2 for pos/neg predictions  


Implementation:  
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP10/Screen%20Shots/Lab1_1.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP10/Screen%20Shots/Lab1_2.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP10/Screen%20Shots/Lab1_3.PNG)

[Video example](https://drive.google.com/file/d/11PPYnu9hctKKf9aeIcqqYu_uR3CXW_b4/view?usp=sharing)

Conclusion:  
1.) Making sure the data and model is set up properly is incredibly important to the performance   
2.) The working model quickly overfits so limiting the epochs to 5 helps retain accuracy  

## Lab 2

Objective:
Add embedding layer to the model, did you experience any improvement?

Implementation:  
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP10/Screen%20Shots/Lab2_1.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP10/Screen%20Shots/Lab2_2.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP10/Screen%20Shots/Lab2_3.PNG)

[Video example](https://drive.google.com/file/d/1OpFu-TE4NLuzJszvhwpY1wpIC4svsCE9/view?usp=sharing)

Conclusions:    
1.) Adding an Embedding layer represents the words as dense vectors that also represent it position and the words around it which allows for better representation.  
2.) Implementing this did increase the accuracy and prevented the quick degradation we saw in the first model.

## Lab 3

Objective:  
Apply the code on 20_newsgroup data set we worked in the previous classes  

Additions:    
1.) Gpu acceleration was necessary to help compute the large dataset  
2.) Since we are processing 20 categories/targets, softmax activation paired with sparse_categorical_crossentropy is a better fit


Implementation:  
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP10/Screen%20Shots/Lab3_1.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP10/Screen%20Shots/Lab3_2.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP10/Screen%20Shots/Lab3_3.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP10/Screen%20Shots/Lab3_4.PNG)

[Video example](https://drive.google.com/file/d/1a9PibpRl-qO4XUPj6hc6W8fNxdKJ_IhA/view?usp=sharing)

Conclusion:  
1.) Even this basic model can work decently on a much more verbose dataset.  
2.) The model needed much more iterations/epochs but was able to achieve ~73% accuracy with minimal tinkering.  