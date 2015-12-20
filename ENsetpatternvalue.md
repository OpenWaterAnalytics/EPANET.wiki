**Declaration:** 

``` C
int ENsetpatternvalue( int index, int period, float value ) 
```
 
**Description:** Sets the multiplier factor for a specific period within a time pattern. 

**Arguments:**
 * _index:_ &nbsp;&nbsp;&nbsp; time pattern index 
 * _period:_ &nbsp;&nbsp; period within time pattern 
 * _value:_  &nbsp;&nbsp;&nbsp; multiplier factor for the period 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Pattern indexes and periods are consecutive integers starting from 1.  
 
Use [ENsetpattern](ENsetpattern) to reset all of the factors in a time pattern.  

**See Also:** [ENgetpatternindex](ENgetpatternindex), [ENgetpatternlen](ENgetpatternlen), [ENgetpatternvalue](ENgetpatternvalue), [ENsetpattern](ENsetpattern)