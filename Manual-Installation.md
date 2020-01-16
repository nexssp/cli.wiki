Please install [Git](https://git-scm.com/) and [NodeJS](https://nodejs.org/) first.

**WINDOWS USERS:** Nexss Programmer is using Scoop for installing language related compilers, builders etc. If you have issues with older system(s) please use **Powershell** with Powershell Core and .NET Framework 4.5. More inforamtion please see:
[Scoop Website](https://scoop.sh/) or [Scoop Quick Start](https://github.com/lukesampson/scoop/wiki/Quick-Start)

## FIRST TIME USERS Please run below command first!!
Run this command first: `Set-ExecutionPolicy RemoteSigned -scope CurrentUser`

**notice:** if you have an issue like: "_**execution of this script is disabled**_" OR "_**get-help about_signig**_" you may want to run **`Set-ExecutionPolicy RemoteSigned -scope CurrentUser`** on your **PowerShell** terminal.

```sh
# You need to be in the directory with write permission.
# for example: Your home directory **c:\Users\YourNickname\**)
git clone --recurse-submodules https://github.com/nexssp/cli.git
cd cli
npm link
cd ..
nexss
                ____
|..          | |             ``..      ..''             ..''''             ..''''
|  ``..      | |______           ``..''              .''                .''
|      ``..  | |                 ..'`..           ..'                ..'
|          ``| |___________  ..''      ``.. ....''             ....''
Programmer 2.0.6, NodeJS v12.13.1
...
Here will be menu displayed with your options.
```