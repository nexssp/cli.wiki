Nexss PROGRAMMER also shows possible solutions to the issue you may come up during development. You can also configure your own errors solutions definitions (regexp or string) in the **_nexss.yml** config file eg:

![nexssProgrammer-errorSolutionExample](https://user-images.githubusercontent.com/53263666/72731826-bff62680-3b94-11ea-8113-568a56eea9c1.png)

### Syntax
**"error (.*?)":"solution text <found1>"** or if you will not include (.*?) then <found1> won't be replaced.  

Example: "xyz '(.*?)' abc" - this will find eg "xyz '**myerror**' abc" - the \<found1\> will have value **myerror**

### Language Config Example 
Each Language has file with errors definition eg for c++: C:/Users/mapoart/.nexss/languages/language_cpp.git/**nexss.cpp.errors.js** and looks like below:
```js
module.exports = {
  "warning: unused variable '(.*?)'":
    "Variable '<found1>' is declared but never used. Please delete variable declaration or use it somewere in your code.",
  "second error":"second solution" //...
};
```

### Custom for each project

You can add or ovewrite already defined errors in the _nexss.yml like example below. Below will overwrite the same error solution as defined on the language so you can have possibility to display different error solutions per projects/packages.

```yml
errors:
  "address already in use :::(.*?)\r\n": "Find process and kill it by: nexss ps find port <found1> && nexss ps stop <founded pid>"
```

