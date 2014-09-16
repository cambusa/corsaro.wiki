An __environ__ is a source of data: either a DBMS or a directory of file system.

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
