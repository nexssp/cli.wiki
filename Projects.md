
```sh
nexss project new projectName # Or nexss p new projectName
```

## Project structure

```txt
/
win32/ - platform specific for Windows
darwin/ - platform specific for MacOS
linux/ - platform specific for Linux
src/ - main source for all platforms if platform folder does not exist
_nexss.yml - file with the configuration for src. Each platform specific has own configuration
config.env - optional environment variable file
```

note: you can create platform specific code just to create new project inside the folder eg `nexss p new win32`

## Environment variables

You can add evironment variables for particular project by adding the config.env file like that:

```env
<!-- config.env -->
MYENV1=myvar
```

