**Declaration:** 

``` C
int ENgetlinkindex( char* id, int* index ) 
```
 
**Description:** Retrieves the index of a link with a specified ID.  

**Arguments:**
 * _id:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;link ID label 
 * _index:_ &nbsp;link index 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Link indexes are consecutive integers starting from 1.  
  
**See Also:** [ENgetlinkid](ENgetlinkid)  