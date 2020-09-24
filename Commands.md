Commands works only in **Nexss Programmer Project** as they are specified/being saved in the config file **_nexss.yml**

Example **_nexss.yml** commands part
```yml
commands:
  - name: mycommand
    command: ls -l
  - name: init
    command: npm install
```
OR you can use _**platform specific**_ ones like that:

```yml
name: FS/Find
files:
  - name: find.js
commands:
  win32:
    - name: init
      command: scoop install ripgrep
  linux:
    - name: init
      command: apt-get install -y ripgrep
  darwin: # MacOS
    - name: init
      command: brew install ripgrep


```
if You need to make code platform specific you can consider use [@nexssp/os](https://www.npmjs.com/package/@nexssp/os)


## init command

Command 'init' is special because this one is run during package installation. You can specify there like 'npm install' or any package manager installation.

Instruction `nexss pkg init` will run on all packages which are available on the system if the 'init' command is specified.


### Commands (similar npm scripts)

```sh
nexss cmd # Display available commands in the **Nexss Programmer Project**
nexss command add directorylist ls -la # nexss command add [name] [...command]
nexss cmd add mycommand ls -la # also aliast is cmd
nexss cmd add executeNexssBegin nexss nexssBegin.js # execute nexss statement through command
nexss cmd list # list of commands in the actual project
nexss cmd delete #it will display selection of commands to delete one.
```