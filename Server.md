Nexss Programmer allows you to **share your work and cooperate** with other colleagues, friends etc. so others can see your issues immediately through network.

```sh
nexss start --server # this will start the server 
nexss myfile.jl --server # this will serve the result of myfile.jl to the network so you can open browser and see results http://localhost:8080/

# Default configuration is localhost:8080, but you will see this on the console
```

examples of urls:
`http://localhost:8080/mysequence1` # this will run sequence **mysequence1**  
more about: [sequences](Sequences)

Change configuration (_nexss.yml) for the server. Below will share through local network so you can cooperate.
You don't need to pass these parameters to start the server. Default server settings is host: **127.0.0.1:8080**

keep exactly the same indentation for **host** and **port**
```yml
server:
  host: 0.0.0.0
  port: 8888
  key: "./key.pem" # optional but key.pem file must exist
  cert: "./cert.pem" # optional but cert.pem file must exist
```
Server serve the nexss results from sequences or just from the project, but also reads files:

**html**: "text/html",  
**jpeg**: "image/jpeg",  
**jpg**: "image/jpeg",  
**png**: "image/png",  
**js**: "text/javascript",  
**css**: "text/css",  
**ico**: "image/x-icon"


