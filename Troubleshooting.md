## Nexss Command issues

ERROR: Could not find 'nexss' script in 'bin' folder, aborting...

You are running 'nexss' command in the Nexss Programmer installation folder eg. **c:\Users\mapoart\\.nexss\cli**  
Solution: Please move to other folder as you cannot run from it.

## Languages Related
### Auto Hot Key Language (.ahk)

When you add file to the Nexss Programmer Project and run, you need to correct the path of the imported library for **JSON** (add **src/** at the beginig).

## Windows 7 Issues

To Install Powershell you need to install WMF5.1 from Microsoft Website: [WMF 5.1 - Windows Management Framework](http://aka.ms/wmf5download)

## Powershell Issues

if you have an issue like: "execution of this script is disabled" OR "get-help about_signig" you may want to run **`Set-ExecutionPolicy RemoteSigned -scope CurrentUser`** on your **PowerShell** terminal.