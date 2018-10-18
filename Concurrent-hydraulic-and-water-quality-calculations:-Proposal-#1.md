# Concurrent Hydraulics and Water Quality Calculations

This goal of this task is to use a producer-consumer multi-threading model to execute hydraulic and water quality calculations concurrently. Historically, EPANET was designed to run sequentially in a single thread calculating hydraulics a priori and caching the results in a binary hydraulics file and then reading from the file as water quality is calculated. Recently, a new feature was added that sequentially interleaves the hydraulic and water quality calculations as it steps through time, eliminating the need to cache hydraulic results. The task described here envisions a similar scheme with the major exception being that hydraulics and water quality would be calculated using two separate threads running concurrently. Such a multi-threading approach can produce the same results while reducing the total wall time associated of the simulation compared to caching results or running sequentially. While advantageous, this approach is somewhat more complicated. Hopefully, this document will make the requirements clear. 

Two sources of complication exist: 1) multi-threading is inherently more complex than sequential programming; 2) maintaining backwards compatibility with historic EPANET features and behavior. Both will be discussed in this 
document. 

## Producer-Consumer Multi-Threading

The producer-consumer problem is a classic example of a multi-process synchronization and is well understood and relatively straight forward to implement with standard threading libraries. Water quality calculation require hydraulics results, so in our case the hydraulic solver is the producer and the water quality solver is the consumer. The hydraulics and water quality solvers would share a buffer in memory containing the hydraulic results required by the current water quality simulation (one step behind the hydraulics solver). To minimize the size of the hydraulics buffer, we would like to synchronize execution of the producer and consumer threads such that the hydraulics solver executes one hydraulic step ahead and then waits for the water quality solver to "catch-up" before calculating the next hydraulic step. Typically, hydraulics run more quickly than water quality simulations; therefore, under a multi-threaded scenario the total run time for a simulation would be the time for one hydraulic time step, plus the total time for the water quality simulation, plus any overhead associated with copying to the shared buffer. Disk I/O operations execute slowly. The multi-threaded implementation may also be faster because it will eliminate disk I/O when the hydraulics cache is written to and read from disk during the course of a cached hydraulic and water quality simulation.  

The shared buffer is also used for synchronization between the hydraulics and water quality threads. For our case, the shared buffer will be sized to contain the results for a single hydraulic time step. When the buffer is empty the producer is signaled to calculate the hydraulics for time period t to t + 1 and puts the results in the shared buffer. A full buffer signals the consumer to calculate water quality results for times t to t + 1 and then clear the results from the buffer. The producer and consumer work concurrently. In our case, the producer calculates hydraulics for period t + 1 to t + 2 (leading step) while the consumer performs quality calculations for hydraulics period t to t + 1 (lagging step). The consumer clears the buffer and the producer puts the results just calculated for period t + 1 to t + 2 into the buffer. This process repeats in a staggered fashion until the end of the simulation.

For this strategy to work, the producer and consumer must have their own copies of the hydraulic results containing the hydraulics period they are working on respectively. The hydraulics solver already contains the variables and structures for storing the results of its calculations for the leading step. Therefore, this task requires, a new shared buffer used by the water quality solver that contains the hydraulic results for the lagging step. The water quality solver must be modified to reference the new shared buffer. The buffer requires functions for putting and clearing hydraulic results that are callable by both the producer and consumer threads and functions for creation and destruction of the buffer during the startup and cleanup phases before and after the simulation.

The producer and consumer threads will operate concurrently in the same process. Therefore, the time stepping mechanisms in the hydraulic and water quality solvers will also need to be decoupled from one another. 

Other potential source of complexity are evaluation of rules and controls and reporting functionality. Finally, it is not immediately clear how to expose fine grained control of execution to a Toolkit user for a multi-threaded simulation. 

## Backwards Compatibility

Backwards compatibility is perhaps more complicated than implementing the producer-consumer multi-threading model itself. To provide backwards compatibility we must first fully understand what behavior we desire to preserve. As mentioned previously, EPANET has historically offered one simulation option -- the performance of sequential hydraulic and water quality calculations with the hydraulic results cached in an intermediate binary results file. The user has the option of saving the hydraulics file for later reuse or specifying a scratch file and let the OS discard it after the simulation. The software was written with this one work flow configuration in mind. 

Recently a work flow has been implemented in the toolkit that allows the user to call the API such that the hydraulic and water quality steps occur sequentially in an interleaved manner (sequential interleaving), essentially eliminating the necessity for caching the hydraulic results file. 

With the addition of producer-consumer multi-threading there are three different simulation work flows that need to be accommodated -- 1) saving and using intermediate binary hydraulics files, 2) sequential interleaving, 3) multi-threading. These three different work flows aren't formally articulated in a simulation configuration, rather flag settings and the order of API calls are used to specify the work flow desired. This may contribute to software complexity and confusion on the part of the Toolkit user.  

## Analysis

### Work Flow
The existing sequential work flow with hydraulic caching was chosen for its parsimony. It allows the hydraulics and water quality solvers to be loosely coupled. Reuse of the hydraulics cache can also provide a speed up when multiple water quality simulations are performed. On the other hand, the sequential interleaved work flow allows simultaneous availability of both hydraulics and water quality results at the end of a simulation time step. This is advantageous for real-time modeling applications. It may also provide some modest speed up by eliminating disk I/O. Lastly, multi-threading is likely to speed-up of the application compared to the other work flows, however, it comes at the cost of increasing application complexity.  

### Controls
Currently, evaluation of rules and controls only impact the execution of the hydraulics. Under the multi-threading work flow rules and controls can be evaluated during the leading hydraulic step. Therefore, no changes are required to accommodate backward compatibility with rules and controls. 

### Reporting
The current reporting mechanisms for both text based report and binary files, already use the hydraulics cache. Therefore, it should be straight forward to adapt the code to use the hydraulics buffer containing the data for the lagging step under the multi-threaded use case. 

### Toolkit
The Toolkit API allows the programmer to control execution of the hydraulics analysis and provides access to hydraulic and water quality periodically throughout the simulation The multi-threading use case requires coordinated execution of the hydraulics and water quality solvers, it also makes access to data somewhat more confusing because results for the leading and lagging hydraulics steps are simultaneously in memory. Perhaps in the future a new callback based approach can be used to periodically allow the programmer to access hydraulics and water quality results on the lagging step at the end of the water quality simulation. Finer grained control of the simulation is not recommended at this time as it would be prohibitively complicated to develop, maintain, and use. 


## Technical Discussion

### Time Stepping Mechanism 
The water quality simulations use the same time keeping variables as the hydraulics simulation. The hydraulics solver steps through time using the nominal step Hstep and keeps track of current elapsed time using Htime. Hstep is adjusted to accommodate hydraulic events as they occur resulting in Hydstep being the actual step taken. Similarly, the water quality solver uses Htime to pull the correct hydraulics from the cache, and use them for reporting purposes or to calculate water quality. The water quality time step, Qstep, is small compared Hstep. The quality solver repeats water quality steps until it has stepped all the way through the current Hydstep. 

One difficulty associated with the multi-threaded approach would be managing two sets of hydraulic time keeping variables - one each for the leading and lagging hydraulic steps. The hydraulic solver would remain unchanged and its variables would correspond to the leading hydraulic step. Hydraulic time variables would needs to be added to the quality solver corresponding to the lagging hydraulic step stored in the shared buffer. The quality solver would also need to be modified to step through the buffered hydraulic step and then halt and empty the shared buffer. 

The challenge is to have the same code base operate properly for the single threaded and multi-threaded work flows. There will be another set of hydraulic time period variables and a shared buffer added to the code. The cached work flow can be implemented by setting up the shared hydraulics buffer to receive the hydraulic time step from the cache file and then proceed as usual. 

The sequential work flow could be implemented by setting the hydraulic variables for the leading and lagging steps equal to each other and having the calls into the shared buffer pass through and access the variables for the current step in the hydraulic solver. The work flow would be started in a single threaded configuration and the variables for the current hydraulic time step would be shared as they are now. The advantage of this approach is that the memory foot print at runtime of the modified algorithms would be nearly identical to the current implementation for the sequential work flow and only a modest increase is memory usage would be required for the multi-threaded work flow. 

### Runtime Settings

Three runtime configurations will be available to the EPANET user. The runtime configuration of each should thought through and presented to the user in a straight forward manner and made as easy to use as possible. The default cached work flow is already embodied in the organization of the software. The user can run the command line executable or use the toolkit run_epanet() to execute this work flow configuration. 

The sequential interleaved work flow requires the Toolkit API functions to be configured to step through the hydraulics and water quality simulations in a single thread. The hydraulic save flags and report save flags must also be configured properly or undefined behavior of the dll may occur. 

The new multi-threaded work flow will be presented to the user as a Toolkit API function similar to run_epanet(). The initial implementation will run the hydraulic and water quality simulations concurrently and return a report and binary output file. No other configuration will be required on the part of the user. 

The user needs to be able to understand the three work flows and the advantages and disadvantages of each. The cached work flow, allows the hydraulics to be cached to an intermediate file for reuse. Its advantage is that it provides reuse. The shared configuration eliminates caching of hydraulics in favor of sharing the results for the current hydraulics time step directly with the water quality solver. The toolkit can be configured for this work flow and it allows the user to access hydraulic and water quality variables at the end of the current water quality step programmatically via the toolkit api. It's advantage is that it allows access to results at runtime. The multi-threaded work flow will not provide reuse, or runtime access to results, it will be fast. 

So when you boil it down there are three options for handling hydraulics -- reuse, shared single-threaded, and shared multi-threaded.  


## Feature Design

It would be advantageous to design this feature such that, the epanet.dll did not have to be linked with a thread library. Is that even possible? I think this could work, if all the calls the producer and consumer threads need are added to the dll and are thread safe. Then the concurrent version of EPANET could be made available by linking the command line executable with a thread library and the epanet dll. 

One of the keys to making this feature work is the shared hydraulic buffer. It would be advantageous to refactor both the hydraulic and quality solvers to use a common buffer type. This would make swapping the leading buffer with the lagging buffer or passing calls made on one buffer through to the other buffer less complicated.  

- Provide a new Toolkit API function called run_concurrent() that fully encapsulates the hydraulic and water quality time step loops. 

- Preserve backwards compatibility with the sequential work flow and caching of hydraulics results. Convert water quality solver to operate using the hydraulics buffer. 

- Refactor hydraulics cache to load results directly into the hydraulics buffer. 

- Figure out time-stepping mechanism for multi-threaded work flow. 

- Evaluate rules and controls on the leading hydraulic step. No changes required at this time.  

- Refactor reporting mechanisms to use the hydraulics buffer containing the results for the lagging hydraulic step. 


## Recommended Task Breakdown 

- Refactor quality solver to use a hyd buffer instead of referencing the variables in the hydraulics solver directly

- Refactor hyd binary file so that it populates the hydraulics buffer 

- Implement "reuse" work flow and test code  

- Implement "shared" work flow for single threaded case and test code

- Implement "shared" work flow for multi-threaded case and test code
