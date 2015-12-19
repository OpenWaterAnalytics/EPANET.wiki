**Declaration:** 

``` C
int ENgetpatternid( int index, char* id ) 
```
 
**Description:** Retrieves the ID label of a particular time pattern.  

**Arguments:**
 * _index:_ &nbsp;pattern index 
 * _id:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ID label of pattern 
 
**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** The ID label string should be sized to hold at least 32 characters.  

Pattern indexes are consecutive integers starting from 1.  
 
**See Also:** [ENgetpatternindex](ENgetpatternindex)  