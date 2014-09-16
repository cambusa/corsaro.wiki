The __ryBabel__ component provides the multilingual support.

<pre>

$.post("rybabel/rybabel.php", 
    {
        "lang":"english",
        "codes":"MSG_ROWNOTSAVE|SET_TAB_MAINTENANCE"
    },
    function(d){
        ...
    }
);

</pre>

This feature is wrapped into __RYBOX__ component.
