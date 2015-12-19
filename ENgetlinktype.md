**Declaration:** 

``` C
int ENgetlinktype( int index, int* typecode ) 
```
 
**Description:** Retrieves the link-type code for a specific link.  

**Arguments:**
 * _index:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;link index 
 * _typecode:_ &nbsp;&nbsp;link-type code (see below) 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Link indexes are consecutive integers starting from 1.  

Link type codes consist of the following constants:  

| |      |  |
| ------------- |-------------|------|
| EN_CVPIPE |  0 | Pipe with Check Valve |
| EN_PIPE | 1 | Pipe |
| EN_PUMP | 2 | Pump |
| EN_PRV | 3 | Pressure Reducing Valve |
| EN_PSV | 4 | Pressure Sustaining Valve |
| EN_PBV | 5 | Pressure Breaker Valve |
| EN_FCV | 6 | Flow Control Valve |
| EN_TCV | 7 | Throttle Control Valve |
| EN_GPV | 8 | General Purpose Valve |
| |      |  | 
  
**See Also:** [ENgetlinkindex](ENgetlinkindex)  