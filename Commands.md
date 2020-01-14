Commands works only in **Nexss Programmer Project** as they are specified/being saved in the config file **_nexss.yml**

Example **_nexss.yml** commands part
```yml
commands:
  - name: mycommand
    command: ls -l
  - name: init
    command: npm install
```

## init command

Command 'init' is special because this one is run during package installation. You can specify there like 'npm install' or any package manager installation.

Also command `nexss pkg init` will run on all packages the 'init' command if specified.


### Commands (similar npm scripts)

```sh
nexss cmd # Display available commands in the **Nexss Programmer Project**
nexss command add directorylist ls -la # nexss command add [name] [...command]
nexss cmd add mycommand ls -la # also aliast is cmd
nexss cmd add executeNexssBegin nexss nexssBegin.js # execute nexss statement through command
nexss cmd list # list of commands in the actual project
nexss cmd delete #it will display selection of commands to delete one.
```