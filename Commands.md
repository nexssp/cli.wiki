## init command

Command 'init' is special because this one is run during package installation.

Also command `nexss pkg init` will run on all packages the 'init' command if specified.


### Commands (similar npm scripts)

```sh
nexss command add directorylist ls -la # nexss command add [name] [...command]
nexss cmd add mycommand ls -la # also aliast is c
nexss cmd add executeNexssBegin nexss nexssBegin.js # execute nexss statement through command
nexss cmd list # list of commands in the actual project
nexss cmd delete #it will display selection of commands to delete one.
```