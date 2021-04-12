# Enable debugging mode via tduf settings file
_From TDUF 1.13.0_

[[Settings reference|Settings#debugging]]

Debugging mode for Database Editor allows more technical information to be written in the log file. In case of issues, that will make cause fingerpointing easier. You should expect a slight application performance hit however.

To do so, edit global settings file: **documents and settings\username\ .tduf\tduf.properties** and add line:
`tduf.editor.debugging.enabled=true`, save, then restart application.

_From TDUF 2.0_ , settings may also be accessed wia the GUI, following *Settings => Advanced... => Browse logs...* menu.

# Disable all plugins at once
_From TDUF 1.12.0_

[[Settings reference|Settings#disabling-plugins]]

A solution for low-spec machines, encountering slowdowns/crashes with Database Editor. Disabling plugins will keep basic features. Also, it can be useful to identify source of issues.

To do so, edit global settings file: **documents and settings\username\ .tduf\tduf.properties** and add line:
`tduf.editor.plugins.enabled=false`, save, then restart application.

To make plugins enabled, simply change previous line: `tduf.editor.plugins.enabled=true`, then restart application.

# Milli's Platinum Patch Car list for Database Editor

The tool hasn't the ability of sorting all car physics slots properly, making search for a particular vehicle rather difficult.

Thanks to MagicV8, you'll find a smart table in [his website](http://drivers-paradise.com/index.php/tdu-1/help-tools/tduf-database-editor.html).
Data is powered by [Google Sheets](https://docs.google.com/spreadsheets/d/1LkXyFKCRdEtM-HAf1XzrHpJvGtQ6FHqO0C3FOVCXzDU/edit?usp=sharing)

If website above goes offline, here is a [PDF as backup](https://github.com/djey47/tduf/blob/master/src/wiki/TDUF%20Database%20Editor%20And%20Millis%20Platinum%20-%20Drivers%20Paradise.pdf).
