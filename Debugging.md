Common errors and how to solve them !

One problem you might want to check, is the use of decimal and separator, the basic code normally detects which one you use (bin/data_collection.py), but it has been found to cause troubles on servers, so you might want to set it manually (first lines of data_collection.py) by changing `CSVDECIMAL=` and `CSVSEPARATOR=`