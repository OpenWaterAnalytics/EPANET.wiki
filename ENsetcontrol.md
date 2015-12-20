**Declaration:** 

``` C
 int ENsetcontrol( int cindex, int ctype, 
                   int lindex, float setting, 
                   int nindex, float level ) 
```
 
**Description:** Sets the parameters of a simple control statement.  

**Arguments:**
 * _cindex:_ &nbsp;control statement index  
 * _ctype:_  &nbsp;&nbsp;&nbsp;control type code  
 * _lindex:_ &nbsp;&nbsp;index of link being controlled 
 * _setting:_ &nbsp;value of the control setting 
 * _nindex:_  &nbsp;index of controlling node 
 * _level:_ &nbsp;&nbsp;&nbsp;&nbsp;value of controlling water level or pressure for level controls or of time of control action (in seconds) for time-based controls 


**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:**
Controls are indexed starting from 1 in the order in which they were entered into the  [[CONTROLS](%5BCONTROLS%5D)] section of the EPANET [input file](input file).  
 
 Control type codes consist of the following:  

||||
| ------------- | ------------- | ------------- |
| EN_LOWLEVEL | 0 | Control applies when tank level or node pressure drops below specified level  |
| EN_HILEVEL | 1 | Control applies when tank level or node pressure rises above specified level  |
| EN_TIMER | 2 | Control applies at specific time into simulation  |
| EN_TIMEOFDAY | 3 | Control applies at specific time of day  |
|||
  
For pipes, a setting of 0 means the pipe is closed and 1 means it is open. For a pump, the setting contains the pump's speed, with 0 meaning the pump is closed and 1 meaning it is open at its normal speed. For a valve, the setting refers to the valve's pressure, flow, or loss coefficient, depending on valve type.  
 
For Timer or Time-of-Day controls set the _nindex_ parameter to 0.  

For level controls, if the controlling node _nindex_ is a tank then the level parameter should be a water level above the tank bottom (not an elevation). Otherwise level should be a junction pressure.  

To remove a control on a particular link, set the _lindex_ parameter to 0. Values for the other parameters in the function will be ignored.   

**Example:**
This example uses ENgetcontrol and ENsetcontrol to change the low level setting on the node that controls a link with index _thelink_ to a new value _newlevel_.  

```C
ENgetcount(EN_CONTROLS, &numctrls); 
for (i=1; i<=numctrls; i++) { 
  ENgetcontrol(i, &ctype, &lindex, 
               &setting, &nindex, &level); 
  if (ctype == EN_LOWLEVEL && 
      lindex == thelink) { 
    ENsetcontrol(i, ctype, lindex, 
                 setting, nindex, newlevel); 
    break; 
  } 
} 
```
**See Also:** [ENgetcontrol](ENgetcontrol)