**Declaration:**

``` C
int ENsolveQ( void ) 
```

**Description:** Runs a complete water quality simulation with results at uniform reporting intervals written to EPANET's binary [Output file](Output file).  

**Returns:** returns an [error code](Error-Codes).

**Notes:** A hydraulic analysis must have been run and saved to the binary [hydraulics file](hydraulics file) before calling ENsolveQ. It can be followed by a call to [ENreport](ENreport) to write a report on hydraulic and water quality results to the report file. Do not use ENopenQ, ENinitQ, ENrunQ, ENnextQ, and ENcloseQ in conjunction with ENsolveQ.  

**Example:**
```C
ENopen("net1.inp", "net1.rpt", "");  
ENsolveH();  
ENsolveQ();  
ENreport();  
ENclose();   
```