__ryBox__ provides mask controls.

<code>$("#date").rydate({left:20, top:80});</code>

For dates, the default mode is DD/MM/YYYY.  
I you want to set the mode MM/DD/YYYY, go into "Ego" and set _Country_ as "United States of America".

![](http://www.rudyz.net/download/ego-usa.png)

<code>$("#number).rynumber({left:20, top:80, numdec:2});</code>

<code>$("#text).rytext({left:20, top:80});</code>

<code>$("#label).rylabel({left:20, top:80, caption:"Description"});</code>

<pre>
$("#list).rylist({left:20, top:80})
  .additem({caption:"Male", key:"M"})
  .additem({caption:"Female", key:"F"});
</pre>

<code>$("#check).rycheck({left:20, top:80});</code>
