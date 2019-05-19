# Specifying training data

Below is an an example of the .data file in your data folder. This file specifies training data configurations, data set location, and labels.

**You can specify your '.data' file with this command**

```
classes= 1
train  = /home/dkendall/Documents/senior_design/data/train.txt
valid  = /home/dkendall/Documents/senior_design/data/test.txt
names =  data/Roulette.names
backup = /home/dkendall/Documents/senior_design/backup
```

| Variable |    Value      |
|----------|:-------------:|
| Classes  |  number of classes network is to be trained for |
| Train    | path to text file containing line separated paths to each image in the training set |
| Valid    | path to text file containing line separated paths to each image in the test set |
| names    | path to .names file which defines your classes |
| backup   | path to backup folder for backing up weights intermediately|

**Note: the order of the .names file must match the index used in the training data .txt files**


## YOLO Annotations
For every image you are using to train, test, or validate there is a corresponding text file in the same directory

*'image_example.jpg'<-->'image_example.txt'*


#### Example image_example.txt
```
0 0.51625 0.49 0.5425 0.71
0 0.2	  0.1  0.6    0.8
1 0.453	0.456  0.2    0.2
2 0.5   0.5    0.05   0.05
```
#### How to interpret image_example.txt
| Class | X (center)| Y (center) | Width | Height |
|:-----:|:---------:|:----------:|:-----:|:------:|
|0      | 0.51625|0.49|0.5425|0.71|
|0 |0.2	|  0.1 | 0.6  |  0.8 |
|1 |0.453|	0.456 | 0.2  |  0.2|
|2 |0.5 |  0.5  |  0.05 |  0.05|


* X-Y specify the center of the anchor box which is normalized to values between 0-1 based on the height and width of the image
* Width and Height specify the width and height of the anchor box which are normalized values between 0-1 based on the height and width of the corresponding image
* Class specifies the class number whose number corresponds to the index of the class in your specified '.names'
- df ad