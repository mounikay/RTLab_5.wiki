In this lab assignment, we have designed a video application that classifies the objects in the video.
Firstly, we have done Object Detection for the input video and extracted Features for the entire video and the given objects. These extracted features are fed in to spark, which acts as a training model and Testing model is used for Image Classification. Image Classification is done based on Decision Tree Algorithm as we are providing small training dataset.

The below screenshot shows the confusion matrix  for the two objects which predicts the performmance of a model as we can see the truth value of objects is 1, which clearly implies that it is a perfect model.

![](https://github.com/mounikay/RTLab_5/blob/master/LabAssignment5/Screenshots/ConfusionMatrix.png)
 

In the below screenshot, F-Measure, Precision and Recall are reported.

![](https://github.com/mounikay/RTLab_5/blob/master/LabAssignment5/Screenshots/PFR.png)
 

As per the training dataset, the bounding box in the below screenshot represents Object1.

![](https://github.com/mounikay/RTLab_5/blob/master/LabAssignment5/Screenshots/Object1.JPG)
 

Similarly, the bounding box in the below screenshot represents Object2.

![](https://github.com/mounikay/RTLab_5/blob/master/LabAssignment5/Screenshots/Object2.JPG)
 


 