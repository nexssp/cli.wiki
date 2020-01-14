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
# Custom Data to pass in

You can add custom data to pass from _nexss.yml (config for nexss project) more here [Nexss Programmer Config](Config)

```yml
name: FileTest
debug: true
data:
  x: 1
  y: 2
files:
  - name: src/my.r
```
