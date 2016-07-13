This tutorial describes how to create a simple hardware objects and brick in Qt4 version.
During the tutorial you will create a configuration xml for a hardware object, write a simple hardware object and add a brick to the graphical user interface.
To start the tutorial a running mxcube version with Qt4 graphics needs to be installed.

# 1. Create configuration xml file

Location of configuration files is passed with keyword argument. `--hardwareRepository=`
By default configuration files are located in the `ExampleFiles/HardwareObjects.xml` directory. 

```bash
vi test-config.xml
```

```xml
<object class="TestHardwareObject">
  <property_one>0</property_one>
</object>
```

Xml describes object with a class name `TestHardwareObject` and one property with name `property_one`.

# 2. Create hardware object
Hardware objects are located in the HardwareObjects directory. The name of the file and the class name of the hardware object have to mach with the object name in xml.

```bash
vi TestHardwareObject.py
```

```python
from HardwareRepository.BaseHardwareObjects import HardwareObject

class TestHardwareObject(HardwareObject)

    def __init__(self, name):
        HardwareObject.__init__(self, name)

        self.property_one = None

    def init(self):
        self.propery_one = self.getProperty("propery_one")

    def get_property_one(self):
        return self.propery_one
```

In the `__init__` method all attributes should be listed and in `init` initialized.

# 3. Create brick

Bricks are located in the Bricks directory. 

```bash
vi TestBrick.py
```

```python
from PyQt4 import QtGui
from PyQt4 import QtCore

from BlissFramework.Qt4_BaseComponents import BlissWidget

__category__ = "General"

class Qt4_ExampleBrick(BlissWidget):

    def __init__(self):
        BlissWidget.__init__(self)

        # Hardware objects ----------------------------------------------------
        self.test_hwobj = None

        # Internal variables --------------------------------------------------

        # Properties ----------------------------------------------------------
        self.addProperty('mnemonic', 'string', '')

        # Signals ------------------------------------------------------------

        # Slots ---------------------------------------------------------------

        # Graphic elements ----------------------------------------------------
        self.test_ledit = QtGui.QLineEdit("", self)

        # Layout --------------------------------------------------------------
        _main_vlayout = QtGui.QVBoxLayout(self)
        _main_vlayout.addWidget(self.test_ledit)
        _main_vlayout.setSpacing(2)
        _main_vlayout.setContentsMargins(2, 2, 2, 2)

        # SizePolicies --------------------------------------------------------

        # Qt signal/slot connections ------------------------------------------

        # Other ---------------------------------------------------------------

    def propertyChanged(self, property_name, old_values, new_value):
        if property_name == "mnemonic":
            self.test_hwobj = self.getHardwareObject(new_value)
            self.test_ledit.setText(str(self.test_hwobj.get_property_one()))
```

# 4. Add created brick to the gui

Start mxcube in designer mode (keyword argument-d) and find the new brick in the list of bricks.
Add brick to the necessary location.
Link hardware object with the brick.
