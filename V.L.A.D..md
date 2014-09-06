## Vampire Locates and Acquires Data

By a tree of regular expressions, __VLAD__ parses a text file and extracts structured data populating a container named __$BLOOD__. Regular expressions and criteria for extracting data are in a file descriptor related to the file format.

For example, here is a descriptor for acquiring the _CBI_ format (italian remote banking format):

<pre>
{   
    "root":{  
        "match":"^ 61",  
        "matchtype":"B",  
        "reset":"0",  
        "levels":{  
            "testata":{  
                "match":"^ 61(.{7}).{42}(.{5}).{5}(.{12})(.{3})(.{6})(.)(.{15}).*$",  
                "matchtype":"A",  
                "reset":"1",  
                "method":"SET",  
                "attributes":{  
                    "BANCA":{"index":"2"},  
                    "CONTO":{"index":"3"},  
                    "DIVISA":{"index":"4"}  
                }  
            },  
            "dettaglio":{  
                "match":"^ 62(.{3}).{7}(.{6})(.{6})(.{1})(.{15})(.{2}).{2}(.{16}).{25}(.{34}).*$",  
                "matchtype":"B",  
                "reset":"0",  
                "method":"SET",  
                "indexes":"",  
                "attributes":{  
                    "DATAVAL":{"index":"2", "type":"D", "format":"DMY", "output":"Ymd"},  
                    "DATABAN":{"index":"3", "type":"D", "format":"DMY", "output":"Ymd"},  
                    "SEGNO":{"index":"4"},  
                    "IMPORTO":{"index":"5", "type":"N", "sepdec":"," , "minus":"D"},  
                    "CAUSALE":{"index":"6"},  
                    "DESCRIZIONE":{"index":"8"},  
                    "REGISTRO":{"index":"0", "remove":"1"}  
                },  
                "levels":{  
                    "registro":{  
                        "match":"^ 63.{10}(.*)$",  
                        "matchtype":"A",  
                        "reset":"0",  
                        "method":"SET",  
                        "indexes":"",  
                        "attributes":{  
                            "REGISTRO":{"index":"1", "conflict":"OLD.' '.NEW"}  
                        }  
                    }  
                }  
            }  
        }  
    }  
}  
</pre>

VLAD apply the root level REGEX to divide the file into blocks (first level). Each block is divided into sub-blocks (blocks of the second level) from the first sub-level of the root level. If the sub-level has in turn sub-levels, the procedure is iterated on each block of the second level, and so on.

Once the analysis of the blocks of the first level with the parameters of the first sub-level of the root level, the algorithm passes to reanalyze the blocks of the first level by the second sub-level of the root level. The process ends when the last block of the first level was analyzed by the last sub-level of the root level.

Every time a block is analyzed, the data are extracted as specified by the parameter "attributes".

In symbols, be

__L[0]__ the root level  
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

<br>

<table>
<tr><td>"root"</td><td>root level</td></tr>
<tr><td>"levels"</td><td>sub-levels array</td></tr>
<tr><td>"match"</td><td>regular expression related to the level</td></tr>
<tr><td>"matchtype"</td><td>block detection: what is found by REGEX is<br>"A" the whole block<br>"B" the beginning until the next occurrence or EOF</td></tr>
<tr><td>"method"</td><td>"SET" (the data are copied in correspondence of the indices)<br>"PUSH" (the data are appended under the indices) </td></tr>
<tr><td>"reset"</td><td>deletes the data of $BLOOD at the specified indices</td></tr>
<tr><td>"clear"</td><td>deletes all data in $BLOOD</td></tr>
<tr><td>"indexes"</td><td>comma-separated level indices; the symbol "#" is replaced with last loaded index</td></tr>
<tr><td>"csv"</td><td>the block is converted from CSV before being analyzed</td></tr>
<tr><td>"enabled"</td><td>enables the execution of the level: default is 1 (TRUE)</td></tr>
<tr><td>"inverted"</td><td>the execution logic is inverted: if the REGEX doesn't find anything
then sub-levels are performed</td></tr>
<tr><td>"attributes"</td><td>section that defines the source and target of the data for each
block</td></tr>
<tr><td>"remove"</td><td>if 1 (TRUE) the data is removed from $BLOOD</td></tr>
<tr><td>"index"</td><td>is the REGEX parentheses index of the data to be extracted</td></tr>
<tr><td>"target"</td><td>name of datum in $BLOOD</td></tr>
<tr><td>"default"</td><td>default value if datum is not found</td></tr>
<tr><td>"type"</td><td>data type: "S" (string), "N" (number), "D" (date)</td></tr>
<tr><td>"sepdec"</td><td>decimal separator for numeric data</td></tr>
<tr><td>"minus"</td><td>minus sign for numeric data</td></tr>
<tr><td>"format"</td><td>input format for dates; possible values ​​are: "YMD", "DMY", "MDY", "Y#M#D", "D#M#Y", "M#D#Y"</td></tr>
<tr><td>"output"</td><td>output format for dates (PHP conventions).</td></tr>
<tr><td>"conflict"</td><td>behavior if a variable is already set in $BLOOD; for example, the value "OLD.' '.NEW" indicates that previous and new string have to be concatenated by a space; the value "OLD.'+'.NEW" means that old number value must be added to the new; "OLD" preserves the old; with "NEW" the old is overwritten</td></tr>
</table>

<br>

The events <code>prepare</code> and <code>complete</code> are raised, respectively, before and after each level analysis: e.g. <code>details_prepare($data)</code>, <code>details_complete($data)</code>.

<pre>
include('ryvlad.php');

$VLAD->config('cbi.json');
$VLAD->config('
    {
        "source":"fonte.cbi",
        "trace":""
    }
');
$VLAD->bleed();

function details_complete($data){
    global $BLOOD;
    
    $data=array();
    $data["DESCRIPTION"]=$BLOOD->data("DESCRIZIONE");
    ...
}
</pre>

For more details: [RudyZ](http://www.rudyz.net/apps/corsaro/filibuster.php?env=flb_rudyz&site=rudyz&id=A00000000709D6).