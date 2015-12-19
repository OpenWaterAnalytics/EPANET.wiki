**Declaration:** 

``` C
int ENopenH( void ) 
```
 
**Description:**  Opens the hydraulics analysis system.  
 
**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Call ENopenH prior to running the first hydraulic analysis using the [ENinitH](ENinitH) - [ENrunH](ENrunH) - [ENnextH](ENnextH) sequence. Multiple analyses can be made before calling [ENcloseH](ENcloseH) to close the hydraulic analysis system.  

Do not call this function if [ENsolveH](ENsolveH) is being used to run a complete hydraulic analysis.  
 
  
**See Also:** [ENinitH](ENinitH), [ENrunH](ENrunH), [ENnextH](ENnextH), [ENcloseH](ENcloseH)  
 
