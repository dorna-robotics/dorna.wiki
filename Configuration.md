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
The configuration file of the API is called `config.yaml`, and it is located in the main directory of the API. Here is a sample `config.yaml` file,
```yaml
# =================================================================
# axis
# =================================================================
axis: 
  # number of axes: 5 or 6
  number: 5

# =================================================================
# unit
# =================================================================
unit: 
  # inch or mm
  length: "inch"

# =================================================================
# limit
# =================================================================
# all values are in deg
limit:
  # j0: [j0 minimum, j0 maximum]
  j0: [-175.0, 175.0]
  # j1: [j1 minimum, j1 maximum]
  j1: [-175.0, 160.0]
  # j2: [j2 minimum, j2 maximum]
  j2: [-130.0, 130.0]

# =================================================================
# Calibration
# =================================================================
calibrate:
  j0: 0
  j1: 145
  j2: -90
  j3: 0
  j4: 0

# =================================================================
# Toolhead
# =================================================================
toolhead:
  # length of the toolhead is based on the unit
  x: 1.74

# =================================================================
# speed
# =================================================================
default_speed:
  xyz: 100
  joint: 1000

# =================================================================
# jerk
# =================================================================
default_jerk:
  xyz: [50 , 50, 50, 300, 300, 300]
  joint: [300, 300, 300, 300, 300, 300] 

# =================================================================
# Motion 
# =================================================================
motion:

  # Junction Integration Time
  # jt:0.01 Lower limit - probably will fail
  # jt:0.75 Good value for slower machines
  # jt:1.00 Nominal value
  # jt:1.20 Good value for fast machines
  # jt:5.00 Upper limit. Absolutely will fail 
  jt: 1

  # Path control mode
  # gpa: 0 Exact path mode, gpa:1 Exact stop mode, gpa:2 Continuous mode
  gpa: 2
  
  #Chordal tolerance in mm
  ct: 0.01   
```


## Option 

### Axis
This key holds the options for the axes of the robot. The available keys are:
* `number`: Dorna is a 5-axis robotic arm, and by default the number of axes is set to 5. If you are using the sixth axis, then you can change the `number` key from 5 to 6. Notice that the only valid values for the `number` key is 5 or 6.  

| Key  | Value | Description |
| --- | --- | --- |
| number  | 5 or 6 | Number of axes in the robot |

### Unit
In this section we define the robot unit system. By setting the unit, The available keys are:
* `length`: The two valid length unit systems for the robot are `"mm"` and `"inch"`.

| Key  | Value | Description |
| --- | --- | --- |
| length  | "mm" or "inch" | Unit length system  |