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


*Code & Output:*

![](https://github.com/mandaaparna/Python/blob/master/Lab/Lab2/1.jpeg?raw=true)

![](https://github.com/mandaaparna/Python/blob/master/Lab/Lab2/T1.jpeg?raw=true)

![](https://github.com/mandaaparna/Python/blob/master/Lab/Lab2/T21.jpeg?raw=true)

*Task-2:* Implement the Logistic Regression with any data set of your choice except the datasets being discussed in the class or source code. 
1. Show the graph in TensorBoard
2. Show the Loss in TensorBoard
3. Use score=model.evaluate(x_text,y_test)and then print(‘test accuracy’, score[1])to print the accuracy
4. Change three hyper parameter and report how the accuracy changes

For Logistic Regression, we have used 'heart' dataset.The accuracy,loss graphs are shown in tensorboard for different values of learning rate, batch_size and  optimizers and activation functions.
The various optimizers used are SGD, adam.
The various activation functions used are Sigmoid,Softmax.


*Code & Output:*



![](https://github.com/mandaaparna/Python/blob/master/Lab/Lab2/T22.jpeg?raw=true)

![](https://github.com/mandaaparna/Python/blob/master/Lab/Lab2/T23.jpeg?raw=true)

*Task-3:* Implement the text classification with CNN model on Spam text classification dataset or Reuters dataset. 

For this task we have used Spam Text Dataset. We have used 1D Convolutional Kernals, MaxPooling and dropped neurons using dropout to  overcome overfitting.

*Code & Output:*

![](https://github.com/mandaaparna/Python/blob/master/Lab/Lab2/3.jpeg?raw=true)


*Task-4:* Implement the text classification with LSTM modelon Spam text classification dataset or Reuters dataset.

For this task we have used Spam Text Dataset. Data is tokenized and sequenced.Padding is applied to the sequenced data. LSTM model is applied to this data.If the output is zero the text is identified as not spam.If the output is 1 the text is identified as spam.


*Code & Output:*

![](https://github.com/mandaaparna/Python/blob/master/Lab/Lab2/4.jpeg?raw=true)


*Task-5:* Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results.

For text classification with CNN model, accuracy is 98%

For text classification with LSTM model, accuracy is 99%

The accuracy for LSTM model is higher compared to CNN model.As we are dropping the features recurrently in LSTM,the accuracy is higher. LSTM is slow for which it gives different accuracies for each time the text is given as input, where it trains for each continuous text data feed. So, LSTM model is better for text classification compared to CNN.


*Code & Output:*

![](https://github.com/mandaaparna/Python/blob/master/Lab/Lab2/5.jpeg?raw=true)


*Task-6:*  Implement the image classification with CNN model, with a new dataset which is not used in the class.


*Code & Output:*

![](https://github.com/mandaaparna/Python/blob/master/Lab/Lab2/6.jpeg?raw=true)
![](https://github.com/mandaaparna/Python/blob/master/Lab/Lab2/T61.jpeg?raw=true)
![](https://github.com/mandaaparna/Python/blob/master/Lab/Lab2/T62.jpeg?raw=true)

*Output:*

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-2.PNG)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-3.PNG)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-4.PNG)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-5.PNG)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-6.PNG)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-7.PNG)

![](https://raw.githubusercontent.com/Lohithayenugu/Python-DL/master/Lab1/6-8.PNG)

*Conclusion:*

We have understood and implemented the above-mentioned concepts.The loss and accuracy graphs are plotted in tensorboard. Linear Regression , Logistic Regression models are evaluated. Text Classification is implemented using CNN and LSTM models and the accuracies are compared. Image classification is implemented using CNN.



