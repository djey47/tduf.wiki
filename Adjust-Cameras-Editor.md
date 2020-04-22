# Adjust camera settings with Database Editor
_From TDUF 1.10.0_

Database Editor now knows how to read any **cameras.bin** file located in same directory as your database files.

Thus there's a new tab for **Cameras and IKs** settings in **Vehicle Slots** profile. Following steps will assume you're already at this tab from now on.

## Change camera set for a vehicle slot
### Steps
1. From current slot, just select another camera set in **Available cameras** list. Like before, entering the camera identifier directly still works
2. Don't forget to hit **save** button, as always!

### Screens
![Editing cameras](https://github.com/djey47/tdu-cp/raw/master/resources/wiki/tduf-database-editor-cameras.png)
![Selecting camera set](https://github.com/djey47/tdu-cp/raw/master/resources/wiki/tduf-database-editor-cameras-select.png)

## Edit view properties
_Note:  changing settings for a view will affect all vehicles using the same camera set. As a result, I recommend setting a dedicated camera set per slot. TDUCP already provides this, and in future updates you will be able to create new camera sets without TDUCP, too!_

### Steps
1. From current camera set, just select any available view in **Available views** list
2. Selected view settings should appear in table 
3. To change a particular value, double-click corresponding **Value** cell, enter new value then press ENTER.
4. Repeat previous step as needed
5. When all changes made, don't forget to hit **save** button!

_Note: negative values are accepted (may change in the future)_

Hoping to add support for more settings in the future...

### Screens
![Editing view settings](https://github.com/djey47/tdu-cp/raw/master/resources/wiki/tduf-database-editor-cameras-edit.png)

## Adding copy of camera set
_From TDUF 1.11.0_

Long expected feature, allowing to get dedicated camera sets, on-demand!

### Steps
1. From current slot, just select wanted camera set in **Available cameras** list
2. Click **+** button at the right hand
3. A popup will appear, asking you to enter an identifier for new set. Click **OK** to confirm
4. New camera set will be automatically assigned to current slot
5. Customize view settings to your likings
6. When all changes made, don't forget to hit **save** button!

## Exporting view settings
_From TDUF 1.11.0_

You can export either current camera view, or all views, to a JSON file for sharing or backup.

### Steps
1. From current slot, just select wanted camera set in **Available cameras** list
2. Eventually, select view in **Available views** list
3. Click **Export** button at the right hand, choose how many items you'll want to be exported
4. Browse location of JSON file to generate
5. That's all!

_Note: More info about exported file format: https://github.com/djey47/tdu-cp/wiki/TDUF-Cameras-Patching-System_

### Screens
![Showing export options](https://github.com/djey47/tdu-cp/raw/master/resources/wiki/tduf-database-editor-cameras-export-opts.png)

## Importing view settings
_From TDUF 1.11.0_

You can import multiple camera sets and their view(s) from a JSON file (created above, for example).

### Steps
1. From current slot, just select camera set to be updated in **Available cameras** list
2. Click **Import...** button at the right hand
3. Browse location of JSON file to import from
4. Don't forget to hit **save** button!

_Note: if JSON file contains single camera set identifier, only current camera set will be updated by file contents; otherwise all camera sets matching identifiers will be updated_

_Note: More info about imported file format: https://github.com/djey47/tdu-cp/wiki/TDUF-Cameras-Patching-System_
