# Quick tour
* Launch **TDUF-database-gui.cmd** from Windows explorer
* In Database Editor, browse (**...**) for location of TDU database:
    - Database BNKs are by default in directory: *Test Drive Unlimited/Euro/Bnk/Database*
    - for advanced users, location of JSON files can be used instead
* At first use, you may have to specify game location as well
* **Load** (may take a while)
* To switch to another database topic, click **Settings** bar to unfold it, then select another profile
* _From 1.13 version_, search feature is available:
  - either via part of entry label
  - or via entry REF
  - or via entry rank
* Make your changes
* **Save** (may take a while). Database is repacked automatically.

## Screenshots
*Note: screens depicted here have been taken at earlier stages of TDUF and as such may not be 100% accurate with current version. Feel free to submit a documentation issue if you feel lost* 😄

_Empty editor:_
_![Empty editor](https://github.com/djey47/tduf/raw/master/src/wiki/tduf-database-editor-empty.png)_
_Loaded database:_
![Loaded database](https://github.com/djey47/tduf/raw/master/src/wiki/tduf-database-editor-loaded.png)
_Switching Topics:_
![Switching topics](https://github.com/djey47/tduf/raw/master/src/wiki/tduf-database-editor-switching-topics.png)
_Filtering:_
![Filtering entries](https://github.com/djey47/tduf/raw/master/src/wiki/tduf-database-editor-filtering.png)

# Check and Fix database
* In Database Editor, browse location of TDU database BNK or JSON files
* **Check** (may take a while)
* If any, detected issues will be displayed
* **Try-Fix** (may take a while). Database is repacked automatically.

## Screenshots
![DB check result](https://github.com/djey47/tduf/raw/master/src/wiki/tduf-database-editor-check-result.png)

# Import / Export data
Your database need not to be loaded before using any of these features.

## Updating database
Head to **Import** button.

Database Editor allows you to update current database from following sources:
* TDUF Mini Patches, of course
* TDUMT's pch files
* TDUPE Performance Packs.

## Getting data out!
Head to **Export** button.

You may export current entry in any of these formats:
* TDUF Mini Patches, of course
* Update instruction contents for TDUMT's pch file
* TDUPE Performance Packs.

_Note: TDUF Mini export gathers any information necessary for the current entry; it will include required resources and linked entries eventually. Thus, I'd recommended to manually check and edit generated .mini.json file afterwards. This page may help with mini patches understanding: [[TDUF Patching System|Patching-Database]]_
