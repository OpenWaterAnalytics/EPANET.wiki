**Declaration:** 

``` C
int ENgetpatternlen( int index, int* len ) 
```
 
**Description:** Retrieves the number of time periods in a specific time pattern.  

**Arguments:**
 * _index:_ &nbsp;pattern index 
 * _len:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;number of time periods in the pattern 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Pattern indexes are consecutive integers starting from 1.  
  
**See Also:** [ENgetpatternindex](ENgetpatternindex)  