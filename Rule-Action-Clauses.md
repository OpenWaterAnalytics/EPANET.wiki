An action clause in a [Rule-Based Control](https://github.com/OpenWaterAnalytics/EPANET/wiki/%5BRULES%5D) takes the form of: 

&nbsp; &nbsp; _object_ _id_ STATUS/SETTING IS _value_ 

where <br>
_object_ &nbsp; = &nbsp; LINK, PIPE, PUMP, or VALVE keyword    
_id_ &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; = &nbsp; the object's ID label    
_value_ &nbsp; &nbsp;= &nbsp; a status condition (OPEN or CLOSED), pump speed setting, or valve setting    
  
Some example action clauses are: 
```
  LINK 23 STATUS IS CLOSED 
  PUMP P100 SETTING IS 1.5  
  VALVE 123 SETTING IS 90  
```
See the notes for the [[STATUS](https://github.com/OpenWaterAnalytics/EPANET/wiki/%5BSTATUS%5D)] section for conventions used in specifying link status and setting, particularly for control valves. 
