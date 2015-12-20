**Declaration:**

``` C
int ENstepQ( long* tleft ) 
```

**Description:** Advances the water quality simulation one water quality time step. The time remaining in the overall simulation is returned in _tleft_.  

**Arguments:**
  
* _tleft_: seconds remaining in the overall simulation duration. 

**Returns:** returns an [error code](Error-Codes).

**Notes:** This function is used in a do-while loop with [ENrunQ](ENrunQ) to perform an extended period water quality simulation. It allows you to access water quality results at each water quality time step of the simulation, rather than at the start of each hydraulic period as with [ENnextQ](ENnextQ).  

Use the argument _tleft_ to determine when no more calls to ENrunQ are needed because the end of the simulation period has been reached (i.e., when _tleft_ = 0).  

Treat _tleft_ as a read-only variable (do not assign it a value).  
 
**Example:** 
``` C
 long t, tleft;  
 ENsolveH(); /* Generate & save hydraulics */  
 ENopenQ();  
 ENinitQ(0);  
 do {  
   ENrunQ(&t);  
   /* Monitor results at time t */  
   ENstepQ(&tleft);  
 } while (tleft > 0);  
 ENcloseQ();    
```

**See Also:** [ENopenQ](ENopenQ), [ENinitQ](ENinitQ), [ENrunQ](ENrunQ), [ENcloseQ](ENcloseQ)
