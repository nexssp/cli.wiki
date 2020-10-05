## Implementation of the programming languages in Nexss Programmer

~~Nexss Programmer has now also installer for **Linux**. See: <https://github.com/nexssp/cli/blob/master/install/installNexssProgrammer.sh>~~
```sh
npm i @nexssp/cli -g # installs package globally
```
### Different linux distributions
From version 2.1.12+ you can now write configuration for separate distributions. For example below linux configuration handling 3 distributions for PHP (Oracle Linux, Ubuntu and Alpine):

```js
// If statement must be here for older versions nexss <2.1.12
if (require("fs").existsSync(`${process.env.NEXSS_SRC_PATH}/lib/osys.js`)) {
  const dist = require(`${process.env.NEXSS_SRC_PATH}/lib/osys`).dist;
  const distName = dist();
  switch (distName) {
    case "Oracle":
    case "Oracle Linux Server":
      languageConfig.compilers.php7.install = "microdnf install php";
      languageConfig.languagePackageManagers.composer.installation =
        "microdnf update && microdnf install curl && curl -s https://getcomposer.org/installer | php && mv composer.phar /usr/local/bin/composer";
      break;
    case "Alpine Linux":
      languageConfig.compilers.php7.install = "apk add php php7-json";
      languageConfig.languagePackageManagers.composer.installation =
        "apk update && apk install curl && curl -s https://getcomposer.org/installer | php && mv composer.phar /usr/local/bin/composer";
      break;
  }

  languageConfig.dist = distName;
} else {
  languageConfig.dist = "Ubuntu";
}

If there is no setup default will be Ubuntu if linux configuration is set.
```


Note: This is WIP version, however put more light on the subject.

Here is the information about how to implement new languages or expand current config for other OSes.
Please remember that if you are doing any changes to the languages configuration you need to recreate cache (once) by adding `--nocache` eg. `nexss myfile.go --nocache`. It will take a bit longer 

All configurations of the languages, compilers are installed on demand so for example if you run command `nexss myfile.go` and compiler of the go language is not there Nexss Programmer will install it for You.

The configuration files for the languages are in the folder `c:/Users/YourUsername/.nexss/languages/` 
Those files are written in JavaScript, however they are straight forward as need only to put different values on variables. We haven't use pure JSON as with this way it is more flexible.

So for example after you run the first program in **go** there will be added new language folder **language_go.git** in this case. Every folder contains:

- Folder **templates/** which of course contains templates for the language, 
  more here: <https://github.com/nexssp/cli/wiki/Files---Templates>
- File **nexss.php.errors.js** which contains error/solution definitions, more here:<https://github.com/nexssp/cli/wiki/Errors-Solutions> 
- File **php.win32.nexss.config.js** definition of the Windows OS.

Below can be defined but for now Nexss Programmer has defined only on Windows OS despite it's working also on **WSL - Windows Subsystem Linux**
- File **php.linux.nexss.config.js** definition of the Linux OS.
- File **php.darwin.nexss.config.js** definition of the Mac OS.

## Implement Linux and MacOS

Nexss Programmer is not prepared fully to work on Linux and MacOS however core code for Nexss Programmer is ready. You can implement it on your machine manually by configuring the Language files.

### Prepare environment

Nexss Programmer uses **Powershell** to install some of the compilers. For now it will be like that until full implementation of Linux and/or MacOS is done. To Install Powershell on Linux:

- [Install Powershell On Linux](https://docs.microsoft.com/pl-pl/powershell/scripting/install/installing-powershell-core-on-linux?view=powershell-7)
- [Install Powershell on MacOS](https://docs.microsoft.com/pl-pl/powershell/scripting/install/installing-powershell-core-on-macos?view=powershell-7)

### Config files

These should be straight forward as it takes some of the configuration from the Windows configuration files. Eg:

Change **php.linux.nexss.config.js** and/or **php.darwin.nexss.config.js** accordingly.

```js
//To add example later
```


Nexss will be run on **all OSes**, However for now there is only support for** Windows OS**.

Please consider donating to speed up process.

## Donate [![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=RP72WY9S6CM4L&source=url)

It is a great pleasure to work on the tools for everyone however it is a huge amount of work and the donations are always part of motivation which helps to move forward. There is still a lot of work to implement **Nexss PROGRAMMER** on the **Linux** and **MacOS**.

Please consider donating to the Nexss Paypal Account

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=RP72WY9S6CM4L&source=url) [![Donate](https://github.com/nexssp/cli/raw/master/nexss_kod_qr.png)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=RP72WY9S6CM4L&source=url)
