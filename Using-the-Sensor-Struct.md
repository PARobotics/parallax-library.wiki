# Sensor Struct

This library provides the `sensor` structure for VEX sensors which makes monitoring their speed and values much more simple. 

## Setup

Define and initialize a `Sensor` within your code like the example below:

```
sensor sensor_name;
```

Then, add the port that this sensor is bound to (i.e. in1, dgtl1, I2C_1). For example:

```
sensor_name.port = I2C_1;
```
 
## Usage

Within any loop where you want to access this sensor's value, call `updateSensorValue(sensor_name)`. **This structure will not work without this function call**. Then, you can access the speed and value of the sensor using `sensor_name.speed`and `sensor_name.val`, respectively. 