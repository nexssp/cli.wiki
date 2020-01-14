You can easy add testing to your incoming data by flag `--test`

`nexss myfile.js --test` 

This will add some extra tests:

```json
{
   "number": 369369,
   "string": "This is string",
   "Unicode": "½¼¾¿®¢£¤¥§óęśćźżÓŚĆŹŻäöüß€яшдфгчйкльжѠ"
}
```
Example:

`nexss src\my.cpp --test` # This is with the template HelloWorld.cpp

```json
{"start":1579006843743,"cwd":"C:\\xdata\\FinalTestNexss\\FileTest","debug":true,"_":
[],"test":true,"number":369369,"string":"This is string","Unicode":
"½¼¾¿®¢£¤¥§óęśćźżÓŚĆŹŻäöüß€яшдфгчйкльжѠ","transformWorks":"ąęćśŻó",
"outputCPP":"Hello from C++ 17!"}
```