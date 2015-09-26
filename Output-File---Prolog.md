The **Prolog** section of the binary [Output File](Output-File) contains the following data: 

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
|Index of Node for Source Tracing|Integer|4|
|Flow Units Option|Integer|4|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 = cubic feet/second|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 = gallons/minute|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 = million gallons/day|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3 = Imperial million gallons/day|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4 = acre-ft/day|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5 = liters/second|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6 = liters/minute|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7 = megaliters/day|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8 = cubic meters/hour|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9 = cubic meters/day|||
|Pressure Units Option|Integer|4|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 = pounds/square inch|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 = meters|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 = kiloPascals|||
Time Statistics Flag|Integer|4|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 = none (report time series)|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 = report time-averaged values|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 = report minimum values|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3 = report maximum values|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4 = report ranges|||
|Reporting Start Time (seconds)|Integer|4|
|Reporting Time Step (seconds)|Integer|4 |
|Simulation Duration (seconds)|Integer|4|
|Problem Title (1st line)|Char|80|
|Problem Title (2nd line)|Char|80|
|Problem Title (3rd line)|Char|80|
|Name of Input File|Char|260|
|Name of Report File|Char|260|
|Name of Chemical|Char|32|
|Chemical Concentration Units|Char|32|
|ID String of Each Node|Char|32*Nnodes|
|ID String of Each Link|Char|32*Nlinks|
|Index of Head Node of Each Link|Integer|4*Nlinks|
|Index of Tail Node of Each Link|Integer|4*Nlinks|
|Type Code of Each Link|Integer|4*Nlinks|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 = Pipe with CV|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 = Pipe|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 = Pump|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3 = PRV|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4 = PSV|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5 = PBV|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6 = FCV|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7 = TCV|||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8 = GPV|||
|Node Index of Each Tank|Integer|4*Ntanks|
|Cross-Sectional Area of Each Tank|Float|4*Ntanks|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(value of 0 denotes a Reservoir)|||
|Elevation of Each Node|Float|4*Nnodes|
|Length of Each Link|Float|4*Nlinks|
|Diameter of Each Link|Float|4*Nlinks|