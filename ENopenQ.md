**Declaration:** 

``` C
int ENopenQ( void ) 
```
 
**Description:** Opens the water quality analysis system.  
 
**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Call ENopenQ prior to running the first water quality analysis using an [ENinitQ](ENinitQ) - [ENrunQ](ENrunQ) - [ENnextQ](ENnextQ) (or [ENstepQ](ENstepQ)) sequence. Multiple water quality analyses can be made before calling [ENcloseQ](ENcloseQ) to close the water quality analysis system.  

Do not call this function if a complete water quality analysis is being made using [ENsolveQ](ENsolveQ).
 
**See Also:** [ENinitQ](ENinitQ), [ENrunQ](ENrunQ), [ENnextQ](ENnextQ), [ENstepQ](ENstepQ), [ENcloseQ](ENcloseQ)  
 
