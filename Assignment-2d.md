## d.Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model. 

### From the observations table, we can see four different sample size for positive, negative and neutral reviews along with the other hyperparameters and their corresponding accuracies when we run the deep learning model.

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question%202d/Sample%20Size.JPG?raw=true)

## Screenshots of code execution and data analysis tasks

### 1st Set - There are 4 layers in the deep learning model and the dropout ratio is set to 0.5 the sample size is 8000

### The accuracy obtained is 91.7%

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/6.%20Sample%20negative%20and%20neutral%20samples.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/Question1/10.%20Fit%20and%20evaluate%20the%20model.JPG?raw=true)

### 2nd Set - There are 5 dense layers in the deep learning model and the dropout ratio is 0.4 and the sample size is 6000

### The accuracy obtained is the lowest 86.7%

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/2nd%20set%20of%20parameters/6.%20Model%20Score.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/1st%20iteration/2.%20Sample%20size%20negative%20and%20neutral.JPG?raw=true)

### 3rd Set - There are 4 layers in the model and dropout ratio is set to 0.5 and sample size is 5000

### The accuracy observed is 87%

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/3rd%20set%20of%20parameters/5.%20Batch%20size.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/3rd%20set%20of%20parameters/2.%20Negative%20and%20neutral%20samples.JPG?raw=true)

### 4th Set - There are 5 dense layers in the model and the dropout ratio is set to 0.6 and sample size is 7000

### The highest accuracy is observed 92.1%. Reducing the sampling size from 8000 to 7000 and increasing the dropout ratio alongwith the number of layers increases the accuracy considerably as compared to the original model

![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/4th%20set%20of%20parameters/6.%20Accuracy%20and%20Prediction.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP_10-KDM/blob/main/Screenshots/4th%20set%20of%20parameters/2.%20Sample%20negative%20and%20neutral%20samples.JPG?raw=true)


## Conclusion - The highest accuracy is observed 92.1%. Reducing the sampling size from 8000 to 7000 and increasing the dropout ratio alongwith the number of layers increases the accuracy considerably as compared to the original model.
