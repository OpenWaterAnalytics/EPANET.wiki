**Declaration:**

``` C
int ENinitQ( int saveflag ) 
```

**Description:** Initializes water quality and the simulation clock time prior to running a water quality analysis.  

**Arguments:**
  
* _saveflag_: 0-1 flag indicating if analysis results should be saved to EPANET's binary <u>[output file](output file)</u> at uniform reporting periods. 

**Returns:** returns an [error code](Error-Codes).

**Notes:** Call ENinitQ prior to running a water quality analysis using <u>[ENrunQ](ENrunQ)</u> in conjunction with either <u>[ENnextQ](ENnextQ)</u> or <u>[ENstepQ](ENstepQ)</u>. 

<u>[ENopenQ](ENopenQ)</u> must have been called prior to calling ENinitQ.  

Do not call ENinitQ if a complete water quality analysis is being made with a call to <u>[ENsolveQ](ENsolveQ)</u>.  

Set _saveflag_ to 1 if you intend to use <u>[ENreport](ENreport)</u> to generate a report or wish to save computed results to the binary output file.  
 
**See Also:** [ENopenQ](ENopenQ), [ENrunQ](ENrunQ), [ENnextQ](ENnextQ), [ENstepQ](ENstepQ), [ENcloseQ](ENcloseQ)