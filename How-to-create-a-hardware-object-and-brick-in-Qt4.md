This tutorial describes how to create a simple hardware objects and brick in Qt4 version.
During the tutorial you will create a configuration xml for a hardware object, write a simple hardware object and add a brick to the graphical user interface.
To start the tutorial a running mxcube version with Qt4 graphics needs to be installed.

# 1. Create configuration xml file

## 1.1. Create a new xml file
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