*This functionality requires the use of the [Sensor struct](https://github.com/PARobotics/Robotics-Library/wiki/Using-the-Sensor-Struct) and the [PID Struct](https://github.com/jeffreyshen19/parallax-library/wiki/PID-Control).*

This library provides functionality to control the movement of the drive train (say, move it forward by 2 inches), and also contains a field positioning system (say, to access the current position of the robot on the field). 

## Setup

In config.c: 

```
#define USE_MOVE 1
```

Next, initialize all relevant values (in pre-autonomous, usually):

```
initializeDrive(float d2r, sensor* leftS, sensor* rightS, sensor* gyroS)
```

`leftS` is a pointer to the sensor on the left side of the drive train, `rightS` is for the right side, and `gyroS` is for the robot's gyroscope. The scaling factor for `leftS` and `rightS` must convert ticks to 0.1 inches, and the scaling factor for `gyroS` must convert ticks to 0.1 degrees. 

[insert explanation on d2r].

Finally, in config.c, create the method `void move(int V, int H, int X)`. This method should move the drive train based on `V` (forwards/backwards voltage), `H` (rotational voltage), and `X` (strafing voltage). 

For example: 
```
void move(int V, int H, int X){
  motorReq[M_WHEEL_L1] = BOUND(V + H, -127, 127);
  motorReq[M_WHEEL_L2] = BOUND(V + H, -127, 127);
  motorReq[M_WHEEL_R1] = BOUND(V - H, -127, 127);
  motorReq[M_WHEEL_R2] = BOUND(V - H, -127, 127);
}
```

## Usage

### Movement Functions


### Field Positioning System


## Examples

### Movement Functions
To move forward by 20 inches:
```
MOVE_MONITOR = START;
refreshDrive();
moveFwd();
moveBy(200, 5000); //20 inches, 5 seconds to do so
moveStop();
MOVE_MONITOR = STOP;
```
Move forward by 10 inches, then rotate 90 degrees clockwise:
```
MOVE_MONITOR = START;
refreshDrive();
moveFwd();
moveBy(100, 5000); //10 inches, 5 seconds to do so

refreshDrive();
rotate(127); 
rotateBy(900, 5000); //90 degrees, 5 seconds to do so
moveStop();
MOVE_MONITOR = STOP;
```

### Field Positioning System