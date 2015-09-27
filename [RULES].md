**Purpose:** 

Defines rule-based controls which modify links based on a combination of conditions. 

**Format:** 

Each rule is a series of statements of the form: 

  `RULE` _ruleID_ <br>
  `IF` &nbsp; &nbsp; _condition_1_ <br>
  `AND` &nbsp; _condition_2_ <br>
  `OR` &nbsp; &nbsp; _condition_3_ <br>
  `AND` &nbsp; _condition_4_ <br>
  etc. <br>
  `THEN` _action_1_ <br>
  `AND` &nbsp; _action_2_ <br>
  etc. <br>
  `ELSE` _action_3_ <br>
  `AND` &nbsp; _action_4_ <br>
  etc. <br>
  `PRIORITY` _value_    <br>

where: <br>
_ruleID_ &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; = &nbsp; an ID label assigned to the rule    <br>
_conditon_n_ &nbsp; = &nbsp; a [condition clause](https://github.com/OpenWaterAnalytics/EPANET/wiki/Rule-Condition-Clauses)   <br>
_action_n_ &nbsp; &nbsp; &nbsp; = &nbsp; an [action clause](https://github.com/OpenWaterAnalytics/EPANET/wiki/Rule-Action-Clauses)    <br>
_priority_ &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;= &nbsp; a priority value (e.g., a number from 1 to 5)   <br> 
 
**Remarks:** 

1. Only the `RULE`, `IF` and `THEN` portions of a rule are required; the other portions are optional.  
2. When mixing `AND` and `OR` clauses, the `OR` operator has higher precedence than `AND`, i.e.,  
 &nbsp; &nbsp; &nbsp; IF A or B and C <br>
 is equivalent to  
 &nbsp; &nbsp; &nbsp; IF (A or B) and C. <br>
 If the interpretation was meant to be  
 &nbsp; &nbsp; &nbsp; IF A or (B and C)<br>
 then this can be expressed using two rules as in  
 &nbsp; &nbsp; &nbsp;  IF A THEN ...  <br>
 &nbsp; &nbsp; &nbsp;  IF B and C THEN ...  <br>
3. The `PRIORITY` value is used to determine which rule applies when two or more rules require that conflicting actions be taken on a link. A rule without a priority value always has a lower priority than one with a value. For two rules with the same priority value, the rule that appears first is given the higher priority.  
 
**Example:** 
```
[RULES] 
RULE 1 
IF   TANK   1 LEVEL ABOVE 19.1 
THEN PUMP 335 STATUS IS CLOSED 
AND  PIPE 330 STATUS IS OPEN 
RULE 2 
IF   SYSTEM CLOCKTIME >= 8 AM 
AND  SYSTEM CLOCKTIME < 6 PM 
AND  TANK 1 LEVEL BELOW 12 
THEN PUMP 335 STATUS IS OPEN 
RULE 3 
IF   SYSTEM CLOCKTIME >= 6 PM 
OR   SYSTEM CLOCKTIME < 8 AM 
AND  TANK 1 LEVEL BELOW 14 
THEN PUMP 335 STATUS IS OPEN 