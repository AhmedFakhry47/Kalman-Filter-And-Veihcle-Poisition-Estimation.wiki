**Kalman-Filter-And-Veihcle-Poisition-Estimation** 

Testing the kalman filter with a very simple example which is :
-A veihcle that is moving on straight rails, it's initially stationary at position zero
-There are two state variables ( Position x , Velocity x ) and this simplification is for having a linear system

**Dependencies**
-Numpy 
-Matplot Library to plot Estimated states vs GroundTruth


First part of the code is about generating data for the above scenario
The following picture shows generated GroundTruth data and Sensor measurements  
![](https://drive.google.com/file/d/1FCZhIY1vMl5VwgaPrc1YYpzKY25j8Wc7/view?usp=sharing)

Second part is testing the Kalman filter 
The following picture shows Estimated states by Kalman filter Vs GroundTruth data
![](https://drive.google.com/file/d/1lGLiiIqYSXz_36EQfAnWORO208aOxviM/view?usp=sharing)