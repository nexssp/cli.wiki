.nexss files allow to run Nexss Programmer packages through files and not use .yml. In many cases this can be much better solution. You can also use them to develop Nexss Programmer sequences etc.

## preVars

Nexss Programmer can have predefined preVars which modify source based on the static variables. The variables start as #!PLATFORM. for example

example below: **#!PLATFORM** will be converted to _**aix, darwin (Mac), freebsd, linux, open bsd, sunos, win32.**_
```.nexss
vlang-#!PLATFORM.json 
```