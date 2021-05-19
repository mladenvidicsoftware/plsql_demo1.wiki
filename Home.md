# Plsql Demo1

## Demo Description

This demo demonstrates several different directions in solving next programming task in Oracle PLSQL language.
### Task description: Create stored procedure(s) that return shredded sub-strings from input string value delimited by character or string. 
Sub-string delimiter must be input parameter. <br><br>
Stored procedure should have next input parameters: 
* STRING 
* DELIMITER //any symbol or string 
* STRING_NUMBER //number of substring to be returned

Example: <br> STRING => ‘one,two,three’, <br> STRING => ‘e’, <br> STRING_NUMBER => null 
<br>
Output has to be: <br>‘on’ <br>‘,two,thr’ <br>‘’
<br>
If STRING_NUMBER => 2, <br> output has to be: <br>‘,two,thr’ <br>
<br> Note:Results cannot have following '' in result, except it is part between two last successive delimiters at the end of the input string.
<br>
<br>
Solution gives several procedures: 
1. One iterative that shreds input string by delimiter string, by null or integer index parameter. 
1. Another procedure that recursively solves same task. 
1. Third solution is the PL/SQL function that returns result as variable array type or table that contains the list of shredded parts. This option is usable in programming more complex systems with queries that needs this set of delimited sub-strings by some dedicated delimiter character or string.

<br>
## Solution in PL/SQL procedural and object-oriented programming language of the Oracle database server:

Step 1. Start SQLPlus and connect as an user user with _create procedure_ privilege. Start script file _Solution1.sql_ (by typing **_@Solution1.sql_** or **_start Solution1.sql_**).

Test results can be viewed in spool log file **_Solution1_test_output_v2.sql_** .

## LICENCE: 
The licensing rules from the 'license.txt' or '..\license.txt' file apply to this file, solution and its parts.

MV




