## Lab 1 and 2

Objective: Add an extra hidden layer to autoencoder as well as visualize before and after of the test images.  

Implementation:  
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP13/Screenshot/Lab1_1.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP13/Screenshot/Lab1_2.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP13/Screenshot/Lab1_3.PNG)

[Example video](https://drive.google.com/file/d/1oLoZ8gBjR4xyVCJhqJM3daMB0b2gU6YQ/view?usp=sharing)

Observations:  
There was issues with the optimizer and loss so it was switched to adam and mean square error which resulted in recognizable images.
Adding the extra hidden layer helped boost accuracy from 0.0175 -> 0.026 not too accurate but an improvement.  
The loss also got reduced from 0.0164 -> 0.0131.
After the extra layer and some fine tuning our decoded image shows that our model picked up the general shape and some key features, namely the sole of the shoe.

## Lab 3 and 4

Objective:   
Apply the previous changes to the new model that utilizes denoising and then plot its progression.

Implementation:  
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP13/Screenshot/Lab2_1.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP13/Screenshot/Lab2_2.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP13/Screenshot/Lab2_3.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP13/Screenshot/Lab2_4.PNG)

[Example video](https://drive.google.com/file/d/1hCVzE4E35GNGy8FeJLYnNao8fkf4skTS/view?usp=sharing)

Observations:   
Overall it wasn't as effective in raw numbers compared to the other basic autoencoder. But you can clearly see that the end images are more crisp than the previous ones and was able to clearly pick out key features from an image that contained a fair amount of noise. Not every image you test will perfect and my using denoising we can better train our model to identify key features. 