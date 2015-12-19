**Declaration:** 

``` C
int ENgetpatternvalue( int index, int period, float* value ) 
```
 
**Description:** Retrieves the multiplier factor for a specific time period in a time pattern.

**Arguments:**
 * _index:_ &nbsp;&nbsp;&nbsp; time pattern index 
 * _period:_ &nbsp;&nbsp; period within time pattern 
 * _value:_  &nbsp;&nbsp;&nbsp; multiplier factor for the period 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Pattern indexes and periods are consecutive integers starting from 1.  
 
**See Also:** [ENgetpatternindex](ENgetpatternindex), [ENgetpatternlen](ENgetpatternlen), [ENsetpatternvalue ](ENsetpatternvalue )