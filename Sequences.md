Nexss PROGRAMMER allow to use sequences to have multiple files section. Eg

Nexss Programmer 2.1 will allow to edit sequences from command line, now sequences in the _nexss.yml needs to be edited manually. 

`nexss start --seq=myseq1`

```yml
sequences:
  default: # this sequence fill run first (if there is no files section in the config)
    - name: boot.py
  open_file:
    - name: src/open.tcl
    - name: Data/Show --showFields=fileData
    - name: Template --name=myname.jade
  read_data:
    - name: src/readdata.r
  www:
    - name: src/serverWWW.rs
```