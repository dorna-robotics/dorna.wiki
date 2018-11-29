* [Introduction](#introduction)
* [Command](#command)
  * [Move](#move)
  * [Wait for Input](#wait-for-input)
  * [Output](#output)
  * [Laser](#laser)
  * [Servo](#servo)

## Introduction
In this section we describe the list of valid commands available for Dorna. 
Each command is a [JSON object](#https://www.json.org/) with pairs of key and value. The two main keys for each command  are `"commands"` and `"prm"`, (`{"command": _command, "prm": _prm}`):
* `"command"`: The value associated to this key holds the name of the command.
* `"prm"`: The value assigned to this key holds the parameters for that specific command.

| Command name  | Description |
| --- | --- |
| [`move`](#move)| Move the robot |
| [`wait_for_input`](#wait-for-input)| Move the robot |
| [`output`](#output)| Control the outputs |
| [`laser`](#laser)| Switch the laser on and off |
| [`servo`](#laser)| Control the servo motor |

Next we describe the valid commands and the parameter associated to each command. 

## Command
### Move
```json
{"command": "move", "prm": }
```
This command moves the robot to the given point in space. During a move command, the robot moves from an initial point (start point), to the end point. The end point positions can be given either in the joint coordinate system or the Cartesian coordinate system format. For better understanding, fix the coordinate system (joint or Cartesian), and assume that the start position is (a0, a1, a2, a3, a4) (similar calculation applies to the 6-axis robot), and the end position is (b0, b1, b2, b3, b4).

move command has multiple keys in the parameter.

**Parameter**

| Key  | Value | Note |
| --- | --- | --- |
| `"path"`| `"joint"` or `"line"` | Required |
| `"movement"`| `0` = absolute or `1` = relative | Required |
| `"speed"`| `speed_value` | Optional |
| `"jerk"`| `jerk_array`| Optional |
| Position of the end point | Specify the position of the end point, and this can be done in various formats | Required |

* `"path"` _(required) - string_: The two possible values for this key are `"joint"` or `"line"`:
  * `"joint"`: The robot moves the joints simultaneously and uniformly to get to the end point.
  * `"line"`: The motion is a linear path in the Cartesian space. This means that the tip of the toolhead follows a straight line to travel from the start point to the end point.  

* `"movement"` _(required) - number_: The two possible values for this key are `0` or `1`:
  * `0`: The position of the end point is given in absolute coordinate.
  * `1`: The position of the end point is given in relative to the start point.

* `"speed"` _(optional) - positive number_: Sets the speed for the move command. There also few points about the speed:
  * If the `"path"` parameter  is `"joint"` then the speed unit is deg/min.
  * If the `"path"` parameter is `"line"`, then the speed unit is the robot length unit per minutes. (mm/min or inch/min depending on the robot length unit system).
  * If the speed is not given, then the robot always follows the previous speed, unless the current `"path"` parameter is different than the previous one. In this case the robot pick the default speed according to: If the "`path`" is "`joint`" then the robot selects the default joint speed,  and if the "`path`" is "`line`" then the robot selects the default xyz speed.

* `"jerk"` _(optional) - array of positive numbers and size 5 or 6_: Sets the maximum jerk value for the axes during the move. Jerk is settable independently for each axis to support different dynamics per axis. Few points about the jerk:
  * Notice that the jerk is in unit/min^3, so the numbers tend to be quite large - typically in the many millions or even billions of mm/min^3. So all entries are considered to be in millions. e.g. a value of 500 is actually 500,000,000 mm/min^3.  
  * If the `"path"` parameter is equal to `"line"`, then the jerk vector sets the jerk for the axes `x`, `y`, `z`, `a`, and `b` (and `c` if there are 6 axis), in the Cartesian coordinate system. Moreover, the jerk unit for `x`, `y` and `z` is the robot length unit/min^3 ( inch/min^3 or mm/min^3, depending on the length unit), and  deg/min^3 for `a`, and `b`.
  * If the "path" parameter is equal to `"joint"`, then we are setting the jerk for axis `j0`, `j1`, `j2`, `j3`, and `j4` (and `j5` if there are 6 axis), and the jerk unit is deg/min^3.
  * Similar to the speed, if the jerk is not given, then the robot always follows the previous jerk, unless the current `"path"` parameter is different than the previous one. In this case the robot picks the default jerk according to: If the "`path`" is "`joint`" then the robot selects the default joint jerk, and if the "`path`" is "`line`" then the robot selects the default xyz jerk.

* The positions can be given either in the joint coordinate system or the Cartesian coordinate system For better understanding, assume that the starting position is (a0, a1, a2, a3, a4) (we can do similar calculation for 6-axis), and the end position is (b0, b1, b2, b3, b4), and the position parameter is (c0, c1, c2, c3, c4).  
If the `"movement"` parameter is 0 (absolute), then the robot moves until it reaches the end position (b0, b1, b2, b3, b4). If the `"movement"` parameter is 1 (relative position), then the final position is (b0, b1, b2, b3, b4) = (a0+c0, a1+c1, a2+c2, a3+c3, a4+c4). Also If any of the position parameters c0, c1, c2, c3, or c4 is missing, then the robot will not move in that direction. To set the (c0, c1, c2, c3, c4) we can use one of the following formats:

If (c0, c1, c2, c3, c4) is in the joint coordinate system, then we can simply identify each coordinate with its key. "j0": c0, "j1": c1, "j2": c2, "j3": c3, "j4": c4. Notice that if any of the axes is missing, then the robot will not move in that direction.

If (c0, c1, c2, c3, c4) is in the joint coordinate system, then we can simply use the key "joint" to set the position, "joint": [c0, c1, c2, c3, c4]. Notice that if any of the axes is equal to null, then the robot will not move in that direction.

If (c0, c1, c2, c3, c4) is in the Cartesian coordinate system, then we can simply identify each coordinate with its key. "x": c0, "y": c1, "z": c2, "a": c3, "b": c4. Notice that if any of the axes is missing, then the robot will not move in that direction.

If (c0, c1, c2, c3, c4) is in the Cartesian coordinate system, then we can simply use the key "xyz" to set the position, "xyz": [c0, c1, c2, c3, c4]. Notice that if any of the axes is equal to null, then the robot will not move in that direction.

<p align="center"> 
<img src="https://docs.google.com/drawings/d/1vrCMfk-zX7SygSARPqzgH7qcNtRoIuyjFLNgaboEadk/export/png">
</p>
<p align="center">Move joint concept.<p align="center">

<figure>
  <img src="https://docs.google.com/drawings/d/11ih48sBvTRD3hdJDLuXl_-yj6qfG5k4oFDNXhxdKU20/export/png" alt="Trulli" style="width:100%">
<br>
  <figcaption>Fig.1 - Trulli, Puglia, Italy.</figcaption>
</figure>

