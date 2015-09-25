The Toolkit must open an EPANET [Input File](Input-File) to obtain a description of the pipe network to be analyzed before any of its other functions can be called. (The exception to this is the [ENepanet](ENepanet) function, which performs a complete hydraulic/water quality simulation similar to a command line execution of EPANET). Once all analysis is completed, it must close itself down to free all allocated memory. The functions for doing this are [ENopen](ENopen) and [ENclose](ENclose), respectively. An example of using these functions is shown below.

``` C
char *f1,  /* Name of input file */ 
     *f2,  /* name of report file */ 
     *f3;  /* name of output file (can be blank) */ 
int  errcode; 
errcode = ENopen(f1, f2, f3); 
if (errcode > 0) { 
  ENclose(); 
  return; 
} 
{ Call functions that perform desired analysis } 
ENclose();
```