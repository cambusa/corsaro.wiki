To obviate the differences between SQL dialects it's possible to use open formulas.

For example, formula __[:DATE(DATEREG, 5DAYS)]__ will be replaced by __DATEADD(DAY,5,DATEREG)__ using _SQLServer_ and by __ADDDATE(DATEREG, INTERVAL 5 DAY)__ using _MySQL_.

<table>
<tr><td>[:SYSID]</td><td>is replaced by a unique system identifier</td></tr>
<tr><td>[:DATE(value, add unit)]</td><td>formula for a date</td></tr>
<tr><td>[:TIME(value, add unit)]</td><td>formula for a timestamp</td></tr>
<tr><td>[:TODAY()]</td><td>SQL expression for today</td></tr>
<tr><td>[:NOW()]</td><td>SQL expression for present moment</td></tr>
<tr><td>[:UPPER(text)]</td><td>useful for case insensitive searches</td></tr>
<tr><td>[:BOOL(bvalue)]</td><td>normalizes true/false value</td></tr>
<tr><td>[:ZEROLEN(field)]</td><td>Oracle: field=''&nbsp;&nbsp;&nbsp;===>&nbsp;&nbsp;&nbsp;field IS NULL</td></tr>
<tr><td>[:NOTEMPTY(field)]</td><td>Oracle: field&lt;&gt;''&nbsp;&nbsp;&nbsp;===>&nbsp;&nbsp;&nbsp;NOT field IS NULL</td></tr>
<tr><td>[:SETEMPTY(field)]</td><td>Oracle: SET field=''&nbsp;&nbsp;&nbsp;===>&nbsp;&nbsp;&nbsp;SET field=NULL</td></tr>
<tr><td>[:LENGTH(field)]</td><td>String length</td></tr>
<tr><td>[:SUBSTR(field, begin, length)]</td><td>Substring</td></tr>
<tr><td>[:RIGHT(field, numchar)]</td><td>Right character of a string</td></tr>
<tr><td>[:DATETOSTR(field)]</td><td>Convert date to string</td></tr>
<tr><td>[:TIMETOSTR(field)]</td><td>Convert datetime to string</td></tr>
<tr><td>[:NUMTOSTR(field, dec)]</td><td>Convert number to string</td></tr>
<tr><td>[:STRTONUM(text)]</td><td>Convert numeric string to number</td></tr>
<tr><td>[:CONCAT(text1, text2, ...)]</td><td>Sum of strings</td></tr>
</table>

Also the "DALMOS" clauses subsist:  
<code>SELECT {AS:TOP 1} * FROM QVOBJECTS WHERE TYPOLOGYID='A00000000001' {LM:LIMIT 1}{O: AND ROWNUM=1}{D:FETCH FIRST 1 ROWS ONLY}</code>

which means:  
{D:<_expr_>} is replaced with <_expr_> for DB2, otherwise with blank value.  
{A:<_expr_>} is replaced with <_expr_> for Access, otherwise with blank value.  
{L:<_expr_>} is replaced with <_expr_> for SQLite, otherwise with blank value.  
{M:<_expr_>} is replaced with <_expr_> for MySQL, otherwise with blank value.  
{O:<_expr_>} is replaced with <_expr_> for Oracle, otherwise with blank value.  
{S:<_expr_>} is replaced with <_expr_> for SQLServer, otherwise with blank value.

The preprocessing is recursive.

