<h2>Command Flags</h2>


<b>Recursive Search &nbsp; (-f &nbsp; --recursive)</b>
\
Changes the scope of the command from "top level directory only" to "top level directory <b>and all sub-directories</b>"



<b>Target Directory &nbsp; (-d &nbsp; --directory=)</b>
\
Sets the root directory for the command. Take directory as a parameter (Encapsulate in single-quotes '' or double-quotes "")
\
<i>ex. &nbsp;&nbsp; -d 'C:\Users' &nbsp; or &nbsp; --directory='C:\Users'</i>



<b>Context Characters &nbsp; (-c &nbsp; --context=)</b>
\
Sets the number of surrounding characters to be returned with each query result. Takes an integer as a parameter
\
<i>ex. &nbsp;&nbsp; -c 50 &nbsp; or &nbsp; --context=50</i>


<b>Limit n Results &nbsp; (-n &nbsp; --results=)</b>
\
Limits the number of results returned. Takes an integer as a parameter


<b>Suppress Output &nbsp; (-s &nbsp; --suppress)</b>
\
Suppresses console output. Improves search time significantly for queries with large numbers of results


<b>Ignore Line Breaks &nbsp; (-b &nbsp; --ignore-breaks)</b>
\
Ignores new line characters (\r\n) in queried files 



<b>Ignore Case &nbsp; (-i &nbsp; --ignore-case)</b>
\
Ignores character-case mistmatches between the users' search term and queried file content



<b>Target File &nbsp; (-f &nbsp; --file=)</b>
\
Sets the scope of the query to a single file. Takes filepath as a parameter (Encapsulate in single-quotes '' or double-quotes "")
\
<i>ex. &nbsp;&nbsp; -f 'MyFile.txt' &nbsp; or &nbsp; --file='MyFile.txt'</i>



<b>Plain Text Search &nbsp; (-F &nbsp; --fixed-strings)</b>
\
Configures the query to interpret the users' search term literally 
\
<i>ex. How is Hannah? <b>matches</b> How is Hannah?</i>
\
<i>ex. How is Hannah? <b>does not match</b> How is Hanna</i>



<b>Regular Expression Search &nbsp; (-G &nbsp; --basic-regexp)</b>
\
Configures the query to interpret the users' search term as a regular expression (WindowsGrep default search style)
\
<i>ex. How is Hannah? <b>matches</b> How is Hannah</i>
\
<i>ex. How is Hannah? <b>matches</b> How is Hanna</i>



<b>Filter on FileType(s) &nbsp; (-t &nbsp; --filetype-filter=)</b>
\
Restricts scope of files in query to those whose extension matches one of the provided extensions. Takes comma or semi-colon delimited list as a parameter
\
<i>ex. &nbsp;&nbsp; -t .cs;.txt &nbsp; or &nbsp; --filetype-filter=.cs;.txt</i>



<b>Filter out FileType(s) &nbsp; (-T &nbsp; --filetype-exclude-filter=)</b>
\
Restricts scope of files in query to those whose extension does not match any of the provided extensions. Takes comma or semi-colon delimited list as a parameter
\
<i>ex. &nbsp;&nbsp; -T .jpg;.resx &nbsp; or &nbsp; --filetype-exclude-filter=.jpg;.resx</i>



<b>Filter Filepaths by Expression [Inclusive] &nbsp; (-p &nbsp; --path-filter=)</b>
\
Restricts scope of files in query to those whose filepath matches one of the user provided expressions (Regular Expressions)
\
<i>ex. &nbsp;&nbsp; -p bin\\Release*;bin\\Debug\\* &nbsp; or &nbsp; --path-filter=bin\\Release*;bin\\Debug\\*</i>



<b>Filter Filepaths by Expression [Exclusive] &nbsp; (-P &nbsp; --path-exclude-filter=)</b>
\
Restricts scope of files in query to those whose filepath does not match any of the user provided expressions (Regular Expressions)
\
<i>ex. &nbsp;&nbsp; -P obj;bin\\Debug &nbsp; or &nbsp; --path-exclude-filter=obj;bin\\Debug</i>



<b>Filenames Only &nbsp; (-k &nbsp; --filenames-only)</b>
\
Modifies query to match against files names rather than file content



<b>FileSize Minimum &nbsp; (-z &nbsp; --filesize-minimum=)</b>
\
Filters out matched files whose managed disk size is less than or equal to the specified size (kilobytes by default). Takes an integer as a parameter (Optional: append kb/mb/gb/tb to change the parameter size type). This is the same size shown in Windows Explorer and within file properties
\
<i>ex. &nbsp;&nbsp; -z 1000 &nbsp; or &nbsp; --filesize-minimum=1000</i>
\
<i>ex. &nbsp;&nbsp; -z 1mb &nbsp; or &nbsp; --filesize-minimum=1mb</i>



<b>FileSize Maximum&nbsp; (-Z &nbsp; --filesize-maximum=)</b>
\
Filters out matched files whose managed disk size is greater than or equal to the specified size (kilobytes by default). Takes an integer as a parameter (Optional: append kb/mb/gb/tb to change the parameter size type). This is the same size shown in Windows Explorer and within file properties
\
<i>ex. &nbsp;&nbsp; -Z 1000 &nbsp; or &nbsp; --filesize-maximum=1000</i>
\
<i>ex. &nbsp;&nbsp; -Z 1mb &nbsp; or &nbsp; --filesize-maximum=1mb</i>



<b>Replace Text &nbsp; (-RX &nbsp; --replace=)</b>
\
Permanently replaces matched text in returned files with supplied text. Takes string as a parameter (Encapsulate in single-quotes '' or double-quotes "")
\
<i>ex. &nbsp;&nbsp; -RX 'Hello there' &nbsp; or &nbsp; --replace='Hello there'</i>



<b>Delete Files &nbsp; (-DX &nbsp; --delete)</b>
\
Deletes all files returned in query 



<b>Write Output to File &nbsp; (-w &nbsp; --write=)</b>
\
Write query results to an external file. Space delimited by default. Formats as comma-separated when saved with .csv extension. Takes filepath as a parameter (Encapsulate in single-quotes '' or double-quotes "")
\
<i>ex. &nbsp;&nbsp; -w 'MyGrepResuls.txt' &nbsp; or &nbsp; --write='MyGrepResuls.txt'</i>
\
<i>ex. &nbsp;&nbsp; -w 'MyGrepResuls.csv' &nbsp; or &nbsp; --write='MyGrepResuls.csv'</i>



<b>Match against file hashes &nbsp; (--filehashes=)</b>
\
Matches files based on their hash. Takes a hash algorithm type as a parameter (0=SH256, 1=MD5).
\
<i>ex. &nbsp;&nbsp; --filehashes=0 2CE660A74CF0F08B9D1B76AB7F74CDAA65F458FB78AD95CBC16045AA2D7BC01E</i>