**Declaration:** 

``` C
int ENcloseQ( void ) 
```
 
**Description:**  Closes the water quality analysis system, freeing all allocated memory. 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:**
Call ENcloseQ after all water quality analyses have been made using the [ENinitQ](ENinitQ) - [ENrunQ](ENrunQ)-  [ENnextQ](ENnextQ) (or [ENstepQ](ENstepQ)) sequence of function calls. Do not call this function if [ENsolveQ](ENsolveQ) is being used.
  
**See Also:** [ENopenQ](ENopenQ), [ENinitQ](ENinitQ), [ENrunQ](ENrunQ), [ENstepQ](ENstepQ), [ENnextQ](ENnextQ)