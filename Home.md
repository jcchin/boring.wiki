# BORING 🔋 
 **B**_attery_ **O**_ptimization_ **R**_esearch_. **I**_ntegrated_, **N**_ovel_, **G**_radient-based_

(If nothing happens, it's working correctly)

[🛠️  Install Guide](https://github.com/jcchin/boring/wiki/Install/)

[📚  Battery Model Docs](https://github.com/jcchin/boring/wiki/Battery-Model-Docs)

[🔗  External Links/Resources](https://github.com/jcchin/boring/wiki/External-Resources)

[🔥  Battery Test Requirements](https://github.com/jcchin/boring/wiki/Battery-Test-Requirements)

[🖇️  Misc](https://github.com/jcchin/boring/wiki/Misc)

# File Structure

###  :file_folder: fenics
Contains code for high-fidelity FEM for simulating the baseline solid block battery configuration

***

### :file_folder: input
Contains top level input values that override default values (to avoid assumptions scattered throughout the codebase)

***

### :file_folder: metamodel
Contains a surrogate model for a solid unibody battery COMSOL design sweeps as a baseline performance comparison

***

### :file_folder: output
CSV files created as output after model execution

***

### :file_folder: scad
Contains OpenSCAD files used to generate simplified solid models of each component

***

## :file_folder: src
The source folder contains all of the engineering code, split into the following subfolders

***
### :file_folder: model
Contains all of the models for transient battery performance

***
### :file_folder: sizing
Contains all of the calculations used for sizing the various battery pack components

* 📁  geometry - Calculates heat pipe geometry
* 📁  mass - Used to calculate heat pipe weight
* 📁  material properties - Contains all PCM and Cp calculations
* 📁  thermal resistance - Contains all resistance calculations

  * `heatpipe_transient`: Defines the transient run conditions/parameters
  * `heatpipe_run`: Defines the top-level ordinary differential equation (ODE) class. (defines the physics of the problem)
  * `thermal_network`: constructs the equivalent thermal resistance network for a conventional heat pipe

  * `pcm_transient`: A copy of `heatpipe_transient` with the addition of phase change material (PCM)
  * `pcm_run`: A copy of `heatpipe_run` with the addition of phase change material (PCM)

  * `pack_design`: top level group for the sizing folder
  * `structure`: calculates the temperature rise between cells with heat flux across the insulation thickness

***


### :file_folder: test
Contains all of the test scripts for the engineering code, auto-run by Travis-CI after commits are merged

***

### :file_folder: util
The utilities folder contains global helper functions

***

### :file_folder: XDSM
Contains all of the eXtended Design Structure Matrix [(XDSM)](https://mdolab.engin.umich.edu/wiki/xdsm-overview.html) diagrams used to visualize and perform automated code checks to ensure proper inputs/outputs of each subsystem

***
