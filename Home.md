###Synopsis

Falkonera converts input file in various formats (CSV, XML, JSON etc) into DDL and DML statements for a relational database.



###Usage
*falkonera [OPTIONS]... [INFILE] -d [DDL OUTFILE] -m [DML OUTFILE] -e [ERROR LOGFILE]*


###options
-h: help

-f: file format
+ fc: CSV
+ fx: XML
+ fj: JSON
+ fxx: XLSX (open office format)
+ fxs: XLS (obsoleted MS Excel format)

-t: table name (default: import)

-p: type of primary key
+ pg: unique identifier
+ ps: sequencer

-t: name of time stamp column

-a: additonal column (e.g. for user id of person importing data)

-sx: SQL syntax (default: mysql)
+ sxo: Oracle
+ sxms: Microsoft SQL Server
+ sxmy: mysql
+ sxps: postgres

###options for CSV

-c: comment character (default: #)

-r: record separator  (default: CR)

-s: value separator   (default: comma)

-q: quote character (default: ")

-n: first line does NOT contain column names  (default: first line contains column names)

###options for XML

-x xpath-expression to select records (e.g. //rows)

###options for JSON

-x xpath-expression to select records (e.g. //rows)

###Example 1
*falkonera example.csv -d example.ddl -m example.dml -e error.log*

Reads csv-file and generating "create table"-statements into example.ddl.
All lines (except line 1, which contains column names) are transformed into insert-statements and put into example.dml.
Line 1 is used as column names.

###Example 2
*falkonera -r; -t"cities" example.csv -d example.ddl -m example.dml -e error.log*

Same as first example, but this time semikolon is used as value separator and records are inserted into table "cities".




