# Plsql Demo1

## Demo Description

This demo demonstrates several different directions in solving next programming task in Oracle PLSQL language.
### Task: Create stored procedure to return sub-strings from input string value. Sub-string delimiter must be input parameter. <br>
Task description: Stored procedure should have next input parameters: 
* STRING 
* DELIMITER //any symbol or string 
* STRING_NUMBER //number of substring to be returned

Example: <br>
STRING => ‘one,two,three’, STRING => ‘e’, STRING_NUMBER => null 
<br>
Output has to be: <br>‘on’ <br>‘,two,thr’ <br>‘’
<br>
If STRING_NUMBER => 2, <br>
output has to be: <br>‘,two,thr’ <br>
Note:Result cannot have following '' in result, except it is part between two last successive delimitersthe at the end of the input string.
<br>
<br>
Solution gives several procedures: One iterative that shreds input string by delimiter string, by null or integer index parameter. Another procedure that resursivelly solves same task. Third procedure in the solution result returns as table or variable array type that contains the list of shredded parts.
<br>
## Solution in Oracle PL/SQL procedural language of the database server:

Start in SQLPlus sql, as connected user user with create packaga/procedure privilege, script file (by typing _@file.sql_ or _start file.sql_):
* Solution1.sql

Test results can be viewed in result spool file:
* Solution1_test_output_v2.sql


MV




