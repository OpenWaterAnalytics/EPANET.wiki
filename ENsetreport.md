**Declaration:** 

``` C
int ENsetreport( char* command ) 
```
 
**Description:** Issues a report formatting command. Formatting commands are the same as used in the [[REPORT](%5BREPORT%5D)] section of the EPANET [Input file](Input file).  
 
**Arguments:**
  
* _command_: text of a report formatting command. 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Call [ENresetreport](ENresetreport) to clear any previous report formatting commands that either appeared in the Input file or were issued with calls to ENsetreport or [ENsetstatusreport](ENsetstatusreport).  
 
Formatted results of a simulation can be written to the [Report file](Report file) using the [ENreport](ENreport) function.  
 
**See Also:** [ENreport](ENreport), [ENresetreport](ENresetreport), [ENsetstatusreport](ENsetstatusreport)
 
