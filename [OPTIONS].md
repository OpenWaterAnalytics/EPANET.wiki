**Purpose:** 

Defines various simulation options. 

**Formats:** 

**`UNITS`** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;CFS/GPM/MGD/IMGD/AFD/ <br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;LPS/LPM/MLD/CMH/CMD   <br>
**`HEADLOSS`** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;H-W/D-W/C-M <br>
**`HYDRAULICS`** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;USE/SAVE _filename_<br>
**`QUALITY`** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;NONE/CHEMICAL/AGE/TRACE id <br>
**`VISCOSITY`**  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;_value_ <br>
**`DIFFUSIVITY`** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;_value_ <br>
**`SPECIFIC GRAVITY`** &nbsp; &nbsp; _value_ <br>
**`TRIALS`** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _value_ <br>
**`ACCURACY`** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _value_ <br>
**`UNBALANCED`**  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; STOP/CONTINUE/CONTINUE n <br>
**`PATTERN`**  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _id_  <br>
**`DEMAND MULTIPLIER`** &nbsp; _value_ <br>
**`EMITTER EXPONENT`** &nbsp; &nbsp; _value_ <br>
**`TOLERANCE`** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;&nbsp;_value_ <br>
**`MAP`** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;_filename_        

**Definitions:**

**`UNITS`** sets the units in which flow rates are expressed where:<br>
&nbsp; &nbsp; <sub>CFS &nbsp; &nbsp; = &nbsp; &nbsp; cubic feet per second</sub> <br>
&nbsp; &nbsp; <sub>GPM &nbsp; &nbsp; = &nbsp; &nbsp; gallons per minute</sub> <br>
&nbsp; &nbsp; <sub>MGD &nbsp; &nbsp; = &nbsp; &nbsp; million gallons per day</sub> <br>
&nbsp; &nbsp; <sub>IMGD &nbsp; &nbsp;= &nbsp; &nbsp; Imperial MGD</sub> <br>
&nbsp; &nbsp; <sub>AFD &nbsp;&nbsp; &nbsp; = &nbsp; &nbsp; acre-feet per day</sub> <br>
&nbsp; &nbsp; <sub>LPS &nbsp;&nbsp; &nbsp; = &nbsp; &nbsp; liters per second</sub> <br>
&nbsp; &nbsp; <sub>LPM &nbsp;&nbsp; &nbsp; = &nbsp; &nbsp; liters per minute</sub> <br>
&nbsp; &nbsp; <sub>MLD &nbsp;&nbsp; &nbsp; = &nbsp; &nbsp; million liters per day</sub> <br>
&nbsp; &nbsp; <sub>CMH &nbsp;&nbsp; &nbsp; = &nbsp; &nbsp; cubic meters per hour</sub> <br>
&nbsp; &nbsp; <sub>CMD &nbsp;&nbsp; &nbsp; = &nbsp; &nbsp; cubic meters per day</sub> <br>

For `CFS`, `GPM`, `MGD`, `IMGD`, and `AFD` other input quantities are expressed in US Customary Units. If flow units are in liters or cubic meters then Metric Units must be used for all other input quantities as well. (See [Units of Measurement](https://github.com/OpenWaterAnalytics/EPANET/wiki/Units-of-Measurement)). The default flow units are _GPM_.

**`HEADLOSS`** selects a formula to use for computing head loss for flow through a pipe. The choices are the Hazen-Williams (`H-W`), Darcy-Weisbach (`D-W`), or Chezy-Manning (`C-M`) formulas. The default is `H-W`.

The **`HYDRAULICS`** option allows you to either `SAVE` the current hydraulics solution to a file or `USE` a previously saved hydraulics solution. This is useful when studying factors that only affect water quality behavior.

**`QUALITY`** selects the type of water quality analysis to perform. The choices are `NONE`, `CHEMICAL`, `AGE`, and `TRACE`. In place of `CHEMICAL` the actual name of the chemical can be used followed by its concentration units (e.g., CHLORINE mg/L). If `TRACE` is selected it must be followed by the ID label of the node being traced. The default selection is NONE (no water quality analysis).

**`VISCOSITY`** is the kinematic viscosity of the fluid being modeled relative to that of water at 20 deg. C (1.0 centistoke). The default value is 1.0.

**`DIFFUSIVITY`** is the molecular diffusivity of the chemical being analyzed relative to that of chlorine in water. The default value is 1.0. Diffusivity is only used when mass transfer limitations are considered in pipe wall reactions. A value of 0 will cause EPANET to ignore mass transfer limitations.

**`SPECIFIC GRAVITY`** is the ratio of the density of the fluid being modeled to that of water at 4 deg. C (unitless).

**`TRIALS`** are the maximum number of trials used to solve network hydraulics at each hydraulic time step of a simulation. The default is 40.

**`ACCURACY`** prescribes the convergence criterion that determines when a hydraulic solution has been reached. The trials end when the sum of all flow changes from the previous solution divided by the total flow in all links is less than this number. The default is 0.001.

**`UNBALANCED`** determines what happens if a hydraulic solution cannot be reached within the prescribed number of **`TRIALS`** at some hydraulic time step into the simulation. `STOP` will halt the entire analysis at that point. `CONTINUE` will continue the analysis with a warning message issued. `CONTINUE n` will continue the search for a solution for another `n` trials with the status of all links held fixed at their current settings. The simulation will be continued at this point with a message issued about whether convergence was achieved or not. The default choice is `STOP`.

**`PATTERN`** provides the ID label of a default demand pattern to be applied to all junctions where no demand pattern was specified. If no such pattern exists in the [PATTERNS] section then by default the pattern consists of a single multiplier equal to 1.0. If this option is not used, then the global default demand pattern has a label of "1".

The **`DEMAND MULTIPLIER`** is used to adjust the values of baseline demands for all junctions and all demand categories. For example, a value of 2 doubles all baseline demands, while a value of 0.5 would halve them. The default value is 1.0.

**`EMITTER EXPONENT`** specifies the power to which the pressure at a junction is raised when computing the flow issuing from an emitter. The default is 0.5.

**`MAP`** is used to supply the name of a file containing coordinates of the network's nodes so that a map of the network can be drawn. It is not used for any hydraulic or water quality computations.

**`TOLERANCE`** is the difference in water quality level below which one can say that one parcel of water is essentially the same as another. The default is 0.01 for all types of quality analyses (chemical, age (measured in hours), or source tracing (measured in percent)).

**Remarks:** 

1. All options assume their default values if not explicitly specified in this section.  
2. Items offset by slashes (/) indicate allowable choices.  

**Example:** 
```
[OPTIONS] 
UNITS       CFS 
HEADLOSS    D-W 
QUALITY     TRACE  Tank23 
UNBALANCED  CONTINUE  10    
