## Nexss Programmer on Windows 7 or 8.1

### Windows 7 Important note

**"After January 14, 2020, PCs running Windows 7 no longer receive security updates. Therefore, it's important that you upgrade to a modern operating system such as Windows 10, which can provide the latest security updates to help keep you and your data safer. "**

**Windows 7** support ended by [Microsoft](https://support.microsoft.com/en-us/help/4057281/windows-7-support-ended-on-january-14-2020) on _**January 14, 2020**_. Please read more here on Microsoft Website: [Windows 7 End Support - Jan 14, 2020](https://support.microsoft.com/en-us/help/4057281/windows-7-support-ended-on-january-14-2020)

To make work Nexss Programmer on Windows 7 or 8.1 you need to install manualy **[Powershell](https://docs.microsoft.com/en-us/powershell/)** and **[Scoop](https://scoop.sh/)**.

### WMF 5.1 - Windows Management Framework

#### .NET Framerwork 4.8

Windows 7 - [Win 7 .NET Framework 4.8](https://go.microsoft.com/fwlink/?linkid=2088631)

Windows 8.1 - [Win 8.1 .NET Framework 4.8](https://go.microsoft.com/fwlink/?linkid=2088632)

#### WMF 5.1 (32-bit or 64-bit)

##### Windows 7

- 64-bit - [Win7AndW2K8R2-KB3191566-x64.ZIP](https://go.microsoft.com/fwlink/?linkid=839523)
- 32-bit - [Win7-KB3191566-x86.ZIP](https://go.microsoft.com/fwlink/?linkid=839522)

##### Windows 8.1

- 64-bit - [Win8.1AndW2K12R2-KB3191564-x64.msu](https://go.microsoft.com/fwlink/?linkid=839516)
- 32-bit - [Win7-KB3191566-x86.ZIP](https://go.microsoft.com/fwlink/?linkid=839521)

##### More information on WMF 5.1 (Windows Management Framework)

WMF 5.1: [More information on Install and Configure WMF 5.1](https://docs.microsoft.com/en-gb/powershell/scripting/wmf/setup/install-configure?view=powershell-7)

### Scoop

After you got at least Powershell 5 working please run commands:

```ps1
Set-ExecutionPolicy RemoteSigned -scope CurrentUser # Enable Powershell
iwr -useb get.scoop.sh | iex # Installs Scoop Package Manager
scoop install nodejs-lts git
```

Now you are ready to install Nexss Programmer. Please go to [Quick Start](Quick-Start.md)
