# API
* Installation
* Initialization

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

#### `Dorna(config_path=None)`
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


