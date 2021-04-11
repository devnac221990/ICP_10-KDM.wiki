## Download the source code from the following link:
## https://umkc.box.com/s/e9zo5nf6ah6kojpugis0bd95aanx0q8w

## Perform the following:

## 1) Make sure that you can run the source code.

## 1. Importing Packages

### The packages required to perform the execution are imported incliding various libraries

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/1.%20import%20packages.JPG?raw=true)
 
## 2. Download and read the dataset

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/2.%20Download%20and%20read%20the%20dataset.JPG?raw=true)
 
## 3. Drop the unnecessary columns and calulate the polarity

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/3.%20Drop%20unnnecessary%20columns%20and%20calculate%20polarity.JPG?raw=true)

## 4.Plot the rating visualization graph and polarity rating graph

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/4.%20Plot%20rating%20visualization%20and%20polarity%20rating.JPG?raw=true)

## 5. Processing the data and setting the sample size for Positive reviews
### Since the number of positive reviews arelarger in the dataset we perform undersampling to reduce the imbalance in the data 

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/5.%20Data%20preprocessing%20sample%20size.JPG?raw=true)

## 6. The number of samples for neutral and negative reviews is less as compared to positive reviews we use sampling method using pandas to allow the same sample to be repeated more than once 

### It will allow the sampling of same row more than once

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/6.%20Sample%20negative%20and%20neutral%20samples.JPG?raw=true)

## 7. Text Preprocessing

### Cleaning of the text is done by removing punctuation and stop words and create a new column named review consisiting of the cleaned review text andf then we visulaize text review with polarity rating

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/7.%20Text%20Preprocessing.JPG?raw=true)

## 8. Apply one hot encoding and splitting the dataset into training and testing datasets to train the model. The split is done into 70:30 ratio, 70 % of the dataset will be used to train the model and 30% to test the model.

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/8.%20One%20hot%20encoding%20and%20splitting%20the%20dataset%20test%20and%20train.JPG?raw=true)

## 9. Build a deep model layer and add different layers

### In building the model we create dense layers and for each dense layer the input is the number opf units and the activation function 'relu' and the dropout is kept at 0.5. In this model we have four dense layers, the last layer has 3 units for three classes in out data positive, negative and neutral.

### The model is compiled with categorical_crossentropy as the loss function and adam optimizer. early_stop is defined to check the learning of the model and stop further learning if the validation accuracy stops improving.

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/8.%20One%20hot%20encoding%20and%20splitting%20the%20dataset%20test%20and%20train.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/8.%20Building%20Deep%20learning%20Model.JPG?raw=true)

## 10. AFter creating the model we fit the model on our testing dataset to check the accuracy of the model, the batch size is kept as 256 and number of epochs 100. 

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/10.%20Fit%20and%20evaluate%20the%20model.JPG?raw=true)

## 11. Evaluation of the model

### To evaluate the accuracy of the model  we use model_score displaying the test accuracy which is 91.7% 

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/11.%20Prediction.JPG?raw=true)
