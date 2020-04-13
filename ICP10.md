### Name: Madhuri Sarda
### Class ID: 12
### Student ID: 16291679
## Task: 
1. compare your findings with original train/test split (80/20). Explain why you are observing these changes (if any).
2. Also change the validation reviews and run the model again. Report any changes you observe and explain your results. 

## Source code:
[src](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp10/Sentiment_Analysis.py)

## Findings:
* Threshold Values:
The 'threshold_factor' is used to define the ratio in which the data set is to be split for training and test purposes. The default threshold factor we have taken is '0.8' which means 80% data is used for training and 20% is used for test purposes.
Input:
* ![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp10/threshold_80_code.PNG)
* ![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp10/threshold_75_code.PNG)
* ![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp10/threshold_65_code.PNG)

* Outputs:
* ![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp10/threshold_80_output.PNG)
* ![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp10/threshold_75_output.PNG)
* ![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp10/threshold_65_output.PNG)

When the train and test data is split in the ratio 80:20, the model performs with an accuracy of '0.735'. It reduces to be 0.728 when the ratio is revised as 75:25. However, when the ratio of data split is further reduced to 65:35, the performance of the model begins to improve with an accuracy of 0.745.

The results shows that the model gives the most optimum results when the split ratio does closer to the ratio 60:40.
## Validation Review Updates:
* Input:
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp10/validationReview_input.PNG)
* Output:
![](https://github.com/madhurisarda/CS5560MadhuriICPSubmission/blob/master/icp10/validationReview_output.PNG)