# Database conversion operations

- **unpack_all**
- **repack_all**

## From a directory

From TDUF Command Line Interpreter, type and run: 

    DatabaseTool unpack-all -d "<TDU database directory>" -o "<Work directory>"

Then specified Work directory should get all database contents in an extracted state: you'll notice that only a bunch of .JSON files are visible. Please head to "Editing database in JSON format" section to learn what you can do with them.

## Re-create database banks from JSON files

From TDUF Command Line Interpreter, type and run: 

    DatabaseTool repack-all -j "<Work directory>" -o "<Database directory>"


## Other tutorials

* [[Integrity check|Integrity-Check-Database-Tool-CLI]]
