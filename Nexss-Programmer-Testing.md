## Nexss Programmer testing framework - alpha version

### Example: Languages tests

#### Global parameters
**values**- extensions of languages [".js",".pl",".lua","tcl"]  
**startFrom** - eg: ".pl" - will start testing from the .pl ommiting the .js (handy in the development)  
**EndWith** - eg: ".lua" - will stop testing on .lua (handy in the development)  
**ommit** - eg: [".pl",".lua"] - will ommit these 2 languages..  
#### Each Test parameters
* title - display during testing, the title for the test  
* type - shouldContain, shouldNotContain (self explanetory)  
* params - [commandToExe, StringOrRegularExpression, options]  

    - commandToExe - eg: `nexss file add Default${ext} --t=default --f`   - where ${ext} will be replaced by the actual value
    - StringOrRegularExpression - eg: `OK  File (.*) has been created`   - regular expression which need to be found OR shouldn't be there (depends on **shouldContain** or **shouldNotContain**)
    - options - for now only options.chdir is available eg: `{chdir: "MyTestProject"}`

```js
module.exports = {
  values,
  startFrom: "",
  endsWith: "",
  omit: [
    ".html", // No json parsing
    ".json", // To Add combine json
    ".tcl",
    ".pd",
    ".scala",
    ".hs",
    ".kts",
    ".vbs",
    ".wsf"
  ],
  tests: [
    {
      title: "Test Compilers",      
      tests: [
        {
          title: "Creating file for ${ext}",
          type: "shouldContain",
          params: [
            "nexss file add Default${ext} --t=default --f",
            "OK  File (.*) has been created"
          ]
        },
        {
          title: "Test without Unicode",
          type: "shouldContain",
          params: ["nexss Default${ext}", `"test":(.*)"test"`]
        },
        {
          title: "Test Unicode characters",
          type: "shouldContain",
          params: ["nexss Default${ext} --test", `"test":(.*)"test"`]
        }
      ]
    }
  ]
};

```