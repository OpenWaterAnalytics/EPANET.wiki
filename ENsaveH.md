**Declaration:**

``` C
int ENsaveH( void ) 
```

**Description:** Transfers results of a hydraulic simulation from the binary [Hydraulics file](Hydraulics file) to the binary [Output file](Output file), where results are only reported at uniform reporting intervals.  

**Returns:** returns an [error code](Error-Codes).

**Notes:** ENsaveH is used when only a hydraulic analysis is run and results at uniform reporting intervals need to be transferred to EPANET's binary output file. Such would be the case when an output report to EPANET's report file will be written using [ENreport](ENreport).  

The reporting times can be set either in the EPANET input file (in its [[TIMES](%5BTIMES%5D)] section) or by using the [ENsettimeparam](ENsettimeparam) function.  

**See Also:** [ENreport](ENreport), [ENsettimeparam](ENsettimeparam)