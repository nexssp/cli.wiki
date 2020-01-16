To install all packages dependencies run `nexss pkg init`. It will run specified `init` command in the package/Nexss Programmer Project.

## App

### App/Run

Languages used: **Auto Hot Key (.ahk)**

Runs application. For help run `nexss App help`

#### Examples

```sh
nexss App/Run --app="code c:/myfolder" # Opens VSCode and opens folder c:/folder
nexss App/Run --app="explorer" # Opens Explorer
```

## Blender

Video Quick Tutorial: [Render in Blender from Nexss Programmer](https://youtu.be/1lT_chj4_2Y)

help: `nexss Blender help`

Render results/data from **nexss PROGRAMMER** directly in **Blender**. Just add `nexss pkg add Blender` to your Nexss Programmer Project and you are ready to go. More here in this video tutorial: [Blender from Nexss Programmer Data](https://youtu.be/1lT_chj4_2Y)

### Parameters

- width
- height
- objectName - Name of object in the scene to modify
- renderData - String which contains data to render, otherwise it contains datetime stamp.
- renderFilename
- colorMode [‘BW’, ‘RGB’, ‘RGBA’]
- compression (0-100)

This needs to specified compiler part (but when you use to copy and modify package for your needs --copyPackage it is already done there. You don't need to do it) eg:

```yml
files:
  - name: src/yourScript.py
    compiler: blender yourBlenderScene.blend --background
```

```sh
# Below command will copy package to your current folder. (--copyPackage)
nexss pkg add Blender --copyPackage --saveNexss --forceNexss
# You can use it like: nexss Blender (the same as global package) but it will take local
# Now you can adjust the copied code to your needs.

```

## Clipboard

`nexss Clipboard`
`nexss Clipboard help`

Languages used: **NodeJS (.js)** (+installed <https://github.com/sindresorhus/clipboardy>) OR Second example **Auto Hot Key (.ahk)**

```sh
nexss Clipboard # displays clipboard data
nexss Clipboard --write="This is cache long story"
nexss Clipboard --fields="cwd"
nexss Clipboard --fields="firstname,lastname"

## TODO: Clipboard multiple: see below

nexss Clipboard --push="Multiple Clipboard"
nexss Clipboard --list # displays list with unique ids
nexss Clipboard --delete uniqueId # removes item from Clipboards list

```

## Convert

### Convert/VideoToGif

Convert Video file to animated gif

Languages used: **Node JS (.js) and Python (.py)**

Technologies used:  
**MoviePy** <https://zulko.github.io/moviepy/>

## Examples

```sh
nexss Convert/VideoToGif --file=myfile.mp4
nexss Convert/VideoToGif --file="Diving - 347.mp4" --fps=1
```

## Data

There are at least 2 ways of modifying data in Nexss Programmer.

- You can **modify data in each program** (any languag you like) by changing/modify files
- You can use this package **Data** which make operations on _Nexss Programmer data_ which is default **JSON** passed between modules.
