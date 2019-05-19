# Specifying training data

The example below is an an example of the .data file in your data folder of your YOLOv3 project. This file specifies training data configurations. 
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
