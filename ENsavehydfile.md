**Declaration:**

``` C
int ENsavehydfile( char* fname ) 
```

**Description:** Saves the current contents of the binary [hydraulics file](hydraulics file) to a file.  

**Arguments:**
  
* _fname_: name of the file where the hydraulics results should be saved. 

**Returns:** returns an [error code](Error-Codes).

**Notes:** Use this function to save the current set of hydraulics results to a file, either for post-processing or to be used at a later time by calling the [ENusehydfile](ENusehydfile) function.  

The hydraulics file contains nodal demands and heads and link flows, status, and settings for all hydraulic time steps, even intermediate ones.  

Before calling this function hydraulic results must have been generated and saved by having called [ENsolveH](ENsolveH) or the [ENinitH](ENinitH) - [ENrunH](ENrunH) - [ENnextH](ENnextH) sequence with the saveflag parameter of ENinitH set to 1.  
 
**See Also:** [ENusehydfile](ENusehydfile), [ENsolveH](ENsolveH), [ENinitH](ENinitH)