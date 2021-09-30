## Lab 1

Description: Apply KMeans to a data set to find clustering

Objective: 1. Apply K means clustering in the data set provided.  
•	Remove any null values by the mean.  
•	Use the elbow method to find a good number of clusters with the KMeans algorithm  
•	Calculate the silhouette score for the above clustering


Implementation:
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%206/Screenshots/Lab%201.PNG)

[Video example](https://drive.google.com/file/d/1eECacXDtJXlw0Z2M4YosIpWKuJxYHjVs/view?usp=sharing)

Conclusion:
1. Something learned: Calculating the Silhouette score is finding out how much data overlaps between clusters ranging from -1 to 1. 1 meaning the data is completely independent with no overlap. The closer to 0 though the more that data over laps. negative scores are usually an indication of issues with model.
2. Something hard: The curve of the elbow method was pretty curved throughout the whole thing so finding the best number of clustering required a little trial and error.

## Lab 2

Description: Apply feature scaling to the data set

Objective: Try feature scaling and then apply KMeans on the scaled features. Did that improve the Silhouette score? If Yes, can you justify why

Implementation:
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%206/Screenshots/Lab%202.PNG)

[Video example](https://drive.google.com/file/d/1vDOKy27e78akoTYyr7YC8Y2v49MZUmwa/view?usp=sharing)

Conclusion
1. Something learned: Feature scaling is typically good to implement to help reduce distances in data  when each feature may have vastly different magnitudes for data. 
2. Something hard: For this I saw that the Silhouette score actually went down meaning more overlap. I tried tinkering with it but after more research found that Kmeans bases its values on Euclidian distances and since the data was vastly different from feature to feature and that it was reduced to be more consistent, it made a little more sense.

## Lab 3  

Description: Apply PCA to a dataset before Kmeans

Objective: Apply PCA on the same dataset. Apply kMeans algorithm on the PCA result and report your observation if the silhouette score improved or not?

Implementation:
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%206/Screenshots/Lab%203.PNG)

[Video example](https://drive.google.com/file/d/1MiTSTMm1RqoxTRVpDgg1IEiZ92AD0fPQ/view?usp=sharing)

Conclusion:
1. Something learned: PCA is used for dimensional reduction, this allowed the now scaled data to be more clear and concise raising the Silhouette score back to a much higher value.
2. Something hard: Balancing the scaling and PCA to allow for a good score was a little iffy but got something that improved the score a bit.