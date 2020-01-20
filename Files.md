```sh
nexss file list # list files for actual project (the same as nexss f l)
nexss file add # add file with selection

# Predefined templates (which appears on the list) are passed without extension:
nexss file add myfile.js --template helloWorld 

# Absolute paths needs to have extension:
nexss file add myfile.js --template c:\templates\template1.js 
```

![nexssProgrammer-SelectTemplateExampleCLI](https://user-images.githubusercontent.com/53263666/72731382-ebc4dc80-3b93-11ea-9d84-5ee136ab2e33.png)

## File Templates - Languages configuration

Languages configuration are in the **c:/Users/\<yourusername\>/.nexss/languages/**

Sometimes template file needs extra libraries or files or commands to run. You can do this by creating the file (as example below) and specify:
- **files**: _Array_ ["folder/file","file.ext"] - files to copy
- **commands**: _Array_ ["mv source dest","ps"] - commands to run after files are copied
- **repos**: _Array_ this is just to keep repositories (nothing is run)
- **descriptions**: _Array_ - displays messages after file is added

Example: Template is name **Default.ahk**, so below file with config for the template is called **Default.ahk.js**

```js
const config = {
  files: ["3rdPartyLibraries/JSONParser.ahk"],
  commands: ["ls -la","some second command"],
  repos: ["https://github.com/dbohdan/jimhttp"],
  descriptions: [
    "This information will be displayed after all files are copied and commands run."
  ]
};

module.exports = config;
```
You also can use conditions like below: (example of **Elixir** language):

```js
const config = {
  files: ["mix.exs"],
  commands: [
    "IF exist src (cd src && mv mix.exs ../mix.exs && cd ..) else ( mix deps.get)"
  ],
  repos: [],
  descriptions: [
    "!!! You may see some warnings at the very first run of your Elixir program."
  ]
};

```


