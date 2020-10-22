All articles in this section rely on advanced part of TDUF toolset: command line tools.

They are ugly but much more powerful than graphical, 'click-button' applications, but require practicing before using them normally. That's why I only recommend them to power users, modders, or curious people.

To access CLI tools, open command line interpreter (CMD or PowerShell) from TDUF install directory (from Explorer, `SHIFT + right-click` shortcut does the trick generally).

Those simple commands are here to help user:
- `help` displays help message and version information
- `logs` displays all log files in default editor
- `settings` opens tduf setting in default editor.

# Command structure

A few tools are available. They can be invoked as following: 

    [ToolName] [command] [options]

## ToolName
Possible values: DatabaseTool, CameraTool, ... execute **intro** command to know which can be used.

## Command
That's a particular operation which belongs to forementioned tool. e.g **unpack-all** for DatabaseTool.

Please note that entering only tool name will display examples of supported commands with some options.

## Options
Indicate to command on what and how it should work. An option is prefixed with a single minus sign (-) or double one (--) according to case. Order does not matter, and many options can be present at once.

Some options are self sufficient, some need to be followed by a value (useful for file names, identifiers etc.)

There are many option kinds:

### Generic options
Can be used for any operation, for example **-n** for normalized display, or **-v** for more verbose output (to track potential bugs and crashes).

### Mandatory
They will be required to perform particular action.

### Optional 
Not required; if omitted, a default value will be used instead.

# Available tools

cf. subpages in side-bar...
