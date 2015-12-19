**Declaration:** 

``` C
int ENgettimeparam( int paramcode, long* timevalue ) 
```

**Description:** Retrieves the value of a specific analysis time parameter.  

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
| EN_STATISTIC | 8 | Type of time series post-processing used: 
||| 0 = none 
||| 1 = averaged 
||| 2 = minimums 
||| 3 = maximums 
||| 4 = ranges  |
| EN_PERIODS | 9 | Number of reporting periods saved to binary output file |
| |      |  |      