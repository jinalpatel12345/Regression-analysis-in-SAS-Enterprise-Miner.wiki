Welcome to the Regression-analysis-in-SAS-Enterprise-Miner wiki!


File used: Boston.csv

**Diagram:**

![image](https://user-images.githubusercontent.com/50104405/161169839-dde41149-06e1-4bd6-8cd3-858b4817c502.png)



**File import node**

File import node is used to convert selected external flat files into a format that enterprise miner recognizes
Input Variables:
Select input features

![image](https://user-images.githubusercontent.com/50104405/161169899-0daa3008-69ab-4ae7-9a97-b407f4b5a1ae.png)


Target variable is Medv

**Data Partition node**

![image](https://user-images.githubusercontent.com/50104405/161170056-3b4782b3-4290-4c43-b32d-e263169e94e9.png)

Data partition node is used for splitting of data in training, validating and testing 

Training set = 60% Validation set = 30% Test set = 10%

Regression node

![image](https://user-images.githubusercontent.com/50104405/161171376-db270596-4273-4f5d-bfed-2c7e1018c49d.png)

Regression node is used to fit both linear and logistic regression.
Input coding property used to specify the coding method that you want to use with class variables.
Generalized linear model(GLM) specifying how to interpret coefficients for categorical variables.


**Take away**

* The score rankings overlay plot displays both train and validate statistics on the same axis.

![image](https://user-images.githubusercontent.com/50104405/161172803-76177aad-362a-4dd1-b4b4-e0c54805ac39.png)


* Table of the fit statistics from the model

![image](https://user-images.githubusercontent.com/50104405/161172871-b983af77-4828-451b-83fe-5e04e6029654.png)


* Effects plot displays a bar graph of the absolute values of the coefficients in the final model

![image](https://user-images.githubusercontent.com/50104405/161172923-e01a8a5f-5fac-4a2f-b610-dc475f44cecb.png)


