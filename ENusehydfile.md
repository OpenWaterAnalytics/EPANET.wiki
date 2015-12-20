**Declaration:**

``` C
int ENusehydfile( char* fname ) 
```

**Description:** Uses the contents of the specified file as the current binary [hydraulics file](hydraulics file).  

**Arguments:**
  
* _fname_: name of the file containing hydraulic analysis results for the current network. 

**Returns:** returns an [error code](Error-Codes).

**Notes:** Call this function to refuse a set of hydraulic analysis results saved previously. These results are checked to see if they match the following the parameters associated with the current network being analyzed: number of nodes, number of tanks and reservoirs, number of links, number of pumps, number of valves, and simulation duration.  

Do not call this function when the hydraulics analysis system is still opened (i.e., [ENopenH](ENopenH) has been called but [ENcloseH](ENcloseH) has not).  
 
**See Also:** [ENsavehydfile](ENsavehydfile)