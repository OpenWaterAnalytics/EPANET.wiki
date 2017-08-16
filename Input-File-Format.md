The EPANET Toolkit works with an input text file that describes the pipe network being analyzed. The file is organized by sections where each section begins with a keyword enclosed in brackets. The various keywords are listed below. Click on a section to see the format of the data it contains. 

|Network Components|System Operation|Water Quality|Options & Reporting|
|:----------------:|:--------------:|:-----------:|:-----------------:|
|[[TITLE](%5BTITLE%5D)]|[[CURVES](%5BCURVES%5D)]|[[QUALITY](%5BQUALITY%5D)]|[[OPTIONS](%5BOPTIONS%5D)]|
|[[JUNCTIONS](%5BJUNCTIONS%5D)]|[[PATTERNS](%5BPATTERNS%5D)]|[[REACTIONS](%5BREACTIONS%5D)]|[[TIMES](%5BTIMES%5D)]|
|[[RESERVOIRS](%5BRESERVOIRS%5D)]|[[ENERGY](%5BENERGY%5D)]|[[SOURCES](%5BSOURCES%5D)]|[[REPORT](%5BREPORT%5D)]|
|[[TANKS](%5BTANKS%5D)]|[[STATUS](%5BSTATUS%5D)]|[[MIXING](%5BMIXING%5D)]|
|[[PIPES](%5BPIPES%5D)]|[[CONTROLS](%5BCONTROLS%5D)]|
|[[PUMPS](%5BPUMPS%5D)]|[[RULES](%5BRULES%5D)]|
|[[VALVES](%5BVALVES%5D)]|[[DEMANDS](%5BDEMANDS%5D)]|
|[[EMITTERS](%5BEMITTERS%5D)]|
    
The order of sections is not important. However, whenever a node or link is referred to in a section it must have already been defined in the [JUNCTIONS], [RESERVOIRS], [TANKS], [PIPES], [PUMPS], or [VALVES] sections. Thus it is recommended that these sections be placed first.

Each section can contain one or more lines of data. Blank lines can appear anywhere in the file and the semicolon (;) can be used to indicate that what follows on the line is a comment, not data. A maximum of 255 characters can appear on a line.

The ID labels used to identify nodes, links, curves and patterns can be any combination of up to 31 characters and numbers.