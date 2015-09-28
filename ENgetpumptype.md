**Declaration:**

``` C
int ENgetpumptype(int index, int *type)
```

**Description**:

Retrieves the type of a pump for specific link index.

**Arguments:**
* _index_: index of pump in list of links
* _type_:  Pump type (see below)

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes)

**Notes:**
Pump type can be one of the following:

|Constant|Value|Description|
|--------|:-----:|-----------|
|EN_CONST_HP|0|constant horsepower|
|EN_POWER_FUNC|1|power function|
|EN_CUSTOM|2|user-defined custom curve|

**See Also:**