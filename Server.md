Nexss Programmer allows you to **share your work and cooperate** with other colleagues, friends etc.

```sh
nexss start --server # this will start the server 
# Default configuration is localhost:8080, but you will see this on the console
```

examples of urls:
http://localhost:8080/**mysequence1** # this will run sequence **mysequence**

Change configuration (_nexss.yml) for the server. Below will share through local network so you can cooperate.
Default server settings is host: 127.0.0.1:8080

```yml
server:
  host: 0.0.0.0
  port: 8888
```