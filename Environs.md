An __environ__ is a source of data: either a DBMS or a directory of file system.

The descriptor are under <code>/databases/_environs</code> directory.

### SQLite

An example of connection to SQLite database:

<pre>
&lt;?php 

$env_maestro="acme.json";
$env_monad=true;
$env_ego=true;
$env_quiver=true;
$env_provider="sqlite";
$env_strconn=$path_databases."demo/acme.sqlite";
$env_user="";
$env_password="";
$env_lenid=14;

?&gt;
</pre>

### MySQL

An example of connection to MySQL database:

<pre>
&lt;?php 

$env_maestro="acme.json";
$env_monad=true;
$env_ego=true;
$env_quiver=true;
$env_provider="mysql";
$env_strconn="acme";
$env_host="localhost";
$env_user="root";
$env_password="";
$env_lenid=14;

?&gt;
</pre>

### SQL Server

An example of connection to MSSQL database:

<pre>
&lt;?php 

$env_maestro="acme.json";
$env_monad=true;
$env_ego=true;
$env_quiver=true;
$env_provider="sqlserver";
$env_strconn="Driver={SQL Server Native Client 11.0};Server=DEV\\SQLEXPRESS;Database=acme;";
$env_user="faustroll";
$env_password="";
$env_lenid=14;

?&gt;
</pre>

### Oracle

An example of connection to Oracle database:

<pre>
&lt;?php 

$env_maestro="acme.json";
$env_monad=true;
$env_ego=true;
$env_quiver=true;
$env_provider="oracle";
$env_strconn="localhost/xe";
$env_user="system";
$env_password="opensesame";
$env_lenid=14;

?&gt;
</pre>

### DB2

An example of connection to DB2 database:

<pre>
&lt;?php 

$env_maestro="acme.json";
$env_monad=true;
$env_ego=true;
$env_quiver=true;
$env_provider="db2odbc";
$env_strconn="DRIVER={IBM DB2 ODBC DRIVER - DB2COPY1};DATABASE=SAMPLE;HOSTNAME=DEV;PORT=50000;PROTOCOL=TCPIP;";
$env_user="db2admin";
$env_password="opensesame";
$env_lenid=14;

?&gt;
</pre>

### File System

An example of connection to a directory:

<pre>
&lt;?php 

$env_maestro="cambusa/rybabel.json";
$env_monad=true;
$env_provider="sqlite";
$env_strconn=$path_databases."rybabel/english.sqlite";
$env_user="";
$env_password="";
$env_lenid=14;

?&gt;
</pre>
