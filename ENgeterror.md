**Declaration:** 

``` C
int ENgeterror( int errcode, char* errmsg, int nchar ) 
```
 
**Description:** Retrieves the text of the message associated with a particular error or warning code. 

**Arguments:**
 * _errcode:_ &nbsp;error or warning code 
 * _errmsg:_ &nbsp;&nbsp;text of the error or warning message for _errcode_ 
 * _nchar:_ &nbsp;&nbsp;&nbsp;&nbsp;maximum number of characters that _errmsg_ can hold 

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes).
 
**Notes:** Error message strings should be at least 80 characters in length.  