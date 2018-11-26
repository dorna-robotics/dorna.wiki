* [Introduction](#introduction)
* [Format](#format)
* [Option](#option)
  * [Axis](#axis)
  * [Unit](#unit)
  * [Limit](#limit)
  * [Calibrate](#calibrate)
  * [Default Speed](#default-speed)
  * [Default Jerk](#default-jerk)
  * [Motion](#motion)

## Introduction
Some of the useful variables, that describe the robot characteristics, are stored in the config directory. Each option is documented, so feel free to look through the files and get familiar with the options available to you.

## Format
The configuration file is formatted in [YAML](https://en.wikipedia.org/wiki/YAML). YAML is a human-readable language and can be used in many applications where data is being stored.   
The configuration file is called `config.yaml`, and it is located in the main directory of the API.

## Option 

### Axis
This key holds the options for the axes of the robot. The available keys are:
* `number`: Dorna is a 5-axis robotic arm, and by default the number of axes is set to 5. If you are using the sixth axis, then you can change the `number` key from 5 to 6. Notice that the only valid values for the `number` key is 5 or 6.  

| Key  | Value | Description |
| --- | --- | --- |
| number  | 5 or 6 | Number of axes in the robot |

### Unit
In this section we keep the robot unit system. By setting the unit system, every quantity with that dimension will be interpreted in the associated unit system, unless otherwise specified. For example if the length unit system is set to mm, then every quantity with the distance dimension will be interpreted in mm.  
The available keys are:
* `length`: The two valid length unit systems for the robot are `"mm"` and `"inch"`.

| Key  | Value | Description |
| --- | --- | --- |
| length  | "mm" or "inch" | Unit length system  |

### Limit
Set the rotary limit for the three joints, `j0`, `j1` and `j2`. If a joint has a rotary limit `[a , b]`, then that joint can not go above `b` degree, and below `a` degree. So, setting the limits is very helpful way to make sure that robot will not crash into itself.
* `j0` : The value is given in an array (list) of size 2, `[j0_lower_limit, j0_upper_limit]`. The first value is the lower limit, and the second value is the upper limit for the associated joint.
* `j1` : The value is given in an array (list) of size 2, `[j1_lower_limit, j1_upper_limit]`. The first value is the lower limit, and the second value is the upper limit for the associated joint.
* `j2` : The value is given in an array (list) of size 2, `[j2_lower_limit, j2_upper_limit]`. The first value is the lower limit, and the second value is the upper limit for the associated joint.

| Key  | Value | Description |
| --- | --- | --- |
| `j0` | `[j0_lower_limit, j0_upper_limit]` | `-175 deg< j0_lower_limit < j0_upper_limit < 175 deg`  |
| `j1` | `[j1_lower_limit, j1_upper_limit]` | `-175 deg< j1_lower_limit < j1_upper_limit < 175 deg`  |
| `j2` | `[j2_lower_limit, j2_upper_limit]` | `-175 deg< j2_lower_limit < j2_upper_limit < 175 deg`  |

### Calibrate
This part holds the calibration values for the joints `j0`, `j1`, `j2`, `j3` and `j4`. By setting the calibration value we make sure that the robot always display the true values. 
The available keys are:
* `j0`: The calibration key for `j0` in degree.
* `j0`: The calibration key for `j0` in degree.
* `j0`: The calibration key for `j0` in degree.
* `j0`: The calibration key for `j0` in degree.

| Key  | Value | Description |
| --- | --- | --- |
| length  | "mm" or "inch" | Unit length system  |