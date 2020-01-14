```sh
nexss file list # list files for actual project (the same as nexss f l)
nexss file add # add file with selection
nexss file add myfile.js --template notdefault.js
```

When file has additonal file like abc.ahk has abc.ahk.js extra operations will be performed like: copy files, shell commands

```js
// additional info for templates like copy extra libraries.
// in this case library needs JSONParser.ahk so lets specify it.
const config = {
  files: ["3rdPartyLibraries/JSONParser.ahk"],
  commands: ["ls -la"]
};

module.exports = config;
```