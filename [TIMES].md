**Purpose:** 

Defines various time step parameters used in the simulation. 

**Formats:** 

**`DURATION`** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _value (units)_<br>
**`HYDRAULIC TIMESTEP`** &nbsp; _value (units)_ <br>
**`QUALITY TIMESTEP`** &nbsp; &nbsp; &nbsp;_value (units)_ <br>
**`RULE TIMESTEP`** &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp;_value (units)_ <br>
**`PATTERN TIMESTEP`** &nbsp; &nbsp;&nbsp; _value (units)_ <br>
**`PATTERN START`** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _value (units)_ <br> 
**`REPORT TIMESTEP`** &nbsp; &nbsp; &nbsp; _value (units)_ <br>
**`REPORT START`** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _value (units)_ <br>
**`START CLOCKTIME`** &nbsp; &nbsp; &nbsp; _value (AM/PM)_ <br>
**`STATISTIC`** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; _NONE/AVERAGED/MINIMUM/MAXIMUM/RANGE_ <br>

**Definitions:**

**`DURATION`** is the duration of the simulation. Use 0 to run a single period snapshot analysis. The default is 0. <br>

**`HYDRAULIC TIMESTEP`** determines how often a new hydraulic state of the network is computed. If greater than either the PATTERN or REPORT time step it will be automatically reduced. The default is 1 hour. <br>

**`QUALITY TIMESTEP`** is the time step used to track changes in water quality throughout the network. The default is 1/10 of the hydraulic time step. <br>

**`RULE TIMESTEP`** is the time step used to check for changes in system status due to activation of rule-based controls between hydraulic time steps. The default is 1/10 of the hydraulic time step.<br>

**`PATTERN TIMESTEP`** is the interval between time periods in all time patterns. The default is 1 hour.<br>

**`PATTERN START`** is the time offset at which all patterns will start. For example, a value of 6 hours would start the simulation with each pattern in the time period that corresponds to hour 6. The default is 0.<br>

**`REPORT TIMESTEP`** sets the time interval between which output results are reported. The default is 1 hour.<br>

**`REPORT START`** is the length of time into the simulation at which output results begin to be reported. The default is 0. <br>

**`START CLOCKTIME`** is the time of day (e.g., 3:00 PM) at which the simulation begins. The default is 12:00 AM midnight. <br>

**`STATISTIC`** determines what kind of statistical post-processing should be done on the time series of simulation results generated. _AVERAGED_ reports a set of time-averaged results, _MINIMUM_ reports only the minimum  values, _MAXIMUM_ the maximum values, and _RANGE_ reports the difference between the minimum and maximum values. _NONE_ reports the full time series for all quantities for all nodes and links and is the default.

**Remarks:** 

1. Units can be _SECONDS (SEC)_, _MINUTES (MIN)_, _HOURS_, or _DAYS_. The default is hours.  
2. If no units are supplied, then time values can be expressed in either decimal hours or in hours:minutes notation.  
3. All entries in the [TIMES] section are optional. Items offset by slashes (/) indicate allowable choices.  

**Example:** 
```
[TIMES]       
DURATION   240 HOURS    
QUALITY TIMESTEP   3 MIN    
QUALITY TIMESTEP   0:03    
REPORT START   120    
START CLOCKTIME   6:00 AM   