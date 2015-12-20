**Declaration:**

``` C
int ENrunQ( long * t ) 
```

**Description:** Makes available the hydraulic and water quality results that occur at the start of the next time period of a water quality analysis, where the start of the period is returned in _t_.  


**Arguments:**
  
* _t_: current simulation clock time in seconds. 

**Returns:** returns an [error code](Error-Codes).

**Notes:**  Use ENrunQ along with [ENnextQ](ENnextQ) in a do...while loop to access water quality results at the start of each hydraulic period in an extended period simulation. Or use it with [ENstepQ](ENstepQ) in a do...while loop to access results at the start of each water quality time step. See each of these functions for examples of how to code such loops.  

[ENinitQ](ENinitQ) must have been called prior to running an ENrunQ - ENnextQ (or ENstepQ) loop.  

The current time _t_ of the simulation is determined from information saved with the hydraulic analysis that preceded the water quality analysis. Treat it as a read-only variable. 

**See Also:** [ENopenQ](ENopenQ), [ENinitQ](ENinitQ), [ENnextQ](ENnextQ), [ENstepQ](ENstepQ), [ENcloseQ](ENcloseQ)