__ryDraw__ wraps _Raphael_ and allows you to plot auto-scaled histograms:

![](http://www.rudyz.net/databases/attach_rudyz/TD/A0000000070BU5.png)

__Example__

<pre>
&lt;!DOCTYPE html&gt;
&lt;html&gt;

&lt;script type='text/javascript' src='rydraw.js'&gt;&lt;/script&gt;

&lt;script&gt;
function init(){
    var y=new Array();
    var c=new Array();
    for(var i=0;i&lt;14;i++){
        y[i]=20000000*Math.random()-5000000;
        c[i]=2000+i;
    }
    $("#foregrip").rygram({
        left:100,
        top:100,
        width:900,
        height:500,
        barwidth:40,
        values:y,
        captions:c,
        title:"Random",
        captionx:"Time",
        captiony:"Evaluation"
    });
}
&lt;/script&gt;

&lt;body onload="init()"&gt;

    &lt;div id="foregrip"&gt;&lt;/div&gt;

&lt;/body&gt;
&lt;/html&gt;
</pre>