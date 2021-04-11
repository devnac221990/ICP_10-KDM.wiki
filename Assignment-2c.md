## c. Change the dropout ratio in the model and compare results with original configuration (drop out =0.5). Explain any observed changes.

## Result of four different dropout ratio inputs on the accuracy of the model

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question%202c/Dropout%20ratio%201.JPG?raw=true)

### From the above observations, we can see the changes observed in the accuracy of the model using different dropout ratios.

## Screenshots of code execution and data analysis tasks

### 1st Set - There are 4 layers in the deep learning model and the dropout ratio is set to 0.5

### The accuracy obtained is 91.7%

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/8.%20Building%20Deep%20learning%20Model.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/10.%20Fit%20and%20evaluate%20the%20model.JPG?raw=true)

### 2nd Set - There are 5 dense layers in the deep learning model and the dropout ratio is 0.4

### The accuracy obtained is the lowest 86.7%

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/2nd%20set%20of%20parameters/6.%20Model%20Score.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/1st%20iteration/4.%20Layers%20in%20model.JPG?raw=true)

### 3rd Set - There are 4 layers in the model and dropout ratio is set to 0.5

### The accuracy observed is 87%

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/3rd%20set%20of%20parameters/5.%20Batch%20size.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/3rd%20set%20of%20parameters/4.%20Layers%20and%20dropout.JPG?raw=true)

### 4th Set - There are 5 dense layers in the model and the dropout ratio is set to 0.6

### The highest accuracy is observed 92.1%

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/4th%20set%20of%20parameters/6.%20Accuracy%20and%20Prediction.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/4th%20set%20of%20parameters/4.%20Deep%20learning%20model%20add%20layers%20and%20dropout%20ratio.JPG?raw=true)

## Conclusion -  From the above results we can conclude that dropout ratio in combination with the number of dense layers and train/test split ratio and sample size has a profound affect on the accuracy of the model. With dropout (dropout rate less than some small value), the accuracy will gradually increase and loss will gradually decrease first as observed in our case. 
