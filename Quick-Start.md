## NPM

```sh
npm i @nexssp/cli -g
```


## Other ways of installation

### Linux

~~Please notice that for Linux not all languages are implemented. We have only tested the Ubuntu.~~
- We are now on testing Nexss Programmer on: _**Alpine, Amazon Linux, Arch, CentOS, Debian, Fedora, Mint, openSuse, Oracle Linux, Ubuntu**_..

**Linux installer**: <https://github.com/nexssp/cli/blob/master/install/installNexssProgrammer.sh>


### Windows

Please run this command from **Powershell** (Best is version 6 but also 5 will work):

Install from **Powershell**: 
```sh 
Set-ExecutionPolicy Bypass -Scope Process -Force; iwr -useb nexss.com/installProgrammer | iex 
```

If you are having errors about tls/ssl channel please run first:  
```sh
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
```
