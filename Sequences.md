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
  about.pug:
    seq: default # Example of usage of another sequence in sequence 2.1.1+
```
## Example which diplay bigger sequence

![packageBrowser_nexssPorgrammer20](https://user-images.githubusercontent.com/53263666/72731563-3d6d6700-3b94-11ea-9e1a-fc9168bcb9b3.png)
