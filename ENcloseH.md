**Declaration:** 

``` C
int ENcloseH( void ) 
```

**Description:**  Closes the hydraulic analysis system, freeing all allocated memory.  

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:**
Call ENcloseH after all hydraulics analyses have been made using [ENinitH](ENinitH) - [ENrunH](ENrunH)-  [ENnextH](ENnextQ). Do not call this function if [ENsolveH](ENsolveH) is being used. 
 
**See Also:** [ENopenH](ENopenH), [ENinitH](ENinitH), [ENrunH](ENrunH), [ENnextH](ENnextH)