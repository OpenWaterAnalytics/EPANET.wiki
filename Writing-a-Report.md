The Toolkit has some built-in capabilities to produce formatted output results saved to a file. More specialized reporting needs can always be handled by writing specialized code. 

The [ENsetreport](ENsetreport) function is used to define the format of a report while the [ENreport](ENreport) function actually writes the report. The latter should be called only after a hydraulic or water quality analysis has been made. An example of creating a report that lists all nodes where the pressure variation over the duration of the simulation exceeds 20 psi is shown below: 

``` C
/* Compute ranges (max - min) */ 
ENsettimeparam(EN_STATISTIC, EN_RANGE); 

/* Solve hydraulics */ 
ENsolveH();
ENsaveH();

/* Define contents of the report */ 
ENresetreport();
ENsetreport("FILE myfile.rpt");
ENsetreport("NODES ALL");
ENsetreport("PRESSURE PRECISION 1");
ENsetreport("PRESSURE ABOVE 20");

/* Write the report to file */ 
ENreport();
```