## Enhancements
- Provides a full set of functions to set and retrieve values for all parameters contained in a network model.
- Allows networks to be built completely from function calls instead of from an input file.
- Allows multiple projects to be analyzed in parallel in a thread-safe manner.
- Adds the ability to use pressure dependent demands in hydraulic analyses.
- Includes additional hydraulic convergence criteria to produce more accurate results.
- Uses a more rigorous approach to address low and zero flow conditions.
- Produces solutions with improved water quality mass balances.
- Achieves faster run times for hydraulic analyses.

## New Functions

A duplicate set of API functions has been provided that allow multiple EPANET projects to be analyzed concurrently in a thread-safe manner. These functions maintain the same name as the original but use a `EN_` prefix instead of `EN` and their first argument is a handle that identifies the particular project being analyzed. The table below identifies the new thread-safe functions added to the 2.2 API. Aside from `EN_createproject` and `EN_deleteproject`, each `EN_` function has an equivalent `EN` counterpart.
 
|Function|Description|
|--------|-----------|
|`EN_createproject` | Creates a new EPANET project |
|`EN_deleteproject` | Deletes an EPANET project |
|`EN_init`|Initializes an EPANET project|
|`EN_setflowunits`|Sets the project's flow units|
|`EN_addnode`|Adds a new node to a project|
|`EN_addlink`|Adds a new link to a project|
|`EN_addcontrol`|Adds a new simple control to a project|
|`EN_addrule`|Adds a new control rule to a project|
|`EN_deletenode`|Deletes a node from the project|
|`EN_deletelink`|Deletes a link from the project|
|`EN_deletepattern`|Deletes a time pattern from the project|
|`EN_deletecurve`|Deletes a data curve from the project|
|`EN_deletecontrol`|Deletes a simple control from the project|
|`EN_deleterule`|Deletes a rule-based control from the project|
|`EN_setnodeid`|Changes the ID name for a node|
|`EN_setjuncdata` |Sets values for a junction's parameters |
|`EN_settankdata` |Sets values for a tank's parameters| 
|`EN_setlinkid`|Changes the ID name for a link|
|`EN_setlinknodes`|Sets a link's start- and end-nodes|
|`EN_setlinktype`|Changes the type of a specific link|
|`EN_setpipedata`|Sets values for a pipe's parameters|
|`EN_getdemandmodel`|Retrieves the type of demand model in use |
|`EN_setdemandmodel`|Sets the type of demand model to use|
|`EN_adddemand`|Adds a new demand category to a node|
|`EN_deletedemand`|Deletes a demand category from a node|
|`EN_getdemandindex`|Finds a demand category's index given its name|
|`EN_getdemandname`|Gets the name of a node's demand category|
|`EN_setdemandname`|Sets the name of a node's demand category|
|`EN_setdemandpattern`|Assigns a time pattern to a node's demand category |
|`EN_setpatternid`|Changes the ID name of a time pattern|
|`EN_setcurveid`|Changes the ID name of a data curve|
|`EN_getcurvetype`|Gets a curve's type|
|`EN_setheadcurveindex`|Sets the index of a head curve used by a pump |
|`EN_getruleinfo`|Gets the number of elements in a rule-based control |
|`EN_getruleid` | Gets the name assigned to a rule-based control |
|`EN_getpremise`|Gets the contents of a premise in a rule-based control|
|`EN_setpremise`|Sets the contents of a premise in a rule-based control|
|`EN_setpremiseindex`|Sets the index of an object in a premise of a rule-based control|
|`EN_setpremisestatus`|Sets the status of an object in a premise of a rule-based control|
|`EN_setpremisevalue`|Sets the value of a property in a premise of a rule-based control|
|`EN_getthenaction`|Gets the contents of a THEN action in a rule-based control|
|`EN_setthenaction`|Sets the contents of a THEN action in a rule-based control|
|`EN_getelseaction`|Gets the contents of an ELSE action in a rule-based control|
|`EN_setelseaction`|Sets the contents of an ELSE action in a rule-based control|
|`EN_setrulepriority`|Sets the priority of a rule-based control|
|`EN_gettitle` |Gets a project's title |
|`EN_settitle` |Sets a project's title |
|`EN_getcomment` |Gets the descriptive comment assigned to an object|
|`EN_setcomment` |Assigns a descriptive comment to an object|
|`EN_clearreport` |Clears the contents of a project's report file |
|`EN_copyreport` | Copies the contents of a project's report file |


## New API Constants

### Link value types:
- `EN_PUMP_STATE`
- `EN_PUMP_EFFIC`
- `EN_PUMP_POWER`
- `EN_PUMP_HCURVE`
- `EN_PUMP_ECURVE`
- `EN_PUMP_ECOST`
- `EN_PUMP_EPAT`

### Count types:
 - `EN_RULECOUNT`

### Head loss formula:
 - `EN_HW`
 - `EN_DW`
 - `EN_CM`

### Hydraulic option types:
 - `EN_HEADERROR`
 - `EN_FLOWCHANGE`
 - `EN_HEADLOSSFORM`
 - `EN_GLOBALEFFIC`
 - `EN_GLOBALPRICE`
 - `EN_GLOBALPATTERN`
 - `EN_DEMANDCHARGE`
 - `EN_SP_GRAVITY`
 - `EN_SP_VISCOS`
 - `EN_EXTRA_ITER`
 - `EN_CHECKFREQ`
 - `EN_MAXCHECK`
 - `EN_DAMPLIMIT`

### Quality option types:
- `EN_SP_DIFFUS`
 - `EN_BULKORDER`
 - `EN_WALLORDER`
 - `EN_TANKORDER`
 - `EN_CONCENLIMIT`
 
### Simulation statistic types:
 - `EN_MAXHEADERROR`
 - `EN_MAXFLOWCHANGE`
 - `EN_MASSBALANCE`

### Action code types:
 - `EN_UNCONDITIONAL`
 - `EN_CONDITIONAL`

### Curve types:
 - `EN_VOLUME_CURVE`
 - `EN_PUMP_CURVE`
 - `EN_EFFIC_CURVE`
 - `EN_HLOSS_CURVE`
 - `EN_GENERIC_CURVE`

### Demand model types:
 - `EN_DDA`
 - `EN_PDA`

