**Declaration:** 

``` C
int ENgetcount( int countcode, int *count ) 
```
 
**Description:** Retrieves the number of network components of a specified type.  

**Arguments:**
 * _countcode:_ &nbsp;component code (see below) 
 * _count:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;number of _countcode_ components in the network 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Component codes consist of the following:  

| |      |  |
| ------------- |-------------|------|
| EN_NODECOUNT  |  0 | Nodes  |
| EN_TANKCOUNT  | 1 | Reservoirs and tank nodes |
| EN_LINKCOUNT | 2 | Links |
| EN_PATCOUNT | 3 | Time patterns |
| EN_CURVECOUNT | 4 | Curves |
| EN_CONTROLCOUNT | 5 | Simple controls |
| |      |  |

The number of junctions in a network equals the number of nodes minus the number of tanks and reservoirs.  

There is no facility within the Toolkit to add to or delete from the components described in the [Input file](Input file).  