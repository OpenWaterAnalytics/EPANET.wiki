**Declaration:** 

``` C
int ENopen( char* f1, char* f2, char* f3)
```
 
**Description:**  Opens the Toolkit to analyze a particular distribution system.  

**Arguments:**
 * _f1:_ name of an EPANET <u>[Input file](Input file)</u>
 * _f2:_ name of an output <u>[Report file](Report file)</u>
 * _f3:_ name of an optional binary <u>[Output file](Output file)</u>
 
**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:**
If there is no need to save EPANET's binary Output file then _f3_ can be an empty string ("").

ENopen must be called before any of the other toolkit functions (except [ENepanet](ENepanet)) are used.  
  
**See Also:** [ENclose](ENclose)  
 
