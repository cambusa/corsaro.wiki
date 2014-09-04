## Vampire Locates and Acquires Data

From a tree of regular expressions, __VLAD__ parses a text file and extracts structured data populating a container named __$BLOOD__. Regular expressions and criteria for extracting data are in a file descriptor related to the file format.

For example, here is a descriptor for acquiring the _CBI_ format (italian remote banking format):

{   
&nbsp;&nbsp;"root":{  
&nbsp;&nbsp;&nbsp;&nbsp;"match":"^ 61",  
&nbsp;&nbsp;&nbsp;&nbsp;"matchtype":"B",  
&nbsp;&nbsp;&nbsp;&nbsp;"reset":"0",  
&nbsp;&nbsp;&nbsp;&nbsp;"levels":{  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"testata":{  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"match":"^ 61(.{7}).{42}(.{5}).{5}(.{12})(.{3})(.{6})(.)(.{15}).*$",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"matchtype":"A",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"reset":"1",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"method":"SET",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"attributes":{  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"BANCA":{"index":"2"},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"CONTO":{"index":"3"},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"DIVISA":{"index":"4"}  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"dettaglio":{  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"match":"^ 62(.{3}).{7}(.{6})(.{6})(.{1})(.{15})(.{2}).{2}(.{16}).{25}(.{34}).*$",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"matchtype":"B",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"reset":"0",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"method":"SET",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"indexes":"",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"attributes":{  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"DATAVAL":{"index":"2", "type":"D", "format":"DMY", "output":"Ymd"},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"DATABAN":{"index":"3", "type":"D", "format":"DMY", "output":"Ymd"},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"SEGNO":{"index":"4"},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"IMPORTO":{"index":"5", "type":"N", "sepdec":"," , "minus":"D"},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"CAUSALE":{"index":"6"},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"DESCRIZIONE":{"index":"8"},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"REGISTRO":{"index":"0", "remove":"1"}  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"levels":{  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"registro":{  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"match":"^ 63.{10}(.*)$",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"matchtype":"A",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"reset":"0",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"method":"SET",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"indexes":"",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"attributes":{  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"REGISTRO":{"index":"1", "conflict":"OLD.' '.NEW"}  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
&nbsp;&nbsp;&nbsp;&nbsp;}  
&nbsp;&nbsp;}  
}  

VLAD apply the root level REGEX to divided the file into blocks (first level). Each block is divided into sub-blocks (blocks of the second level) from the first sub-level of the root level. If the sub-level has in turn sub-levels, the procedure is iterated on each block of the second level, and so on.

Once the analysis of the blocks of the first level with the parameters of the first sub-level of the root level, the algorithm passes to reanalyze the blocks of the first level by the second sub-level of the root level. The process ends when the last block of the first level was analyzed by the last sub-level of the root level.

Every time a block is analyzed, the data are extracted as specified by the parameter "attributes".

In symbols, be

__L[0]__ tht root level  
__B[0]__ the whole file  
__L[0, 0]__, __L[0, 1]__, ... the sub-level of __L[0]__  
__B[0, 0, 0]__, __B[0, 0, 1]__, ... the sub-blocks of __B[0]__ achieved with __L[0, 0]__  
__B[0, 1, 0]__, __B[0, 1, 1]__, ... the sub-blocks of __B[0]__ achieved with __L[0, 1]__  
...  
__L[0, 0, 0]__, __L[0, 0, 1]__, ... the sub-level of __L[0, 0]__  
__B[0, 0, 0, 0]__, __B[0, 0, 0, 1]__, ... the sub-blocks of __B[0, 0, 0]__ achieved with __L[0, 0, 0]__  
...  

From each __B[..., k]__, _VLAD_ extracts data according to parameter attributes of the level __L[...]__. 
The way __$BLOOD__ is populated depends on the other parameters of level.

For more details: [RudyZ](http://www.rudyz.net/apps/corsaro/filibuster.php?env=flb_rudyz&site=rudyz&id=A00000000709D6).