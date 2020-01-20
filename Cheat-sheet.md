## Parameters

```sh
# parameters with not alphanumeric characters like ,(comma) needs to be surrounded by " or '
nexss Data/Concat --concatFields="cwd,debug" 
```

## Global

```sh
nexss --version # eg. 2.0.6
nexss myprogram.js --fields="cwd,debug" # will display only cwd and debug data fields
nexss myprogram.js --field=cwd # will only display value of cwd (So current working directory)
```

## Files

```sh
# Without Nexss Programmer Project

nexss file # displays help for file and available commands
nexss file add randomfile.js #should show templates select helloWorld
nexss file add randomfile.js #this should show that file exists
nexss file add randomfile.js --template=x # also already exists
nexss file delete randomfile.js # Should  see You are not in the Nexss Programmer Project
rm randomfile.js # file is removed.
nexss file add randomfile.js --template=helloWorld # Adds new file from template HelloWorld
nexss randomfile.js # run file: Json should contain "NodeJSOutput":"Hello from NodeJS!

#With Nexss Programmer Project
nexss project new MyProject #should display among others 'Project 'MyProject' is ready'
cd MyProject
nexss file add my
```

```sh
nexss project new myproject # or nexss p new myproject
cd myproject
nexss start # OR nexss s OR nexss .     - run the project
nexss s --server # if you don't have specified server, this will start the server at 127.0.0.1
# path in the url becoming sequence eg.
# http://localhost:8080/myseq1/abc will load myseq/abc sequence
nexss s --verbose # this will display all extra information during run
nexss project info # or nexss p i - display info about project
```

# Packages (Nexss Projects)
```sh
nexss pkg list --json # list of available packages
nexss pkg l ocr --json # Search for OCR packages with json output
nexss package list video # List Video related packages
nexss pkg init # install all packages dependencies. It is run during first run of nexss.
# Add Packages/Actions
# Adds Show Desktop to the package
# copyPackage will copy Nexss Package to your project (and you can modify it).
nexss pkg add Keyboard --type="#d" --copyPackage --saveNexss --forceNexss 
```
# Specific language commands
```sh
nexss js # display all available specific language commands
nexss js pm # displays package managers available for JavaScript/NodeJS (select your language).
nexss js compilers # displays compilers
nexss js errors # displays errors and supports available for particular language
```

# Config (nexss config)
```sh
nexss config get --json
nexss config get --json --select sequences # for now the select only works with --json flag
# for --select only JSON works for now.
nexss config get --configPath c:/Users/mapoart/.nexss/packages/Demos/Start --select sequences --json 
```