**Declaration:** 

``` C
int ENgetoption( int optioncode, float* value ) 
```
 
**Description:** Retrieves the value of a particular analysis option.  

**Arguments:**
 * _optioncode:_ &nbsp;an option code (see below) 
 * _value:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;an option value 
 
**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Option codes consist of the following constants:  

| | |
| ------------- |-------------|
| EN_TRIALS |  0 |
| EN_ACCURACY | 1 |
| EN_TOLERANCE | 2 |
| EN_EMITEXPON | 3 |
| EN_DEMANDMULT | 4 |
| |      |  | 

Option codes are specified in the [[OPTIONS](%5BOPTIONS%5D)] section.  