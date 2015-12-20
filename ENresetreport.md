**Declaration:** 

``` C
int ENresetreport( void ) 
```
 
**Description:** Clears any report formatting commands that either appeared in the [[REPORT](%5BREPORT%5D)] section of the EPANET Input file or were issued with the [ENsetreport](ENsetreport) function.  
 
**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** After calling this function the default reporting options are in effect. 

These are:  
 * No status report  
 * No energy report  
 * No nodes reported on  
 * No links reported on  
 * Node variables reported to 2 decimal places  
 * Link variables reported to 2 decimal places (3 for friction factor)  
 * Node variables reported are elevation, head, pressure, and quality  
 * Link variables reported are flow, velocity, and head loss  
 
**See Also:** [ENreport](ENreport), [ENsetreport](ENsetreport), [ENsetstatusreport](ENsetstatusreport) 


