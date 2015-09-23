The Programmer's Toolkit is an extension of the EPANET simulation package. EPANET performs extended period simulation of hydraulic and water quality behavior within pressurized pipe networks. A network can consist of pipes, nodes (pipe junctions), pumps, valves and storage tanks or reservoirs. EPANET tracks the flow of water in each pipe, the pressure at each node, the height of water in each tank, and the concentration of a chemical species throughout the network during a multi-time period simulation. In addition to chemical species, water age and source tracing can also be simulated. 

The Toolkit provides a series of functions that allow programmers to customize the use of EPANET's hydraulic and water quality solution engine to their own applications. Before using the Toolkit one should become familiar with the way that EPANET represents a pipe network and the design and operating information it requires to perform a simulation. This information can be obtained from reading EPANET's on-line Help file or from the EPANET Users Manual. 

1. A typical usage of the Toolkit functions to analyze a distribution system might look as follows: 
2. Use the [ENopen](ENopen) function to open the Toolkit system, along with an EPANET Input file.  
3. Use the `ENsetxxx` series of functions to change selected system characteristics.  
4. Run a full hydraulic simulation using the [ENsolveH](ENsolveH) function (which automatically saves results to a Hydraulics file) or use the `ENopenH` - `ENinitH` - `ENrunH` - `ENnextH` - `ENcloseH` series of functions to step through a hydraulic simulation, accessing results along the way with the `ENgetxxx` series of functions.  
5. Run a full water quality simulation using `ENsolveQ` (which automatically saves hydraulic and water quality results to an Output file) or use the `ENopenQ` - `ENinitQ` - `ENrunQ` - `ENnextQ` (or `ENstepQ`) - `ENcloseQ` series of functions to step through a water quality simulation, accessing results along the way with the `ENgetxxx` series of functions.  
6. Return to Step 2 to run additional analyses or use the `ENreport` function to write a formatted report to the Report file.  
7. Call the [ENclose](https://github.com/OpenWaterAnalytics/EPANET/wiki/ENclose) function to close all files and release system memory.  

More specific examples of using the functions can be found in the Example Applications topic. 