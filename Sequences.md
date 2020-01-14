Nexss PROGRAMMER allow to use sequences to have multiple files section. Eg

`nexss start --seq=myseq1`

```yml
sequences:
  myseq1:
    - name: src/myfile.js
    - name: src/my.rb
    - name: Template --name=myname
```