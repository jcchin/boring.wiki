# BORING
 **B**_attery_ **O**_ptimization_ **R**_esearch_. **I**_ntegrated_, **N**_ovel_, **G**_radient-based_

(If nothing happens, it's working correctly)

[Install Guide](https://github.com/jcchin/boring/wiki/Install/)

[Battery Model Docs](https://github.com/jcchin/boring/wiki/Battery-Model-Docs)

[External Links/Resources](https://github.com/jcchin/boring/wiki/External-Resources)

[Battery Test Requirements](https://github.com/jcchin/boring/wiki/Battery-Test-Requirements)

[Misc](https://github.com/jcchin/boring/wiki/Misc)

# File Structure

### scad
Contains OpenSCAD files used to generate simplified solid models of each component

***

## src
The source folder contains all of the engineering code, split into the following subfolders

### model
Contains all of the models for transient battery performance

### sizing
Contains all of the calculations used for sizing the various battery pack components

* Geometry
* Mass
* Material Properties
* Thermal Properties

  * pack_design: top level group for the sizing folder
  * structure: calculates the temperature rise between cells with heat flux across the insulation thickness
  * thermal_network: constructs the equivalent thermal resistance network for a conventional heat pipe

***


### test
Contains all of the test scripts for the engineering code, auto-run by Travis-CI after commits are merged

***

### util
The utilities folder contains global helper functions

***

### XDSM
Contains all of the eXtended Design Structure Matrix [(XDSM)](https://mdolab.engin.umich.edu/wiki/xdsm-overview.html) diagrams used to visualize and perform automated code checks to ensure proper inputs/outputs of each subsystem

***
