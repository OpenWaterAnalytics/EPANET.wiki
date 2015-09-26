The Dynamic Results section of the binary [Output File](Output-File) contains the following set of data for each reporting period (the reporting time step is written to the Output File's [Prolog](Output-File---Prolog) section and the number of such steps is written to the [Epilog](Output-File---Epilog) section): 
Item 
 Type 
 Number of Bytes 
 
Demand at Each Node 
 Float 
 4*Nnodes 
 
Head (Grade) at Each Node 
 Float 
 4*Nnodes 
 
Pressure at Each Node 
 Float 
 4*Nnodes 
 
Water Quality at Each Node 
 Float 
 4*Nnodes 
 
Flow in Each Link 
(negative for reverse flow) 
 Float 
 4*Nlinks 
 
Velocity in Each Link 
 Float 
 4*Nlinks 
 
Headloss per 1000 Units of Length for Each Link 
(total head for pumps and head loss for valves) 
 Float 
 4*Nlinks 
 
Average Water Quality in Each Link 
 Float 
 4*Nlinks 
 
Status Code for Each Link 
· 0 = closed (max. head exceeded for pump)  
 
· 1 = temporarily closed  
 
· 2 = closed  
 
· 3 = open  
 
· 4 = active (partially open)  
 
· 5 = open (max. flow exceeded for pump)  
 
· 6 = open (flow setting not met for FCV)  
 
· 7 = open (pressure setting not met for PRV or PSV)  
 
 
 Float 
 4*Nlinks 

 
· Setting for Each Link Roughness coeff. for Pipes,  
 
· Speed for Pumps  
 
· Setting for Valves  
 
 
 Float 

 4*Nlinks 

 
Reaction Rate for Each Link (mass/L/day) 
 Float 
 4*Nlinks 
 
Friction Factor for Each Link 
 Float 
 4*Nlinks 
 