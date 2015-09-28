|**TASK**|**FUNCTION**|
|----|--------|
|Running a complete "command line style" simulation|[ENepanet](ENepanet)|
|||
|Opening and closing the EPANET Toolkit system|[ENopen](ENopen)|
||[ENclose](ENclose)|
|||
|Retrieving information about network nodes|[ENgetnodeindex](ENgetnodeindex)|
||[ENgetnodeid](ENgetnodeid)|
||[ENgetnodetype](ENgetnodetype)|
||[ENgetnodevalue](ENgetnodevalue)|
|||
|Retrieving information about network links|[ENgetlinkindex](ENgetlinkindex)|
||[ENgetlinkid](ENgetlinkid)|
||[ENgetlinktype](ENgetlinktype)|
||[ENgetlinknodes](ENgetlinknodes)|
||[ENgetlinkvalue](ENgetlinkvalue)|
|||
|Retrieving information about time patterns|[ENgetpatternid](ENgetpatternid)|
||[ENgetpatternindex](ENgetpatternindex)|
||[ENgetpatternlen](ENgetpatternlen)|
||[ENgetpatternvalue](ENgetpatternvalue)|
|||
|Retrieving other network information|[ENgetcontrol](ENgetcontrol)|
||[ENgetqualtype](ENgetqualtype)|
||[ENgetoption](ENgetoption)|
|||
|Setting new values for network parameters|[ENsetcontrol](ENsetcontrol)|
||[ENsetnodevalue](ENsetnodevalue)|
||[ENsetlinkvalue](ENsetlinkvalue)|
||[ENaddpattern](ENaddpattern)|
||[ENsetpattern](ENsetpattern)|
||[ENsetpatternvalue](ENsetpatternvalue)|
||[ENsetqualtype](ENsetqualtype)|
||[ENsettimeparam](ENsettimeparam)|
||[ENsetoption](ENsetoption)|
|||
|Saving and using hydraulic analysis results files|[ENsavehydfile](ENsavehydfile)|
||[ENusehydfile](ENusehydfile)|
|||
|Running a hydraulic analysis|[ENsolveH](ENsolveH)|
||[ENopenH](ENopenH)|
||[ENinitH](ENinitH)|
||[ENrunH](ENrunH)|
||[ENnextH](ENnextH)|
||[ENcloseH](ENcloseH)|
|||
|Running a water quality analysis|[ENsolveQ](ENsolveQ)|
||ENopenQ|
||ENinitQ|
||ENrunQ|
||ENnextQ|
||ENstepQ|
||ENcloseQ|
|||
|Generating an output report|ENsaveH|
||ENsaveinpfile|
||ENreport|
||ENresetreport|
||ENsetreport|
||ENsetstatusreport|
||ENgeterror|
||ENwriteline|