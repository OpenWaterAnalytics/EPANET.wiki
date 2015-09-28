**ENgetheadcurve**

``` C
int ENgetheadcurve(int index, char *id)
```

**Description**: retrieves ID of a head curve for specific link index

**Arguments:**
* _index_: index of pump in list of links
* _id_:  head curve ID

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes)

**Notes:**
_id_ must be able to hold MAXID (32) characters

**See Also:**