# Sensor Struct

This library provides the `Sensor` structure for VEX sensors which makes monitoring their speed and values much more simple. 

## Setup

First, you must write a "getter" method for this sensor's value. It needs to return an int value, and cannot take parameters. For example:

```
int getLiftValue(){
   return nMotorEncoder[LIFT_MOTOR];
}
```

Then, define and initialize a `Sensor` within your code like the example below:

```
struct Sensor sensor_name = {0, 0, 0, 0, getLiftValue} //replace getLiftValue with your getter method's name 
```
 
## Usage

Within any loop where you want to access this sensor's value, call `updateSensorValue(sensor_name)`. **This structure will not work without this function call**. Then, you can access the speed and value of the sensor using `sensor_name.speed`and `sensor_name.val`, respectively. 