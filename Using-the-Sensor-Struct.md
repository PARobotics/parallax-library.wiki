# Sensor Struct

This library provides the `sensor` structure for VEX sensors which makes monitoring their speed and values much more simple. 

## Setup

Define and initialize a `sensor` within your code like the example below:

```
sensor sensor_name;
```

Then, add the port that this sensor is bound to (i.e. in1, dgtl1, I2C_1). For example:

```
sensor_name.port = I2C_1;
```

Next, you need to add a "scaling factor" for the sensor value. This will be multiplied by the raw sensor value, so if you want to convert the raw value into something more meaningful (i.e. degrees), do that here. The scaling factor is a float. For example:

```
sensor_name.scalingFactor = 1.0;
```
 
## Usage

Within any loop where you want to access this sensor's value, call `updateSensorValue(&sensor_name)` (the ampersand is necessary). **This structure will not work without this function call**. Then, you can access the speed and value of the sensor using `sensor_name.speed`and `sensor_name.val`, respectively. Value is equal to the raw sensor value times the scaling factor, and speed is in terms of units (as defined by the scaling factor) per second.