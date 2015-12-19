**Declaration:**

``` C
int ENinitH( int saveflag ) 
```

**Description:** Initializes storage tank levels, link status and settings, and the simulation clock time prior to running a hydraulic analysis.  

**Arguments:**
  
* _saveflag_: 0-1 flag indicating if hydraulic results will be saved to the [hydraulics file](hydraulics file). 

**Returns:** returns an [error code](Error-Codes).

**Notes:** Call ENinitH prior to running a hydraulic analysis using [ENrunH](ENrunH) and [ENnextH](ENnextH).  

[ENopenH](ENopenH) must have been called prior to calling [ENinitH](ENinitH).  
 
Do not call [ENinitH](ENinitH) if a complete hydraulic analysis is being made with a call to [ENsolveH](ENsolveH).  

Set _saveflag_ to 1 if you will be making a subsequent water quality run, using ENreport to generate a report, or using ENsavehydfile to save the binary hydraulics file.  
 
**See Also:** [ENopenH](ENopenH), [ENrunH](ENrunH), [ENnextH](ENnextH), [ENcloseH](ENcloseH)
 

