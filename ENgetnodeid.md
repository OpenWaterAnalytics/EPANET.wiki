**Declaration:** 

``` C
int ENgetnodeid( int index, char* id ) 
```
 
**Description:** Retrieves the ID label of a node with a specified index.  

**Arguments:**
 * _index:_ &nbsp;node index 
 * _id:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ID label of node 
 
**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** The ID label string should be sized to hold at least 32 characters.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Node indexes are consecutive integers starting from 1.  

**See Also:** [ENgetnodeindex](ENgetnodeindex)  