* [Installation](#installation)
* [Initialization](#initialization)
  * [Creating A Dorna Object](#creating-a-dorna-object)
* [Connection](#connection)
  * [Listing USB Ports](#listing-usb-ports)
## Installation
The latest version of the API is available on PYPI and GitHub. Install with pip:
```bash
pip install dorna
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

Update the firmware of the robot connected to the selected port (port_name), with the new firmware file located at firmware_path.  
Note that the firmware update process can take few minutes. You can obtain the status of this process by calling the .log method in a separate thread.

**Input**
* port_name (optional) -- string: Name of the robot USB port. If no USB port is passed as a parameter, then the Dorna object automatically find the proper USB port.
*firmware_path (optional) -- string: Path to the firmware binary file (.bin file). If the firmware path is not passed, then the default firmware that comes with the API package will be installed.

**Return**
* JSON dictionary: '{"status": status, "message": message}' 
  * status: If the update process is successful then the status is 0, otherwise it is 100.
  * message: A string message that gives extra more description of the result.  

**Example**
```python
robot.update_firmware()           # Robot is connected to COM1
#'{"status": 0, "message": "firmware updated"}'
# or
robot.update_firmware(port_name = "COM15")  # the robot is connected to COM1
#'{"status": 100, "message": "USB port stopped working, try again"}'
```





