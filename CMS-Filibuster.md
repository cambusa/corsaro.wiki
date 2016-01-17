It is a WYSIWYM Content Management System based on two concepts: conteiners (the children of a site) and contents (unstructured pages).

To get started, I suggest to import the template

<code>_master/customize/_library/flb_simple.qvr</code>

using the function under

<code>Maintenance \ Options \ Imports \ Upload files</code>

Important: once done, go to

<code>Filibuster \ Sites</code>

Select the site, go to <code>Context</code> and then set the name (Identifier): e.g. <code>rudyz</code>.

## List of extra-settings

"flb-align":"[!RIGHT]"

"flb-backcolor":

"flb-background":

"flb-backimage":

"flb-bordercolor":

"flb-font":

"flb-embedfont":

"flb-googlefont":

"flb-gradient-x":

"flb-gradient-y":

"flb-height":

"flb-left":"[!LEFTAFTER(containername)]+offsetx"

"flb-left":"[!SHEETLEFT]"

"flb-opacity":

"flb-overflow-x":

"flb-overflow-y":

"flb-overflow":

"flb-padding":

"flb-padding-top":

"flb-padding-right":

"flb-padding-bottom":

"flb-padding-left":

"flb-parent":

"flb-radius":

"flb-shadow":

"flb-thick":

"flb-top":"[!TOPAFTER(containername)]+offsety"

"flb-width":"[!SHEETLEFT]"

"flb-width":"[!PARENTWIDTH]"

"flb-width":"[!PAGEWIDTH]"

## Default page

To set the default page, open the file

<code>apps/corsaro/config.php</code>

and update the parameters

<code>$filibuster_environ="demo";</code>  
<code>$filibuster_site="rudyz";</code>

## Example of dropdown menu

In a page of type "HTML", insert this content:

<pre>
&lt;div id="foregrip"&gt;&lt;/div&gt;
&lt;script&gt;
FLB.dropdown({
    "root":"foregrip",
    "width":150,
    "padding":2,
    "skip":0,
    "tree":[
          ["Animals", [
                ["Lions", "A0000001L901N3"],
                ["Tigers", "http://www.github.com"]
             ]
          ],
          ["City", [
                ["Milan", [
                          ["Cusano Milanino", "http://en.wikipedia.org/wiki/Cusano_Milanino"],
                          ["Paderno Dugano", "A0000001L901N4"]
                      ]
                ],
                ["London", "A0000001L901N4"],
                ["New York", "A0000001L901N5"]
             ]
          ]
    ]
});
&lt;/script&gt;
</pre>

## Gallery

A page of type "Gallery" creates a collage by attachments of downstream-related pages.

By default it would look like this

![](https://github.com/cambusa/corsaro/blob/master/rammstein01.png)
 
but inserting the following statement as script of the container

<code>FLB.gallery({"outer":1, "frame":"transparent", "spacing":10, "inner":1, "rotateY":20})</code>

it would look like this

![](https://github.com/cambusa/corsaro/blob/master/rammstein02.png)
 
