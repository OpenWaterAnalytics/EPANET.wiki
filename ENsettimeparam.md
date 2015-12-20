**Declaration:** 

``` C
int ENsettimeparam( int paramcode, long timevalue ) 
```

**Description:** Sets the value of a time parameter.  

**Arguments:**
 * _paramcode:_ &nbsp;&nbsp;time parameter code (see below) 
 * _timevalue:_ &nbsp;&nbsp;&nbsp;&nbsp;value of time parameter in seconds 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Time parameter codes consist of the following constants:  

| |      |  |
| ------------- |-------------|------|
| EN_DURATION |  0 | Simulation duration |
| EN_HYDSTEP | 1 | Hydraulic time step |
| EN_QUALSTEP | 2 | Water quality time step |
| EN_PATTERNSTEP | 3 | Time pattern time step |
| EN_PATTERNSTART | 4 | Time pattern start time |
| EN_REPORTSTEP | 5 | Reporting time step |
| EN_REPORTSTART | 6 | Report starting time |
| EN_RULESTEP | 7 | Time step for evaluating rule-based controls |
| EN_STATISTIC | 8 | Type of time series post-processing to use 
| |      |  |      

The codes for EN_STATISTIC are:  
 
| |      |  |
| ------------- |-------------|------|
| EN_NONE |  0 | none |
| EN_AVERAGE | 1 | averaged |
| EN_MINIMUM | 2 | minimums |
| EN_MAXIMUM | 3 | maximums |
| EN_RANGE | 4 | ranges |
| |      |  |  

Do not change time parameters after calling [ENinitH](ENinitH) in a hydraulic analysis or [ENinitQ](ENinitQ) in a water quality analysis.  
 
