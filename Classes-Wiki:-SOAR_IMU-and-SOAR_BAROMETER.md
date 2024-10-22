# SOAR IMU
### Link to `soar_imu.cpp`
### Link to `soar_imu.h`

This is for the IMU (Integrated Motion Unit) that SOAR uses. This is the Adafruit BNO055 that uses the [Adafruit BNO055 Library](https://github.com/adafruit/Adafruit_BNO055), built on v1.6.3.


***

### SOAR_IMU
Initializes the instance of the IMU sensor.
#### Parameters
```
SOAR_IMU <string>;
```
Input a string that represents the name of the IMU instance.

#### Example
This example creates an instance of `imu_sensor`.
```
SOAR_IMU imu_sensor;
```

*** 


