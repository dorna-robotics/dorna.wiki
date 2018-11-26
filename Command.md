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

Next we describe the valid commands and the parameter associated to each command. 

## Command
### Move
