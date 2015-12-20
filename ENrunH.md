**Declaration:**

``` C
int ENrunH( long* t ) 
```

**Description:** Runs a single period hydraulic analysis, retrieving the current simulation clock time _t_.  

**Arguments:**
  
* _t_: current simulation clock time in seconds. 

**Returns:** returns an [error code](Error-Codes).

**Notes:** Use ENrunH along with [ENnextH](ENnextH) in a do ..while loop to analyze hydraulics in each period of an extended period simulation. This process automatically updates the simulation clock time so treat _t_ as a read-only variable. 

[ENinitH](ENinitH) must have been called prior to running the ENrunH - ENnextH loop.  
 
See [ENnextH](ENnextH) for an example of using this function.  

**See Also:** [ENopenH](ENopenH), [ENinitH](ENinitH), [ENnextH](ENnextH), [ENcloseH](ENcloseH)
