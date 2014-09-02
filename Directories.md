Each installation consists of four basic directories: apps, cambusa, customize, databases.

***

__Cambusa__

_Cambusa_ is the framework: a collection of components, some of the author, other third-party.

The subdirectories _mathjax_ and _mpdf_ have been left empty to make the installation light: get them on

[MathJax](http://docs.mathjax.org/en/latest/installation.html)

[mPdf](http://www.mpdf1.com/mpdf/index.php?page=Download)

***

__Apps__

_Apps_ includes the applications that rely on Cambusa. Currently only contains the application _Corsaro_.

***

__Customize__

_Customize_  is the directory that relates to parameter settings, customizations, options, ...

In particular, it contains the menu associated with the expected roles in the authentication service Ego:<br>
<code>\customize\corsaro\rudder\...</code>.

***

__Databases__

This directory is the unique one that can be localized otherwise:<br>
in the file <code>\cambusa\sysconfig.php</code> set the parameter <code>$path_databases</code> for example<br>
<code>$path_databases="D:/WebData/databases/";</code>

An important subdirectory is <code>_environs</code> that contains the file descriptors of the connections to databases or the positioning of the directory in the file system.

Other important subdirectory is <code>_maestro</code> that contains the structure descriptors of the databases.

