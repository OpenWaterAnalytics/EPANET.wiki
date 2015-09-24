The **Hydraulics file** is an unformatted binary file used to store the results of a hydraulic analysis. Results for all time periods are stored, including those at intermediate times when special hydraulic events occur (e.g., pumps and tanks opening or closing because control conditions have been satisfied). 

Normally it is a temporary file that is deleted after the [ENclose](ENclose) function is called. However, it will be saved if the [ENsavehydfile](ENsavehydfile) function is called.

Likewise, a previously saved Hydraulics file can be used if the command HYDRAULICS USE _filename_ appears in the [OPTIONS] section of the [input file](Input-File), or if the [ENusehydfile](ENusehydfile) function is called. 

When the Toolkit function [ENsolveH](ENsolveH) is used to make a hydraulic analysis, results are automatically saved to the Hydraulics file. When the [ENinitH](ENinitH) - [ENrunH](ENrunH) - [ENnextH](ENnextH) set of functions is used, the _saveflag_ argument to [ENinitH](ENinitH) determines whether results are saved or not. The need to save hydraulic results is application-dependent. They must always be saved to the Hydraulics file if a water quality analysis will follow.