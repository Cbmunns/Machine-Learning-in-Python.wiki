## Lab 1

Objective: Add additional convolutional layers to make you model more robust

Implementation:  
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP11/Screenshots/ICP11_1.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP11/Screenshots/ICP11_2.PNG)
<h1>Original Model with ~71% accuracy:  </h1>  
  
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP11/Screenshots/ICP11_9.PNG)
<h1>Updated Model:  </h1>  
  
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP11/Screenshots/ICP11_3.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP11/Screenshots/ICP11_4.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP11/Screenshots/ICP11_5.PNG)

[Video example](https://drive.google.com/file/d/1ig2VBTln61cnQDGAm3PQFIMNdCGmzRh3/view?usp=sharing)


Conclusions:   
In this lab we needed to add and adjust a preexisting model flushing it out with more convolutional layers with varying patterns of Dropout(removal of data/ white noise) and Maxpooling(selecting only the major features) as well as changing the feature size of each layer to examine each piece of info differently. Here we see we can tinker with our model on how it "looks" or "examines" our images to help it recognize notable feature better for identification. Increase of performance in this case was 71%->78%


## Lab 2

Objective: Pull the first 4 images from the test file and test them individually

Implementation:  
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP11/Screenshots/ICP11_6.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP11/Screenshots/ICP11_7.PNG)

[Video example](https://drive.google.com/file/d/1wpdt4tEdqaFkrJR34E04vOIULJRN5sKH/view?usp=sharing)

Conclusions:  
Here we were able to use the existing model to make predictions on individual images, potentially for work in external uses. But being able to see the raw image and how accurate or varied the predictions can be really helps give a better idea of what is happening. I used argmax to choose the index with the highest value prediction, but the raw output through softmax put some percentage on each exit node on how confident it was on the prediction. This could be a really important tool to utilize as it may show which answer or features it is favoring or overlearning.

## Lab 3

Objective: Plot the accuracy of the model over the epochs

Implementation:  
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP11/Screenshots/ICP11_8.PNG)


[Video example](https://drive.google.com/file/d/17EvdtVbK4xO-Di-9CiT18fhmleKoKOv_/view?usp=sharing)

Conclusions:  
Simple progression chart of loss and accuracy. Like all models it was reaching towards 100% while the validation set diverged at some point. Around Epoch 10 is when we started to see diminishing returns with the model converging to ~85% but the results really converging towards 80%. Similar results are seen with the model loss.