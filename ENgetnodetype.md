**Declaration:** 

``` C
int ENgetnodetype( int index, int* typecode ) 
```
 
**Description:** Retrieves the node-type code for a specific node.  

**Arguments:**
 * _index:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;node index 
 * _typecode:_ &nbsp;&nbsp;node-type code (see below) 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Node indexes are consecutive integers starting from 1.  

Node type codes consist of the following constants:  

| |      |  |
| ------------- |-------------|------|
| EN_JUNCTION |  0 | Junction node |
| EN_RESERVOIR | 1 | Reservoir node |
| EN_TANK | 2 | Tank node |
| |      |  | 
  
**See Also:** [ENgetnodeindex](ENgetnodeindex)  