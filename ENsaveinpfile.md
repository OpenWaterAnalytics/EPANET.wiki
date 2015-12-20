**Declaration:**

``` C
int ENsaveinpfile( char* fname ) 
```

**Description:** Writes all current network input data to a file using the format of an EPANET [input file](input file).  

**Arguments:**
  
* _fname_: name of the file where data is saved. 

**Returns:** returns an [error code](Error-Codes).

**Notes:** The data saved reflect any changes made by calls to the ENsetxxx family of functions since EPANET data was first loaded using [ENopen](ENopen).  
