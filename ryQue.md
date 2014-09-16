The module __ryQue__ (/riki/) implements the __L.A.D.__ protocol.

It provides both a tough list which can contain hundreds of thousands of records:

![](http://www.rudyz.net/download/rygrid.png)

and a global __RYQUE__ to query the database on the client side

<pre>

RYQUE.query({
    sql:"SELECT BOWID,CONSISTENCY FROM QVARROWS WHERE SYSID='"+d+"'",
    ready:function(v){
        try{
            currconsistency=parseInt(v[0]["CONSISTENCY"]);
            ...
        }catch(e){}
    } 
});

</pre>