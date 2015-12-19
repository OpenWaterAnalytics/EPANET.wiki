**Declaration:** 

``` C
int ENgetlinknodes( int index, int* fromnode, int* tonode ) 
```
 
**Description:** Retrieves the indexes of the end nodes of a specified link.  

**Arguments:**
 * _index:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;link index 
 * _fromnode:_ &nbsp; index of node at start of link 
 * _tonode:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; index of node at end of link 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Node and link indexes are consecutive integers starting from 1.  
 
The From and To nodes are as defined for the link in the EPANET input file. The actual direction of flow in the link is not considered. 

**See Also:** [ENgetlinkindex](ENgetlinkindex)  