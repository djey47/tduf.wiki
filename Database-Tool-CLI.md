# Database conversion operations

- **unpack-all** produces ready-to-mod database from TDU banks
- **repack-all** re-creates complete TDU database after changes made

## From a directory

From TDUF Command Line Interpreter, type and run: 

    DatabaseTool unpack-all -d "<TDU database directory>" -o "<Work directory>"

Then specified Work directory should get all database contents in an extracted state: you'll notice that only a bunch of .JSON files are visible. Please head to "Editing database in JSON format" section to learn what you can do with them.

## Re-create database banks from JSON files

From TDUF Command Line Interpreter, type and run: 

    DatabaseTool repack-all -j "<Work directory>" -o "<Database directory>"


# Patching operations

- **diff-patches**: by comparing 2 full databases and finding differences, a set of patches will be created in JSON format, ready to be applied to any game install
- **gen-patch**: to create a patch file 'a la carte'!
- **apply-patch**/**apply-patches**: to patch any game install with contents of single or more JSON patch(es) file
- **apply-tdupk**: to patch any game install with a TDUPE performance pack
- **convert-patch**: to convert a TDUMT patch to TDUF format (not all TDUMT instructions supported for now).

Some of those operations are described in context via following link [[Patching-Database]].

# Integrity check

*TODO*