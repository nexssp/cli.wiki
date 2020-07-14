## Compile and Run Program
Now almost [50 programming languages](https://github.com/nexssp/cli/wiki/Nexss-Programmer-Programming-Languages) implemented.

## Compile, execute programs from over 50 programming languages easy and fast

This will install the compiler and run your program. 
`nexss myprogram.php` or `nexss myprogram.js` # nexss myprogram.[language extension]

```sh
nexss myprogram.rs # This will download compiler (if not installed) and run rust program
nexss myprogram.java # The same just for java
... # And this is for almost 50 programming languages
```

## Use Error Solution Engine to speed up your learning and producing process..

Nexss Programmer allows you to configure solutions for the languages, so when error appears solution is automatically displayed with the error so you can fix it immediatelly.

![nexssProgrammer-errorSolutionExample](https://user-images.githubusercontent.com/53263666/72731826-bff62680-3b94-11ea-8113-568a56eea9c1.png)

more here: [Nexss Programmer - Errors Solutions](Errors-Solutions)

## Switch between language versions

Example:
```sh
nexss lua default compiler lua51 # for lua 5.1
nexss lua default compiler lua53 # for lua 5.3
nexss py default compiler python2 # for Python 2
nexss py default compiler python3 # for Python 3
nexss py default compiler blender # for Blender
nexss py default compiler Gimp
```

## Learn and produce from predefined templates for each programming language

```sh
nexss file add myprogram.js
```
![Nexss Programmer Select Template](https://user-images.githubusercontent.com/53263666/72731382-ebc4dc80-3b93-11ea-9d84-5ee136ab2e33.png)


more about: [Files](Files)

## Combine many languages with Nexss Programmer Project

more about: [Nexss Programmer Projects](https://github.com/nexssp/cli/wiki/Projects)

```sh
nexss project new My Project
nexss file add myfile.js # Then select Default or HelloWorld template
nexss file add myfile.r # The same Default or HelloWorld
nexss file add myfile.lua # The same here for the template
nexss start # will run the programs in sequence so each program can modify data and pass to another one
```
Below image shows concept of sequences by passing file by file (JSON). Data is passed as JSON (Default format).

**Default.[lang extension]** and **HelloWorld.[lang extension]** templates are the base for your new templates/files for JSON data.

```sh
nexss Nexss/PackageBrowser
```

![Nexss Programmer Sequence](https://user-images.githubusercontent.com/53263666/72731563-3d6d6700-3b94-11ea-9e1a-fc9168bcb9b3.png)

## Use already created packages/commands etc

Nexss contains packages folder which are nexss programmer commands/projects. If you wish create another command for nexss language or programs create new project anywere in the packages folder. (./nexss/packages/).

Let say you created folder **@dev** like: `c:/Users/yourusername/.nexss/packages/@dev/` You can create there projects and it will be accessable from nexss programs and projects.

### Nexss Language

```nexss
Id 
Mouse/Move --x=1 --y=2
@dev/MyModule --some=data
@dev/AnotherCustomModule
```

### Nexss Project

```yml
files:
  - name: Id
  - name: Mouse/Move --x=1 --y=2
  - name: @dev/MyModule --some=data
  - name: @dev/AnotherCustomModule
```


