A condition clause in a [Rule-Based Control](https://github.com/OpenWaterAnalytics/EPANET/wiki/%5BRULES%5D) takes the form of: 

_object id attribute relation value_    

where <br>
_object_ &nbsp; &nbsp; = &nbsp; a category of network object <br>
_id_ &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; = &nbsp; the object's ID label <br>
_attribute_ &nbsp;= &nbsp; an attribute or property of the object <br>
_relation_ &nbsp;&nbsp;= &nbsp; a relational operator <br>
_value_ &nbsp; &nbsp; &nbsp;= &nbsp; an attribute value     <br>

Some example conditional clauses are: <br>
```
  JUNCTION 23 PRESSURE > 20  
  TANK T200 FILLTIME BELOW 3.5  
  LINK 44 STATUS IS OPEN  
  SYSTEM DEMAND >= 1500  
  SYSTEM CLOCKTIME = 7:30 AM     
```
Objects can be any of the following keywords: 
```
  NODE       LINK  SYSTEM 
  JUNCTION   PIPE 
  RESERVOIR  PUMP 
  TANK       VALVE 
```
When `SYSTEM` is used in a condition no ID is supplied. 

The following attributes can be used with Node-type objects: 
```
  DEMAND 
  HEAD 
  PRESSURE 
```
The following attributes can be used with Tanks: 
```
  LEVEL 
  FILLTIME  (hours needed to fill a tank) 
  DRAINTIME (hours needed to empty a tank) 
```
These attributes can be used with Link-Type objects: 
```
  FLOW 
  STATUS  (OPEN, CLOSED, or ACTIVE) 
  SETTING (pump speed or valve setting) 
```
The `SYSTEM` object can use the following attributes: 
```
  DEMAND (total system demand) 
  TIME   (hours from the start of the simulation expressed 
```
either as a decimal number or in hours:minutes format) 
```
  CLOCKTIME (24-hour clock time with AM or PM appended) 
```
Relation operators consist of the following: 
```
  =   IS 
  <>  NOT 
  <   BELOW 
  >   ABOVE 
  <= 
  >= 
```