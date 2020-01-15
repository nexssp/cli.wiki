### Errors Solutions

Nexss PROGRAMMER also shows possible solutions to the issue you may come up. You can also configure your own error parsers (regexp or string) in the \_nexss.yml config file eg:

```yml
errors:
  "address already in use :::(.*?)\r\n": "Find process and kill it by: nexss ps find port <found1> && nexss ps stop <founded pid>"
```

### Config Example 
```js
module.exports = {
  "warning: unused variable '(.*?)'":
    "Variable '<found1>' is declared but never used. Please delete variable declaration or use it somewere in your code."
};
```

![Nexss Programmer Errors Solutions Example](https://github.com/nexssp/cli/raw/master/wiki/nexssProgrammer-errorSolutionExample.png)