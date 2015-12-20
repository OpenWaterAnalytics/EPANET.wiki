**Declaration:** 

``` C
int ENsetpattern( int index, float* factors, int nfactors ) 
```
 
**Description:** Sets all of the multiplier factors for a specific time pattern.  

**Arguments:**
 * _index:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; time pattern index 
 * _factors:_ &nbsp;&nbsp;&nbsp; multiplier factors for the entire pattern 
 * _nfactors:_  &nbsp; number of factors in the pattern 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Pattern indexes are consecutive integers starting from 1.  

_factors_ points to a zero-based array that contains _nfactors_ elements.  

Use this function to redefine (and resize) a time pattern all at once; use [ENsetpatternvalue](ENsetpatternvalue) to revise pattern factors in specific time periods of a pattern.  

**See Also:** [ENgetpatternindex](ENgetpatternindex), [ENgetpatternlen](ENgetpatternlen), [ENgetpatternvalue](ENgetpatternvalue), [ENsetpatternvalue](ENsetpatternvalue), [ENaddpattern](ENaddpattern)