
 **Introduction:**

The lab 2 is about deep learning concepts and applications. We use different models in deep learning for image classification, text classification etc. Here for the lab the CNN, LSTM, Logistic Regression, Linear Regression models have been applied.

**Objective:**

The main objective of the concepts is to achieve highest possible accuracy and very minimal loss by applying the models.

1. The first task is application of linear regression on Boston housing dataset. The results I have obtained are as follows

![](https://github.com/srnxb/python-Icp1/blob/master/deep_learning_lab/linearregressionoutput.PNG)

The loss and mean absolute error have been plotted in the tensorboard. Changing the parameters have affect on the loss and accuracy. As the batch size is increased the loss and the mean absolute error also increase. As the batch size is decreased the loss and MAE decrease.
When the optimizer is changed it rises a type error as per my code.
When the activation function is changed the loss and the MAE change. When the activation function is sigmoid or tanh the MAE and loss are quite high whereas when the activation function is to relu the MAE and loss obtained are the least.

2. The 2nd task is application of logistic regression on heart disease dataset. The results obtained are as follows

![](https://github.com/srnxb/python-Icp1/blob/master/deep_learning_lab/logisticregressionoutput.PNG)

The accuracy obtained is 1.05. As the hyperparameters values are increased the accuracy also increases.

3. The 3rd task is application of CNN model on spam text dataset. The results obtained are as follows.

![](https://github.com/srnxb/python-Icp1/blob/master/deep_learning_lab/CNNforspamoutput1.PNG)

![](https://github.com/srnxb/python-Icp1/blob/master/deep_learning_lab/CNNforspamoutput2.PNG)

4. The LSTM implementation on Spam data is as follows

![](https://github.com/srnxb/python-Icp1/blob/master/deep_learning_lab/LSTMforSpam.PNG)

5. The comparison between CNN and LSTM for spam data
The accuracy obtained for CNN is 99% and the loss is 0.42 as per my code. The accuracy for LSTM is 100% and the loss is 1.01 at the end of the same number of epochs. Inspite of the accuracy being 100% LSTM is not recommended because the loss is high whereas CNN is a better model as per my code since the loss is less when compared and the accuracy is good.

6. The Image classification using CNN model code is as follows using MNIST dataset

![](https://github.com/srnxb/python-Icp1/blob/master/deep_learning_lab/ImageclassificationCNNoutput.PNG)

**Workflow:**

The dataset is first imported and the data in it is read from the respective csv file.
Then the model is defined, trained and evaluated for accuracy and loss.

**Datasets:**

MNIST

heart.csv

spam.csv

Boston.csv

**Evaluation and Discussion:**

The best model depends on the parameters given in the code. The accuracy and loss are obtained different for different parameters. The best model should have high accuracy and low loss.

**Conclusion:**

The lab work for second module has thus been completed successfully as per requirements.





 
 

 
 





                              

 
 


 











