**Declaration:**

``` C
int ENinitH( int saveflag ) 
```

**Description:** Initializes storage tank levels, link status and settings, and the simulation clock time prior to running a hydraulic analysis.  

**Arguments:**
  
* _saveflag_: 0-1 flag indicating if hydraulic results will be saved to the <u>[hydraulics file](hydraulics file)</u>. 

**Returns:** returns an [error code](Error-Codes).

**Notes:** Call ENinitH prior to running a hydraulic analysis using <u>[ENrunH](ENrunH)</u> and <u>[ENnextH](ENnextH)</u>.  

<u>[ENopenH](ENopenH)</u> must have been called prior to calling ENinitH.  
 
Do not call ENinitH if a complete hydraulic analysis is being made with a call to <u>[ENsolveH](ENsolveH)</u>.  

Set _saveflag_ to 1 if you will be making a subsequent water quality run, using <u>[ENreport](ENreport)</u> to generate a report, or using <u>[ENsavehydfile](ENsavehydfile)</u> to save the binary hydraulics file.  
 
**See Also:** [ENopenH](ENopenH), [ENrunH](ENrunH), [ENnextH](ENnextH), [ENcloseH](ENcloseH)
 

