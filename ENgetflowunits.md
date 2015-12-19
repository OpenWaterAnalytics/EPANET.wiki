**Declaration:** 

``` C
int ENgetflowunits( int* unitscode ) 
```
 
**Description:** Retrieves a code number indicating the units used to express all flow rates.  

**Arguments:**
 * _unitscode:_ &nbsp;value of a flow units code number (see below). 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Flow units codes are as follows:  

| |      |  |
| ------------- |-------------|------|
| EN_CFS |  0 | cubic feet per second |
| EN_GPM | 1 | gallons per minute |
| EN_MGD | 2 | million gallons per day |
| EN_IMGD | 3 | Imperial mgd |
| EN_AFD | 4 | acre-feet per day |
| EN_LPS | 5 | liters per second |
| EN_LPM | 6 | liters per minute |
| EN_MLD | 7 | million liters per day |
| EN_CMH | 8 | cubic meters per hour |
| EN_CMD | 9 | cubic meters per day |
| |      |  | 

Flow units are specified in the [[OPTIONS](%5BOPTIONS%5D)] section of the EPANET Input file.  
 
Flow units in liters or cubic meters implies that metric units are used for all other quantities in addition to flow. Otherwise US units are employed. (See [Units of Measurement](Units of Measurement)).  
