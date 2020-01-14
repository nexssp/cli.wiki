You can manage processes from Nexss Programmer by commands

```sh
nexss ps # list of processes run by nexss PROGRAMMER
nexss ps clean # removes stopped processes from the queue
nexss ps stop 1234 # stop process (windows kill as there is only emulation) with id (you can kill any process you like on OS. Be careful)
nexss ps find 123 # finds proces with id
nexss ps find name node # finds process with name node
```