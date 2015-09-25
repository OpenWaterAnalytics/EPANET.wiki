This example shows how simple it is for the Toolkit to provide a network analysis engine for other applications. There are three steps that the application would need to take: 

1. Write distribution system data to an EPANET-formatted Input file (see [Input File Format](Input-File-Format)).
2. Call the [ENepanet](ENepanet) function, supplying the name of the EPANET input file, the name of a Report file where status and error messages are written, and the name of a binary Output file which will contain analysis results.
3. Access the output file to display desired analysis results (see [Output File Format](Output-File-Format)) in the application.