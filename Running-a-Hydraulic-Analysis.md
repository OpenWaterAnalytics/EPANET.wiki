There are two ways to use the Toolkit to run a hydraulic analysis: 

1. Use the [ENsolveH](ENsolveH) function to run a complete extended period analysis, without having access to intermediate results.
2. Use the [ENopenH](ENopenH) - [ENinitH](ENinitH) - [ENrunH](ENrunH) - [ENnextH](ENnextH) - [ENcloseH](ENcloseH) series of functions to step through the simulation one hydraulic time step at a time.

Method 1 is useful if you only want to run a single hydraulic analysis, perhaps to provide input to a water quality analysis. With this method hydraulic results are always saved to the [hydraulics file](Hydraulics-File) at every time step. 

Method 2 must be used if you need to access results between time steps or if you wish to run many analyses efficiently. To accomplish the latter, you would make only one call to [ENopenH](ENopenH) to begin the process, then make successive calls to [ENinitH](ENinitH) - [ENrunH](ENrunH) - [ENnextH](ENnextH) to perform each analysis, and finally call [ENcloseH](ENcloseH) to close down the hydraulics system. An example of this is shown below (calls to [ENnextH](ENnextH) are not needed because we are only making a single period analysis in this example). 

``` C
int  i, Nruns; 
long t; 
ENopenH(); 
for (i = 1; i <= Nruns; i++) { 
  /* Set parameters for current run */ 
  setparams(i); 
  /* Initialize hydraulics */ 
  ENinitH(0); 
  /* Make a single period run */ 
  ENrunH(&t); 
  /* Retrieve results */ 
  getresults(i); 
} 
ENcloseH();
```