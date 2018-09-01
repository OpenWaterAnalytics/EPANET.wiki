**Declaration:** 

``` C
 int ENgetqualinfo( int* qualcode, 
                    char* chemname, 
                    char* chemunits, 
                    char* tracenode ) 
```
 
**Description:** Get quality analysis information (type, chemical name, units, trace node ID).

**Arguments:**
 * _qualcode:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;water quality analysis code (see below) 
 * _chemname:_ &nbsp;&nbsp;name of the chemical being analyzed 
 * _chemunits:_ &nbsp;&nbsp;&nbsp;units that the chemical is measured in 
 * _tracenode:_ &nbsp;&nbsp;&nbsp;index of node traced in a source tracing analysis 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Water quality analysis codes are as follows:  

| |      |  |
| ------------- |-------------|------|
| EN_NONE |  0 | No quality analysis |
| EN_CHEM | 1 | Chemical analysis |
| EN_AGE | 2 | Water age analysis |
| EN_TRACE | 3 | Source tracing |
| |      |  |      

Chemical name and units can be an empty string if the analysis is not for a chemical. The same holds for the trace node if the analysis is not for source tracing.  

Note that the trace node is specified by ID and not by index.  

**See Also:** [ENgetqualtype](ENgetqualtype)  