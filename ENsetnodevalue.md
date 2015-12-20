**Declaration:** 

``` C
int ENsetnodevalue( int index, int paramcode, float value ) 
```
 
**Description:** Sets the value of a parameter for a specific node.  

**Arguments:**
 * _index:_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;node index 
 * _paramcode:_ &nbsp;&nbsp; parameter code (see below) 
 * _value:_  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parameter value 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Node indexes are consecutive integers starting from 1.  

Node parameter codes consist of the following constants:   

| |      |  |
| ------------- |-------------|------|
| EN_ELEVATION |  0 | Elevation |
| EN_BASEDEMAND | 1 | Base demand |
| EN_PATTERN | 2 | Demand pattern index  |
| EN_EMITTER | 3 | Emitter coeff. |
| EN_INITQUAL | 4 | Initial quality |
| EN_SOURCEQUAL | 5 | Source quality |
| EN_SOURCEPAT | 6 | Source pattern index |
| EN_SOURCETYPE | 7 | Source type (See note below) |
| EN_TANKLEVEL | 8 | Initial water level in tank |
| |      |  |      
 
The following parameter codes apply only to storage tank nodes:  

| |      |  |
| ------------- |-------------|------|
| EN_TANKDIAM | 17 | Tank diameter |
| EN_MINVOLUME | 18 | Minimum water volume |
| EN_MINLEVEL | 20 | Minimum water level |
| EN_MAXLEVEL | 21 | Maximum water level |
| EN_MIXMODEL | 15 | Mixing model code (see below) |
| EN_MIXFRACTION | 22 | Fraction of total volume occupied by the inlet/outlet zone in a 2-compartment tank |
| EN_TANK_KBULK | 23 | Bulk reaction rate coefficient |
| |      |  | 

Source types are identified with the following constants:  

| | |
| ------------- |-------------|
| EN_CONCEN |  0 |
| EN_MASS | 1 |
| EN_SETPOINT | 2 |
| EN_FLOWPACED | 3 |
| |      |  | 

See <u>[[SOURCES](%5BSOURCES%5D)]</u> for a description of these source types.  

The codes for the various tank mixing model choices are as follows:   

| | | |
| ------------- |-------------|-------------|
| EN_MIX1 | 0 | Single compartment, complete mix model |
| EN_MIX2 | 1 | Two-compartment, complete mix model |
| EN_FIFO | 2 | Plug flow, first in, first out model |
| EN_LIFO | 3 | Stacked plug flow, last in, first out model |
| |      |  | 

Values are returned in units which depend on the units used for flow rate in the EPANET input file (see [Units of Measurement](Units of Measurement)).  