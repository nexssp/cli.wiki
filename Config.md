Each Nexss Programmer Project uses the config file which allows to specify your configuration.

WIP - More explanation soon

## Config file example

```yaml
name: myproject
debug: true
data: # Add your custom data to pass in
  x: 1
  y: 2
author: Marcin Polak mapoart@gmail.com
files:
  - name: myfile.tcl # You can use files
  - name: 'Keyboard --type="{LWin}"' # packages (global and local)
  - name: Screen/Capture
  - name: src/speechRecognition.py
  - name: myfile.php
  - name: thisisatest.exs
commands:
  - name: listDirectory
    command: ls -la
sequences:
  myseq1:
    - name: src/myfile.r
    - name: Template --name=myname --file=mytemplate4.jade
  myseq2:
    - name: src/readData1.js
    - name: src/readData2.rb
    - name: Template --name=myname --file=mytemplate3.pug
```