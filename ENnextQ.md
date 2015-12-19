**Declaration:**

``` C
int ENnextQ( long *tstep ) 
```

**Description:** Advances the water quality simulation to the start of the next hydraulic time period.  

**Arguments:**
  
* _tstep_: time (in seconds) until next hydraulic event occurs or 0 if at the end of the simulation period. 


**Returns:** returns an [error code](Error-Codes).

**Notes:** This function is used in a do-while loop with [ENrunQ](ENrunQ) to perform an extended period water quality analysis. It allows you to access water quality results at each hydraulic period of the simulation. The water quality routing and reactions are carried out internally at a much smaller time step. Use [ENstepQ](ENstepQ) instead of this function if you need to access results after each water quality time step.  

The value of _tstep_ is determined from information saved with the hydraulic analysis that preceded the water quality analysis. Treat it as a read-only variable.  
 
**Example:** 
``` C
long t, tstep;  
 ENsolveH(); /* Generate & save hydraulics */  
 ENopenQ();  
 ENinitQ(0);  
 do {  
   ENrunQ(&t);  
   /* Monitor results at time t, which   */  
   /* begins a new hydraulic time period */  
   ENnextQ(&tstep);  
 } while (tstep > 0);  
 ENcloseQ();     
```

**See Also:** [ENopenQ](ENopenQ), [ENinitQ](ENinitQ), [ENrunQ](ENrunQ), [ENcloseQ](ENcloseQ)
