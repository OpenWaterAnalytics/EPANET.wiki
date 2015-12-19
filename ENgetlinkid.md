**Declaration:** 

``` C
int ENgetlinkid( int index, char* id ) 
```
 
**Description:** Retrieves the ID label of a link with a specified index.  

**Arguments:**
 * _index:_ &nbsp;link index 
 * _id:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ID label of link 
 
**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** The ID label string should be sized to hold at least 32 characters.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Link indexes are consecutive integers starting from 1.  
  
**See Also:** [ENgetlinkindex](ENgetlinkindex)  