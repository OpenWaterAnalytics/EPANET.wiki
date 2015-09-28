**Declaration:**

``` C
int ENclose(void)
```

**Description**: Closes down the Toolkit system (including all files being processed).

**Returns:** Returns an [error code](https://github.com/OpenWaterAnalytics/EPANET/wiki/Error-Codes)

**Notes:**
ENclose must be called when all processing has been completed, even if an error condition was encountered.

**See Also:** [ENopen](https://github.com/OpenWaterAnalytics/EPANET/wiki/ENopen)