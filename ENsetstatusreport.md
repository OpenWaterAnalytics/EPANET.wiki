**Declaration:**

``` C
int ENsetstatusreport( int statuslevel ) 
```

**Description:** Sets the level of hydraulic status reporting.  

**Arguments:**
  
* _statuslevel_: level of status reporting (see below). 

**Returns:** returns an [error code](Error-Codes).

**Notes:** Status reporting writes changes in the hydraulics status of network elements to the [Report file](Report file) as a hydraulic simulation unfolds. There are three levels of reporting:  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 - no status reporting  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 - normal reporting  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 - full status reporting  

The full status report contains information on the convergence of each trial of the solution to the system hydraulic equations at each time step of a simulation. It is useful mainly for debugging purposes.  

If many hydraulic analyses will be run in the application it is recommended that status reporting be turned off (_statuslevel_ = 0).  