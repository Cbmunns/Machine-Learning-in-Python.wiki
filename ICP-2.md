## Lab 1  

Lab assignment: Write a program, which reads height (feet.) of N students into a list and convert these heights to cm in a separate list.

N: No of students (Read input from user)
Ex: L1: [5.2, 5.4, 5.6, 6.1]
Output: [158.4, 164.5, 170.6, 185.9]


Description: Run through list of height in feet and multiply by 30.48 and round to the first decimal to get the height in cm that the assignment wanted.

![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%202/Screenshots/Lab_1.PNG)

[Video example](https://drive.google.com/file/d/1ELhsfHvWFMq-moFyupH6-mSnRdmTroRa/view?usp=sharing)  

## Lab 2  

dLab assignment: Given a non-negative integer num, return the number of steps to reduce it to zero. If the current number is even, you have to divide it by 2, otherwise, you have to subtract 1 from it.”

Example 1:

Input: num = 14

Output: 6

•	Explanation: 

•	Step 1) 14 is even; divide by 2 and obtain 7.

•	Step 2) 7 is odd; subtract 1 and obtain 6.

•	Step 3) 6 is even; divide by 2 and obtain 3. 

•	Step 4) 3 is odd; subtract 1 and obtain 2. 

•	Step 5) 2 is even; divide by 2 and obtain 1. 

•	Step 6) 1 is odd; subtract 1 and obtain 0.

Description: input number, while it is not 0 check if it's even or odd using modulus. If even divide by 2, if odd minus 1. After add to the counter for steps then output when done.

![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%202/Screenshots/Lab_2.PNG)

[Example video](https://drive.google.com/file/d/1_gS2xHrmBBAhQEhWkomSsFR1cqF7W889/view?usp=sharing)

## Lab 3  

Lab assignment: Write a python program to find the wordcount in a file for each line and then print the output. Finally store the output back to the file.
       Input: a file includes two line
       Python Course
       Deep Learning Course 

       Output:
       Python: 1
       Course: 2
       Deep: 1
       Learning: 1

Description: Read the file line by line, turn those line into lists of char. Parse through them and find words by looking for spaces or next line. If a full word is found, run it through the dictionary function where if it is a new word it establishes it in the dictionary with a 1 count. If it does exist just add to it. Close the file then open the file to append the count data. At the same time print the data in terminal and write it in the file then close.

Example 1
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%202/Screenshots/Lab_3.1.1.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%202/Screenshots/Lab3.1.2.PNG)

Example 2
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%202/Screenshots/Lab_3.2.1.PNG)
![](https://github.com/Cbmunns/Machine-Learning-in-Python/blob/master/ICP%202/Screenshots/Lab_3.2.2.PNG)

[Example video](https://drive.google.com/file/d/1YxqzOWMnmObUAWwLJ5p3oeXHV142Dbir/view?usp=sharing)