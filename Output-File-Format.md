The Toolkit uses an unformatted binary output file to store both hydraulic and water quality results at uniform reporting intervals. Data written to the file is either 4-byte integers, 4-byte floats, or fixed-size strings whose size is a multiple of 4 bytes. This allows the file to be divided conveniently into 4-byte records. The file consists of four sections of the following sizes in bytes: 

|**Section**|**Size in Bytes**|
|-------|-------------|
|[Prolog](Output-File---Prolog)|884 + 36*Nnodes + 52*Nlinks + 8*Ntanks|
|[Energy Use](Output-File---Energy-Use)|28*Npumps + 4|
|[Dynamic Results](Output-File---Dynamic-Results)|(16*Nnodes + 32*Nlinks)*Nperiods|
|[Epilog](Output-File---Epilog)|28|
 
    
**Where:**

|||
|---|---|
|Nnodes|= number of nodes (junctions + reservoirs + tanks)|
|Nlinks|= number of links (pipes + pumps + valves)|
|Ntanks|= number of tanks and reservoirs|
|Npumps|= number of pumps|
|Nperiods|= number of reporting periods|
    
And all of these counts are themselves written to the file's prolog or epilog sections.