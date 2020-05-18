## PRE-REQUISITES
- Installed TDUF Toolset
- Web browser (easy!)
- Hex Editor software your are comfortable with (optional, but recommended)
- Sense of logic (a little)
- Free time (a bunch)
- Fierceness!
- That's all for now 

## TDUF'S FILETOOL INSTRUCTIONS
Head to [[File Tool Reference|File-Tool-CLI]] for details.

Concerning file structure, reference is available [[HERE|Reverse-Engineering-Structure]]

Format of JSON files consumed or produced with **jsonify** or **applyjson** operations is described [[HERE|Reverse-Engineering-JSON]]

## TUTORIALS
If you'd need to remember only one thing: you don't have to know the complete structure of a file to begin playing with it. Favor baby steps! 

### 1. OPENING EXISTING FILE

To achieve this, you will need latest structure (**xxxxxxx-map.json** file) for the file you wanna open. Structures are available in each TDUF release; they are provided as separate download in this thread, as well.
Please note that structures are not always complete - thus providing limited support to what can be read or written in the file. Also when addressing new kind of files, you would start from an existing structure and modify it to suit your needs.

1. Make sure TDUF CLI (command line interface) is started properly
1. Get the file you want to get opened, make it ready (extract it from BNK, then decrypt it with TDUDEC tool if necessary)
1. Locate needed structure file , it is generally named **<file extension>-map.json**. If there's no such file, that means that the structure will have to be found and written. This topic will be addressed in tutorial 4 below.
1. Run following command in TDUF CLI:

    FileTool jsonify -i "C:\Users\Bill\Desktop\Sector-0-2-0-6-A.pmi" -s "C:\Users\Bill\Desktop\PMI-map.json" -o "C:\Users\Bill\Desktop\Sector-0-2-0-6-A.json"

Explanation: 

    FileTool jsonify -i "pathToFileToOpen" -s "pathToStructureFile" -o "pathToNewFileToCreate"

Make sure the new file has been created (**Sector-0-2-0-6-A.json** in current example), else an error report will be written to console.

- To open this newly created file, use any JSON editor (currently recommending http://jsoneditoronline.org/ )
- Here are displayed contents: 

![](https://github.com/djey47/tduf/raw/master/src/wiki/editor_pmi.PNG)

- That's all for this first tutorial!

### 2. EDITING EXISTING FILE
_As you're about to start reading this tutorial, I assume you already get generated files **xxxxxxx.json** from TDU files (as explained in previous tutorial)._

1. Start your favorite JSON Editor, if you don't have one just head to http://jsoneditoronline.org/
1. From editor, open generated file (or paste contents into area at left-hand side:
![](https://github.com/djey47/tdu-cp/raw/master/src/wiki/editor_pmi.PNG)

1. Synchronize contents with editor: click on => (left-to-right arrow) to get a more comfortable view on JSON contents
1. From the area at right-hand side, following changes are available:
    - Changing field value, that is right-hand part of entry (_name : value_)
    - Adding one or more fields - use with caution as it may cause issues when saving back to TDU file !
    - Deleting one or more fields - same remark!
    - Reordering fields, though new order will be lost upon next JSON import

Important notes:
- I don't recommend changing field names (left part of entry) as it will desynchronize current file with structure; if you really need this, make sure you have changed field name in structure as well!
- Don't even try to change values of fields typed UNKNOWN in structure (bytes written as Base64-encoding)!

Now time to save to TDU file ! See next tutorial for this.

### 3. SAVING EXISTING FILE
This part will deal with saving modified JSON file with latest changes then exporting it back to a TDU file.

1. From JSON editor, save current file to disk, or use <= (right-to-left) arrow to transfer data to left-hand area and copy it to a new file.
1. Back to TDUF CLI (finally) run following command:

    FileTool applyjson -i "C:\Users\Bill\Desktop\Sector-0-2-0-6-A.json" -s "C:\Users\Bill\Desktop\PMI-map.json" -o "C:\Users\Bill\Desktop\Sector-0-2-0-6-A.pmi"

Explanation:

    FileTool applyjson -i "pathToModifiedFile" -s "pathToStructureFile" -o "pathToTDUFile"

- Make sure the new file has been created (**Sector-0-2-0-6-A.pmi** in current example), else an report error will be written to console.
- Et voila!

### 4. ADVANCED: ADD SUPPORT FOR NEW FILE
_TODO_