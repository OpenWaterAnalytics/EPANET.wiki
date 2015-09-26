The **Prolog** section of the binary [Output](Output-File) File contains the following data: 

|Item|Type|# of Bytes|
|----|----|:----------:|
|Magic Number ( = 516114521)|Integer|4|
|Version ( = 200)|Integer|4|
|Number of Nodes (Junctions + Reservoirs + Tanks)|Integer|4|
|Number of Reservoirs & Tanks|Integer|4|
|Number of Links (Pipes + Pumps + Valves)|Integer|4|
|Number of Pumps|Integer|4|
|Number of Valves|Integer|4|
|Water Quality Option|Integer|4|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 = none|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 = chemical|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 = age|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3 = source trace|||

 
Index of Node for Source Tracing 
 Integer 
 4 
 
Flow Units Option 
0 = cubic feet/second 
1 = gallons/minute 
2 = million gallons/day 
3 = Imperial million gallons/day 
4 = acre-ft/day 
5 = liters/second 
6 = liters/minute 
7 = megaliters/day 
8 = cubic meters/hour 
9 = cubic meters/day 
 Integer 

 4 

 
Pressure Units Option 
0 = pounds/square inch 
1 = meters 
2 = kiloPascals 
 Integer 
 4 

 
Time Statistics Flag 
0 = none (report time series) 
1 = report time-averaged values 
2 = report minimum values 
3 = report maximum values 
4 = report ranges 
 Integer 
 4 

 
Reporting Start Time (seconds) 
 Integer 
 4 
 
Reporting Time Step (seconds) 
 Integer 
 4 
 
Simulation Duration (seconds) 
 Integer 
 4 
 
Problem Title (1st line) 
 Char 
 80 
 
Problem Title (2nd line) 
 Char 
 80 
 
Problem Title (3rd line) 
 Char 
 80 
 
Name of Input File 
 Char 
 260 
 
Name of Report File 
 Char 
 260 
 
Name of Chemical 
 Char 
 32 
 
Chemical Concentration Units 
 Char 
 32 
 
ID String of Each Node 
 Char 
 32*Nnodes 
 
ID String of Each Link 
 Char 
 32*Nlinks 
 
Index of Head Node of Each Link 
 Integer 
 4*Nlinks 
 
Index of Tail Node of Each Link 
 Integer 
 4*Nlinks 
 
Type Code of Each Link 
0 = Pipe with CV 
1 = Pipe 
2 = Pump 
3 = PRV 
4 = PSV 
5 = PBV 
6 = FCV 
7 = TCV 
8 = GPV 
 Integer 
 4*Nlinks 

 
Node Index of Each Tank 
 Integer 
 4*Ntanks 
 
Cross-Sectional Area of Each Tank 
(value of 0 denotes a Reservoir) 

 Float 
 4*Ntanks 

 
Elevation of Each Node 
 Float 
 4*Nnodes 
 
Length of Each Link 
 Float 
 4*Nlinks 
 
Diameter of Each Link 
 Float 
 4*Nlinks  