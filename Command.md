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
This command moves the robot to a specific point in space. During a move command, the robot moves from an initial point (start point), to another point (end point).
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
  * If the speed is not given, then the robot always follows the previous speed, unless the current `"path"` parameter is different than the previous one. In this case the robot pick the default speed. In this case if the "`path`" is "`joint`" then the robot select default joint speed,  and if the "`path`" is "`line`" then the robot select default xyz speed.



