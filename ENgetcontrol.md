**Declaration:** 

``` C
 int ENgetcontrol( int cindex, int* ctype, 
                   int* lindex, float* setting, 
                   int* nindex, float* level ) 
```
 
**Description:** Retrieves the parameters of a simple control statement. The index of the control is specified in cindex and the remaining arguments return the control's parameters.  


**Arguments:**
 * _cindex:_ &nbsp;control statement index  
 * _ctype:_  &nbsp;&nbsp;&nbsp;control type code  
 * _lindex:_ &nbsp;&nbsp;index of link being controlled 
 * _setting:_ &nbsp;value of the control setting 
 * _nindex:_  &nbsp;index of controlling node 
 * _level:_ &nbsp;&nbsp;&nbsp;&nbsp;value of controlling water level or pressure for level controls or of time of control action (in seconds) for time-based controls 


**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:**
Controls are indexed starting from 1 in the order in which they were entered into the [[CONTROLS](%5BCONTROLS%5D)] section of the EPANET [input file](input file).  
 
 Control type codes consist of the following:  

|||
| ------------- | ------------- |
| 0 (Low Level Control)  | applies when tank level or node pressure drops below specified level  |
| 1 (High Level Control)  | applies when tank level or node pressure rises above specified level  |
| 2 (Timer Control)  | applies at specific time into simulation  |
| 3 (Time-of-Day Control)  | applies at specific time of day  |
|||
  
For pipes, a _setting_ of 0 means the pipe is closed and 1 means it is open. For a pump, the _setting_ contains the pump's speed, with 0 meaning the pump is closed and 1 meaning it is open at its normal speed. For a valve, the _setting_ refers to the valve's pressure, flow, or loss coefficient value, depending on valve type.  
 
For Timer or Time-of-Day controls the _nindex_ parameter equals 0.  
 
See [ENsetcontrol](ENsetcontrol) for an example of using this function.   