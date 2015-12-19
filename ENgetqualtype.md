**Declaration:** 

``` C
int ENgetqualtype( int* qualcode, int* tracenode ) 
```
 
**Description:** Retrieves the type of water quality analysis called for.  

**Arguments:**
 * _qualcode:_ &nbsp;&nbsp;&nbsp;water quality analysis code (see below) 
 * _tracenode:_ &nbsp;&nbsp;index of node traced in a source tracing analysis 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Water quality analysis codes are as follows:  

| |      |  |
| ------------- |-------------|------|
| EN_NONE |  0 | No quality analysis |
| EN_CHEM | 1 | Chemical analysis |
| EN_AGE | 2 | Water age analysis |
| EN_TRACE | 3 | Source tracing |
| |      |  |      

The _tracenode_ value will be 0 when _qualcode_ is not EN_TRACE.  

**See Also:** [ENsetqualtype](ENsetqualtype)  