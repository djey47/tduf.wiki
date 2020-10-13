# Database Editor Common Issues

## Basic troubleshooting

When reporting an issue, always check then attach contents of file: *logs/DatabaseEditor.log*

*(From TDUF 1.13.0)* To ensure information is the most complete possible, you should [[enable debugging mode|Settings#debugging]] in the settings file.

*(From TDUF 2.0)* See CLI [[shortcut|Troubleshooting#accessing-logs-for-gui-applications]], or the *Settings => Advanced... => Browse logs* menu.

## Database paths are invalid or controls are missing (UI does not look like provided screens)

Both game and database directory have to be valid; in some rare cases those can be corrupted. There are 2 ways of solving it:

### Reset TDUF configuration
In TDUF Database Editor, **Settings** bar, **Advanced...**, **Clear settings**

### Fix TDUF configuration by yourself
Edit to fix following file *C:\Users\YOU\\.tduf\tduf.properties* with text editor. Make necessary changes.

## Displayed data is corrupted / database can't be loaded

### Reset database cache

For optimization and debugging reasons, internally TDUF works with JSON files of TDU database; those might get corrupted and need to be generated again from BNK files.

* In TDUF Database Editor, **Settings** bar, **Advanced...**, **Clear database cache**
* Reload database.

### Check and fix database

If previous resolution step did not solve the issue, you may use check and fix features of Database Editor. More info here [[GUI|Quick-Tour-Editor#check-and-fix-database]] or here [[CLI|Database-Tool-CLI]].
