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
| [`move`](#move)| Move the robot from one point to another point |
| [`wait_for_input`](#wait-for-input)| Move the robot |
| [`output`](#output)| Control the outputs |
| [`laser`](#laser)| Switch the laser on and off |
| [`servo`](#laser)| Control the servo motor |

The list of valid commands are:
 * [`move`](#move)
 * [`wait_for_input`](#wait-for-input)
 * [`output`](#output)
 * [`laser`](#laser)
 * [`servo`](#servo)

Next we describe the valid commands and the parameter associated to each command. 

## Command
### Move
```json
{"command": "move", "prm": }
```
This command moves the robot to a specific point in space. During a move command, the robot moves from an initial point (start point), to another point (end point).
move command has multiple keys in the parameter.

