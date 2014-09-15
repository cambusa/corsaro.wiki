It is a WYSIWYM Content Management System based on two concepts: conteiners (the children of a site) and contents (unstructured pages).

To get started, I suggest to import the template

<code>_master/customize/_library/filibuster.qvr</code>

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
