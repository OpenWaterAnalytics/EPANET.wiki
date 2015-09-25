Before you can run a water quality analysis, hydraulic results must have been generated either from [running a hydraulic analysis](Running-a-Hydraulic-Analysis) or from [importing a saved hydraulics file](ENusehydfile) from a previous run. As with a hydraulic analysis, there are two ways to carry out a water quality analysis: 

1. Use the [ENsolveQ](ENsolveQ) function to run a complete extended period analysis, without having access to intermediate results.
2. Use the [ENopenQ](ENopenQ) - [ENinitQ](ENinitQ) - [ENrunQ](ENrunQ) - [ENnextQ](ENnextQ) - [ENcloseQ](ENcloseQ) series of functions to step through the simulation one hydraulic time step at a time. (Replacing [ENnextQ](ENnextQ) with [ENstepQ](ENstepQ) will step through one water quality time step at a time.)  

An example of using method 2 is shown below. 

``` C
int  err; 
long t, tstep; 
err = ENsolveH(); 
if (err > 100) return(err); 
ENopenQ(); 
ENinitQ(1); 
do { 
  ENrunQ(&t); 
  ENnextQ(&tstep); 
} while (tstep > 0); 
ENcloseQ(); 
ENreport();
```