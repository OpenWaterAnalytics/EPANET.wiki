**Declaration:** 

``` C
int ENreport( void ) 
```
 
**Description:** Writes a formatted text report on simulation results to the [Report file](https://github.com/OpenWaterAnalytics/EPANET/wiki/Report-File).  
 
**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Either a full hydraulic analysis or full hydraulic and water quality analysis must have been run, with results saved to file, before ENreport is called. In the former case, [ENsaveH](ENsaveH) must also be called first to transfer results from the [Hydraulics file](Hydraulics file) to the [Output file](Output file).  

The format of the report is controlled by commands placed in the [[REPORT](%5BREPORT%5D)] section of the EPANET [input file](input file) or by similar commands issued with the [ENsetreport](ENsetreport) function.  
