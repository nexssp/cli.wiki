## Installing Packages (languages related)

You don't need to know the language packagemanager to install for example json package. Just do `nexss php search json` and it will display all json related packages. And then to install `nexss php install [package name]`

```sh
nexss js install nanomsg # if npm is not initialized it will automatically initialize the project
nexss js # displays commands for package panager for in this case JavaScript
nexss php install zeromq # for php will use composer
nexss exs install elixir # for elixir uses hexpm/mix
nexss pl install something # for perl using cpan and so on.. for other languages
```