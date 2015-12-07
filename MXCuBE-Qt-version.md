MXCuBE is organized as a subset of several git submodules that are necessary to run MXCuBE. 
In this page a sequence how to get software code, install dependencies and execute software is described.

MXCuBE has been tested with:
* Linux: Ubuntu 10, 12, 14 (with gnome and kde) and Centos
* Macos.

### Getting code from git

To get MXCuBE code execute:

```git
git clone https://github.com/mxcube/mxcube.git mxcube-2
cd mxcube-2
git checkout <latest_tag>
git submodule init
git submodule update
```

MXCuBE is organized in three submodules:

1. [BlissFramework] (https://github.com/mxcube/BlissFramework.git) store gui framework
2. [HardwareRepository] (https://github.com/mxcube/HardwareRepository.git)
3. [HardwareObjects] (https://github.com/mxcube/HardwareObjects.git) stores general and site specific hardware objects.

### Python dependencies

* Python (>= 2.6)
* [Qt4] (http://doc.qt.io/qt-4.8/) and [PyQt] (https://riverbankcomputing.com/software/pyqt/intro) 
* [louie (pydispatcher)](https://pypi.python.org/pypi/Louie/1.1)
* [gevent >= 1.0RC2](https://github.com/downloads/surfly/gevent/gevent-1.0rc2.tar.gz)
* [PyChooch](http://github.com/mxcube/pychooch)
* [PyMca](http://sourceforge.net/projects/pymca/)
* [jsonpickle](https://pypi.python.org/pypi/jsonpickle/0.7.0)
* [scipy stack] (http://www.scipy.org/install.html)

Ubuntu/Debian:

```
sudo apt-get install python-qt4, python-gevent, python-louie, python-jsonpickle, python-numpy, python-scipy, python-matplotlib, python-suds, pymca 
```
### Running code

Use mxcube script located in bin directory to launch MXCuBE. Command line arguments are passed before qt version argument (-qt3 or -qt4):
```
Usage: mxcube <GUI definition file> [options] [-qt3 or -qt4]

Options:
  -h, --help            show this help message and exit
  --logFile=FILE        Log file
  --logLevel=LOGLEVEL   Log level
  --bricksDirs=dir1:dir2...dirN
                        Additional directories for bricks search path (you can
                        also use the CUSTOM_BRICKS_PATH environment variable)
  --hardwareRepository=HOST:PORT
                        Hardware Repository Server host:port (default to
                        localhost:hwr) (you can also use
                        HARDWARE_REPOSITORY_SERVER the environment variable)
  --hardwareObjectsDirs=dir1:dir2...dirN
                        Additional directories for Hardware Objects search
                        path (you can also use the
                        CUSTOM_HARDWARE_OBJECTS_PATH environment variable)
  -d                    start GUI in Design mode
  -m                    maximize main window
  --no-border           does not show borders on main window
```

run_mxcube.csh script located in bin directory can be adjusted. For example to run MXCuBE with default parameters edit script:
```
PATH_TO_MXCUBE/bin/mxcube --hardwareRepository=PATH_TO_MXCUBE/ExampleFiles/HardwareObjects.xml -qt4
```
In this case MXCuBE will start in Qt4 mode with GUI definition file Qt4_example_mxcube.gui.
It is possible to adjust script by defining gui configuration file, additional directories for bricks and hardware objects. For example:
```
PATH_TO_MXCUBE/bin/mxcube PATH_TO_GUI_FILE --hardwareRepository=PATH_TO_XML_FILES  --hardwareObjectsDirs=PATHs_TO_ADDITIONAL_HARDWARE_OBJECTS --bricksDirs=PATHS_TO_ADDITIONAL_BRICKS -qt4
```

Example xml files are available [here] (https://github.com/mxcube/mxcube/tree/master/ExampleFiles/HardwareObjects.xml)

### GUI builder
GUI builder is used to define GUI layout. It is possible to add, edit or remove bricks, change brick parameters, edit signals and slots between bricks.
To launch gui builder add -d before -qt4 argument. For example:
```
PATH_TO_MXCUBE/bin/mxcube --hardwareRepository=PATH_TO_MXCUBE/ExampleFiles/HardwareObjects.xml -d -qt4
```
More about gui builder you can find here: