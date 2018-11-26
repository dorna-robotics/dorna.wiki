* [Installation](#installation)
* [Initialization](#initialization)
  * [Creating a Dorna Object](#creating-a-dorna-object)
* [Connection](#connection)
  * [Listing USB Ports](#listing-usb-ports)
* [Send Command to The Robot](#send-command-to-the-robot)
  * [Play Commands](#play-commands)
  * [Pause Commands](#pause-commands)
  * [Halt Robot](#halt-robot)
* [Properties](#properties)
  * [General Status](#General-Status)
  * [Position](#Position)
  * [IO Status](#IO-Status)
  * [Commands Status](#Commands-Status)
* [Homing](#homing)
  * [Homing Status of The Joints](#Homing-Status-Of-The-Joints)
  * [Homing](#Homing)
  * [Manually Set The Joints Value](#Manually-Set-The-Joints-Value)
  * [Calibration](#Calibration)
* [Configuration](#configuration)
  * [Robot Configuration](#Get-And-Save-The-Robot-Configuration)
  * [Number of Axes](#Get-And-Set-The-Number-Of-Axes)
  * [Unit System](#Get-And-Set-The-Robot-Unit-System)
  * [Joints limit](#Joints-limit)
  * [Toolhead](#Toolhead)
  * [Default Speed](#Default-Speed)
  * [Default Jerk](#Default-Jerk)
  * [Motion Parameters](#Motion-Parameters)
* [Helper Methods](#helper-methods)
  * [Move](#move)
  * [G-code](#g-code)
  * [Output](#output)
  * [Laser](#laser)
  * [Servo](#servo)

## Installation
The latest version of the API is available on [PyPI](https://pypi.org/project/dorna/) and [GitHub](https://github.com/smhty/dorna).  

**PyPI**  
To install the package from the PyPI server, simply use the `pip` command in command line:
```bash
pip install dorna
```
or
```bash
pip install git+https://github.com/smhty/dorna.git
```
**GitHub**  
Another option is to first clone the repository from GitHub directly:
```bash
git clone https://github.com/smhty/dorna.git
```
Then just run the `setup.py` file from that directory,
```bash
python setup.py install
```

## Initialization
For interacting with the API, the first step is to create and initialize a new Dorna object. Dorna object has some default configuration, but we can initialize it with our own customized configuration file, and pass in the path to the customized configuration file during the initialization as a parameter.

### Creating A Dorna Object 
``` python
Dorna(config_path = None)
```
Create a Dorna object.

**Input**
* `config_path` _(optional) - string_: Path to the configuration file.

**Return**
* An instance of Dorna class.

**Example**
```python
from dorna import Dorna                     # import Dorna class
robot = Dorna()                             # create a Dorna object, called robot
# or
#robot = Dorna("path_to_customized_config.yaml")
```

## Connection
After initialization, we need to establish a communication link between the Dorna object and the robot. There are set of methods available for this purpose. 

### Listing USB Ports 
``` python
.port_list()
```

**Return**
* Return the name of all available USB ports in a JSON list.

**Example**
```python
robot.port_list()    # name of all USB ports
#'["COM1", "COM15"]'
```

### Updating Firmware 
``` python
.update_firmware (port_name = None , firmware_path = None)
```

Update the firmware of the robot connected to the selected port (`port_name`), with the new firmware file located at `firmware_path`.  
Note that the firmware update process can take few minutes. You can obtain the status of this process by calling the .log method in a separate thread.

**Input**
* `port_name` _(optional) - string_: Name of the USB port connected to the robot. If no USB port is passed as a parameter, then the Dorna object automatically find the first valid USB port, and update the associated robot.
* `firmware_path` _(optional) - string_: Path to the firmware binary file (.bin file). If the firmware path is not given, then the default firmware that comes with the API package will be installed.

**Return**
* JSON dictionary: `'{"status": status , "message" : message}'`
  * `status`: If the update process is successful then the `status` is 0, otherwise it is 100.
  * `message`: A string message that provides additional information about the update process.

**Example**
```python
robot.update_firmware()           # Robot is connected to COM1
#'{"status": 0, "message": "firmware updated"}'
# or
robot.update_firmware(port_name = "COM15")  # the robot is connected to COM1
#'{"status": 100, "message": "USB port stopped working, try again"}'
```

### Connecting To The Robot 
``` python
.connect(port_name = None)
```
Connect the Dorna object to the robot via USB port, and return the robot status in a JSON dictionary.  
Note that the connection process can take few seconds. During this period the robot status is "connecting". If the connection is successful, then the status changes to "connect". If the connection is not successful for any reason, then the status changes to "disconnect". 

**Input**
* `port_name` _(optional) - string_: Name of the robot USB port, in string format. If the `port_name` is not given, then the API automatically looks for the proper USB port, and connects to the first available robot.

**Return**
* Return the robot status via `.device`.

**Example**
```python
robot.connect()          # start the connection process
'{"status": "connect", "id": "xxx-yyy-zzz", "port": "COM1", "config": "xxx.yaml", "fv": 10.10}' 
```

### Disconnect From The Robot 
``` python
.disconnect()
```
Disconnect the Dorna object from the robot. 

**Return**
* Return the robot status via `.device`.

**Example**
```python
robot.disconnect()
'{"status": "disconnect", "id": "xxx-yyy-zzz", "port": "COM1", "config": "xxx.yaml", "fv": 10.10}' 
```

### Terminate The Object 
``` python
.terminate()
```
Completely terminates the Dorna object. After calling this method, the Dorna object is no longer available for any type of communication with the robot. If you need to reestablish a connection with the robot again, make sure to make a new Dorna object.  
Dorna object runs multiple threads in the background. So, It is necessary to run this method for every single Dorna object, and properly close all the background threads, before closing the program.

**Return**
* Return `None`.

**Example**
```python
robot.terminate()
```

## Sending Commands
After a successful connection, robot is ready to run and execute commands. In Dorna, we can group multiple commands together in a list, and feed them all to the robot, instead of sending them one by one. When you send commands in a list, the robot runs them one by one and sequentially. For those who are familiar with the Dorna software, each list of commands is similar to a single script with multiple lines of commands.
After submitting a list of commands to the robot, you can not do any modification to these commands, except halting the process, and stop the robot.
Each list of commands has a life cycle, and the cycle is formed from multiple states. At each moment a list of commands has one of the following states: 
Submitted: When user successfully submits a set of commands to the robot. This is when the life cycle of this set of commands starts.
Processing: After submission of the the list, the robot starts processing and performing tasks based on the commands in the list.
Completing: This is when all the tasks are over, and the Dorna object is listening to the robot for a confirmation. 
Completed: This when the completion is confirmed and all tasks are done, and the list of commands is finished.
Ended: If before completion of the list (state 4, completed) any interruption happens (connection fails, new list submission, halt,...), then the list ends abruptly.
At each moment, only one list of commands can be processed by the robot. For example, if there is list running and processing by the robot, say job_1, and we submit another list, say job_2, while job_1 is still running by the robot, we actually force job_1 to end, and begin processing job_2.
So, if you care about the current set of commands running by the robot, always check their status using .job, before submitting commands.
Here are the main methods, for submitting, reading, and stopping commands.

### Playing Commands 
``` python
.play (commands , append = True)
```
Use this method to submit a set of commands. If the submission is successful then it will return a JSON dictionary via .job. Otherwise, it will return a JSON dictionary with "id" = null.

**Input**
* nput has two main parameters, job and fulfill:

fulfill (optional) -- binary: It means whether we want the commands to stop proceeding if there is any error during processing the commands, or just ignore and skip any error. The parameter can be either True or False. True means ignore all the errors and force to fulfill and finish the set of commands. False, means run the commands until you get to the first command with an error (nonzero status).

commands -- list, JSON list, dictionary, JSON dictionary: This is the main parameter and  holds all the commands. Notice that a valid command is just a dictionary with two keys, and the following format: cmd = {"command": command, "prm": prm}. Here, command holds the name of a command, and prm is the parameters for that specific command.

The commands input has one of the following formats:

List [cmd_0,cmd_1,...]: Each element of the list is a valid command. 

JSON list '[cmd_0,cmd_1,...]'

Dictionary {"command": command, "prm": prm}: If there is only one command for submission, then we can send that command directly, without putting it in a list.

JSON dictionary '{"command": command, "prm": prm}': Similar to the previous bullet but in JSON format.

**Return**
* Return the the current job in a JSON format via .job.

**Example**
```python
robot.connect()          # start the connection process
'{"status": "connect", "id": "xxx-yyy-zzz", "port": "COM1", "config": "xxx.yaml", "fv": 10.10}' 
```

### Halt 
``` python
.halt()
```
End the current job and stop all the motions​.
It is good to mention that, halt is a job itself. So, it will return a current job (halt) status via .job. Also, when you submit a new job, it will automatically halt the current running job (if there is any). So, there is no need for sending additional halt, before submitting a new job.

**Return**
* Return the the current job in a JSON format via .job.

**Example**
```python
robot.halt()     # halt all the motions
'{"id": 19, "fulfill": true, "status": "processing", "commands": [{"command": "halt", "command_id": 0, "job_id": 19, "status": null, "message": null}]}'
```

## Property

## Homing

## Configuration

### Get And Save The Robot Configuration
``` python
.config()
.save_config()
```

### Get And Set The Number Of Axes 
``` python
.axis()
.set_axis()
```
### Get And Set The Robot Unit System 
``` python
.unit()
.set_unit()
```
### Get And Set The Robot Joint limits 
``` python
.limit()
.set_limit()
```
### Calibrate The Robot 
``` python
.calibrate()
```
### Get And Set The Toolhead 
``` python
.toolhead()
.set_toolhead()
```
### Get And Set The Default Speed 
``` python
.default_speed()
.set_default_speed()
```
### Get And Set The Default Jerk
``` python
.default_jerk()
.set_default_jerk()
```
### Get And Set The Motion Parameters
``` python
.motion()
.set_motion()
```
## Helper Methods

### Move 
``` python
.move(prm, append = True)
```
This method is basically equivalent to `.play({"command": "move", "prm": prm}, append)`.
The only difference is that the `prm` parameter can also be given in a JSON object format.

**Example**
```python
???
```

### G-code 
``` python
.gcode(prm, append = True)
```
This method is basically equivalent to `.play({"command": "gcode", "prm": prm}, append)`.
The only difference is that the `prm` parameter can also be given in a JSON object format.

**Example**
```python
???
```

### Output 
``` python
.output(prm, append = True)
```
This method is basically equivalent to `.play({"command": "output", "prm": prm}, append)`.
The only difference is that the `prm` parameter can also be given in a JSON object format.

**Example**
```python
???
```

### Laser 
``` python
.laser(prm, append = True)
```
This method is basically equivalent to `.play({"command": "laser", "prm": prm}, append)`.
The only difference is that the `prm` parameter can also be given in a JSON object format.

**Example**
```python
???
```

### Servo 
``` python
.servo(prm, append = True)
```
This method is basically equivalent to `.play({"command": "servo", "prm": prm}, append)`.
The only difference is that the `prm` parameter can also be given in a JSON object format.

**Example**
```python
???
```