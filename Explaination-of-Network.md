# Functionality

## Activity Diagram
The purpose of this network is to take in positional data, process this data frame to frame to extract position/speed data, then port this into a network of your choosing. This portion is fairly modular and you can define your state variables and predictive model.


![Beating Roulette Physics Project Machine Learning](http://dustinkendall.com/images/software/beating_roulette.png)


## Code Explanation

### PV2SV.py

This file contains different StateVector classes depending on how you would like to define your state vector. 

This class would be better off being an abstract class with a method override for `get_tensor(detection_list)` method, so the user can define their own tensors and state variables which comply with their prediction model. 

In `StateVector` the object will keep track of previous detections and use them for calculations with the current detections to obtain speed. 

There is also a static method called pv2sv which takes in a file or directory and 
