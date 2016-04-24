###Usage
*falkonera [OPTIONS]... [INFILE] -d [DDL OUTFILE] -m [DML OUTFILE] -e [ERROR LOGFILE]*


###options
-h: help

-c: comment character (default: #)

-r: record separator  (default: CR)

-s: value separator   (default: comma)

-q: quote character (default: ")

-n: first line does NOT contain column names  (default: first line contains column names)

-t: table name (default: import)

-x: SQL syntax (default: mysql)

###Example 1
*falkonera example.csv -d example.ddl -m example.dml -e error.log*

Reads csv-file, using names in first line as column names and generating "create table"-statements into example.ddl.
remaining lines are transformed into insert-statements and put into example.dml

###Example 2





