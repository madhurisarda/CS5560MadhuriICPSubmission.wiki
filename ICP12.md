### Name: Madhuri Sarda
### Class ID: 12
### Student ID: 16291679
## Task:
a)The data in spam.csv file has a class imbalance issue. Usually, there are various techniques to handle class imbalance in the data, but the two widely used one are:
  a.Random Oversampling: Randomly duplicate examples in the minority class.
  b.Random Undersampling: Randomly delete examples in the majority class.
b)ICP Tasks:
  •Solve the data imbalance issue with either random Undersampling or random oversampling.
  •Report on new class ratio
  •Compare the model performance on this modified data.
## Source code:
[code](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/icp12.py)
## Output:
* Read the data by storing it in My Drive.
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/1.PNG)
* Let's see how the original data looks like
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/2.PNG)
* After applying undersampling, i.e. duplicating the data in the minority class, the change looks like this:
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/3.PNG)
* Before oversampling:
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/4.PNG)
* Oversampling of the data, i.e. removing random data in the majority class, makes it look like:
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/5.PNG)
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/6.PNG)
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/6_output.PNG)
## ICP Task 2:
* Before Up/Down Sampling
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/7.PNG)
* Up Sampling
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/8.PNG)
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/9.PNG)
* Down Sampling
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/10.PNG)
* After under sampling: The class ratio is 25% for spam and 75% for ham i.e., 747 for spam and 1494 for ham
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/11.PNG)
* After over sampling: the class ratio is 50% each for ham and spam i.e., 4825 for ham and 4825 for spam
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/12.PNG)
* Accuracy 
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp12/13.PNG)