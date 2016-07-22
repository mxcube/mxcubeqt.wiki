# 2016.07.22

## Bug fixes:
* Added lost feature to define names of sample changers in the Qt4_TreeBrick
* Fixed osc_range and num_images limits if plate mode used
* Fixed slow generation of a heat map for large grids.

## Features:
* More generic Qt4_MachineInfoBrick
* Added button to set oscillation range for mesh based on osc_range limit. Button appears in advanced_task next to osc_range if a grid is selected

# 2016.07.18.

## Features
* Splited property table in two tables. Second one displays properties starting with "hwobj_". It is used to indicate properties used to link hardware objects to the brick.
* propertyBag -> property_bag and other pylint guidlines.