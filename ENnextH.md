**Declaration:**

``` C
int ENnextH( long* tstep ) 
```

**Description:** Determines the length of time until the next hydraulic event occurs in an extended period simulation.

**Arguments:**
  
* _tstep_: time (in seconds) until next hydraulic event occurs or 0 if at the end of the simulation period. 


**Returns:** returns an [error code](Error-Codes).

**Notes:** This function is used in conjunction with [ENrunH](ENrunH) to perform an extended period hydraulic analysis (see example below).  

The value of _tstep_ should be treated as a read-only variable. It is automatically computed as the smaller of:  
 * the time interval until the next hydraulic time step begins  
 * the time interval until the next reporting time step begins  
 * the time interval until the next change in demands occurs  
 * the time interval until a tank becomes full or empty  
 * the time interval until a control or rule fires   

**Example:** 
``` C
 long t, tstep;  
 ENopenH();  
 ENinitH(0);  
 do {  
   ENrunH(&t);  
   /* Retrieve hydraulic results for time t */  
   ENnextH(&tstep);  
 } while (tstep > 0);  
 ENcloseH();      
```

**See Also:** [ENopenH](ENopenH), [ENinitH](ENinitH), [ENrunH](ENrunH), [ENcloseH](ENcloseH), [ENsettimeparam ](ENsettimeparam)


