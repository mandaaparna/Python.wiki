*Lab Assignment-2*

*Team Members:*

Aparna Manda: 23

Lohitha Yenugu: 43

*Youtube Link:* [Video Link](https://youtu.be/vuZ8n6RpbuM)

*Introduction:* This lab assignment focuses on Deep Learning. In this assignment, we implemented image classification with CNN, text classification with CNN and LSTM, Logistic Regression and Linear Regression.

*Objective:* To implement below tasks:

1. Linear Regression
2. Logistic Regression
3. Text Classification with CNN
4. Text Classification with LSTM
5. Compare 3 and 4 results
6. Image Classification with CNN

*Requirements:*

1. PyCharm IDE
2. Python 3.7
3. Anaconda Interpreter
4. Keras
5. TensorBoard

*Approaches/Methods:*
 
1. Numpy and pandas packages are imported for data cleaning.

2.Performed EDA for all the machine learning tasks before building the model.

3. Performed RMSE and R2 calculation for evaluating classification algorithms, Silhouette scores for evaluating clustering algorithms.

*WorkFlow:*

*Task-1:* Implement the LinearRegressio nwith any data set of your choice except the datasets being discussed in the class or source code. 
1. Show the graph in TensorBoard.
2. Plot the loss and then change the below parameter and report your view how the result changes in each case
   *   learning rate
   *   batch size
   *   optimizer
   *   activation function



For Linear Regression, we have used boston_housing dataset. The accuracy,loss graphs are shown in tensorboard for different values of learning rate, batch_size and  optimizers and activation functions.
The various optimizers used are SGD, adam.
The various activation functions used are Sigmoid,Softmax.

*Output:*

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/1-1.jpeg)

*Task-2:* Implement the Logistic Regression with any data set of your choice except the datasets being discussed in the class or source code. 
1. Show the graph in TensorBoard
2. Show the Loss in TensorBoard
3. Use score=model.evaluate(x_text,y_test)and then print(‘test accuracy’, score[1])to print the accuracy
4. Change three hyper parameter and report how the accuracy changes

For Logistic Regression, we have used 'heart' dataset.The accuracy,loss graphs are shown in tensorboard for different values of learning rate, batch_size and  optimizers and activation functions.
The various optimizers used are SGD, adam.
The various activation functions used are Sigmoid,Softmax.


*Output:*

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/2-1.jpeg)

*Task-3:* Write a python program to create the following management systems. 

1. Airline Booking Reservation System (e.g. classes Flight, Person, Employee, Passenger, etc.)

*Prerequisites:* 

a. Your code should show inheritance at least once. 

b. Your code should have one super call 

c. Use at least one private data member in your code. 

d. Create instances of all classes and show the relationship between them

*Code:*

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/3-1.jpeg)

*Output:*

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/3-2.jpeg)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/3-3.jpeg)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/3-4.jpeg)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/3-5.jpeg)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/3-6.jpeg)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/3-7.jpeg)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/3-8.jpeg)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/3-9.jpeg)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/3-10.jpeg)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/3-11.jpeg)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/3-12.jpeg)

*Task-4:* Create Multiple Regression by choosing a dataset of your choice (again before evaluating, clean the data set with the EDA learned in the class). Evaluate the model using RMSE and R2 and also report if you saw any improvement before and after the EDA.

**Observations:** After applying EDA(removing the null values and dropping non-correlated features), we saw that R2 value is increased slightly and RMSE valued is decreased. 

*Code:*

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/4-1.PNG)

*Output:*

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/4-2.PNG)

*Task-5:* Pick any dataset from the dataset sheet in the class sheet or online which includes both numeric and non-numeric features. 

a. Perform exploratory data analysis on the data set (like Handling null values, removing the features not correlated to the target class, encoding the categorical features, ...) 

b. Apply the three classification algorithms Naïve Baye’s, SVM and KNN on the chosen data set and report which classifier gives a better result.

**Observation:** For the iris dataset, SVM classifier gave a better result.

*Code:*

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/5-1.PNG)

*Output:*

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/5-2.PNG)

*Task-6:* Choose any dataset of your choice. Apply K-means on the dataset and visualize the clusters using matplotlib or seaborn.

a. Report which K is the best using the elbow method.

b. Evaluate with silhouette score or other scores relevant for unsupervised approaches (before applying clustering clean the data set with the EDA learned in the class)

**Observations:** For the diamonds dataset, using the elbow method, the optimal K is taken as 3.    

*Code:*

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-1.PNG)

*Output:*

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-2.PNG)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-3.PNG)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-4.PNG)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-5.PNG)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-6.PNG)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-7.PNG)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-8.PNG)

*Conclusion:*

We have understood and implemented the above-mentioned concepts and created multiple regression and evaluated R2 and RMSE scores and classified trained models like Naive Baye's, SVM and KNN and applied K-means clustering and plotted them.

Attachments area
Preview YouTube video Python_Lab1


