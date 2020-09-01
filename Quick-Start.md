## Linux

Please notice that for Linux not all languages are implemented. We have only tested the Ubuntu.

**Linux installer**: <https://github.com/nexssp/cli/blob/master/install/installNexssProgrammer.sh>


## Windows

Please run this command from **Powershell** (Best is version 6 but also 5 will work):

Install from **Powershell**: 
```sh 
Set-ExecutionPolicy Bypass -Scope Process -Force; iwr -useb nexss.com/installProgrammer | iex 
```

If you are having errors about tls/ssl channel please run first:  
```sh
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
```
## Switch between Nexss Programmer versions

```sh
# Switch between Nexss Programmer versions
nexss --update master # latest version
nexss --update 2.1
nexss --update 2.0
```

## Working with Powershell

If you need Powershell latest stable version : [Powershell](https://github.com/PowerShell/PowerShell#get-powershell) 


If you have 2 versions of Powershell installed (5 and 6) you can easy switch between them.

![image](https://user-images.githubusercontent.com/53263666/72800507-d1e4d180-3c47-11ea-904d-182a0101dbf9.png)

more about Powershell, like color changing: [Powershell](Powershell)