Page Outline
* Generate a new mix project
* Create Elixir module
* Modify to add application structure - mix.exs, Application.ex
* Basic mix commands
* Life cycle of mix commands
* Application (mix) configuration
* Application dependencies
    * Multilevel dependencies
    * Dedicated configuration for each dependency

## Application Configuration
Elixir applications typically have files with two kinds of extensions: ex and exs. When `mix compile` is executed, files with ex extension are compiled to corresponding .beam files. The files with .exs extension are treated as script files. These script files are not compiled; they are interpreted at run-time (see [the explanation](https://elixir-lang.org/getting-started/modules-and-functions.html#scripted-mode)).

Hence, config/config.exs files remain as text files. These files can be modified before each run of the Elixir application. Even [Phoenix blog](http://phoenixframework.org/blog/config) recommends this form of configuration.

---

**Other alternatives exist. But they are not recommended.**     

For the sake of completeness, the alternative ways of configuring Elixir apps are listed below.
1. Elixir does not support reading config from text files. See [stackoverflow](https://stackoverflow.com/questions/38702094/handling-configuration-values-in-mix) for explanation. However, it is possible to write a module to parse a json, ini config file. We can then repeatedly call the functions of this module to give us correct configuration values. See [a gist](https://gist.github.com/bitwalker/a4f73b33aea43951fe19b242d06da7b9) for some ideas in this direction.

1. A more simpler approach exists in terms of Erlang's [sys.config](http://erlang.org/doc/man/config.html) module. See the [tutorial](https://mtod.org/anxibits/post/2014-12-12-little-known-fact-about-erlang-sys-config/). The values stored in `sys.config` can be retrieved in an application using Application.get_env/3 ([docs](https://hexdocs.pm/elixir/Application.html#get_env/3), [example](https://stackoverflow.com/questions/35725536/how-to-read-config-variable-in-phoenix-elixir)).

1. If we want the standard INI style for specifying the configuration variables, then we can use conform ([github](https://github.com/bitwalker/conform) and [docs](https://hexdocs.pm/conform/getting-started.html)). See the [tutorial](https://medium.com/@jeffweiss/continuous-delivery-for-elixir-part-3-conform-is-the-new-norm-f6a2e8552bff).

1. For the list of packages that handle application configuration, please see [awesome elixir](https://github.com/h4cc/awesome-elixir#configuration).


---

Questions to answer:
1. How to send messages between processes of an elixir application and processes created by its dependencies? Is there any extra overhead in doing this kind of messaging vs messaging between processes of a single application?
1. How to create an application and its dependencies under one mix project?


#### References
1. Mix configuration tutorials - [part 1](https://www.erlang-solutions.com/blog/elixir-module-attributes-alchemy-101-part-1.html), [part 2](https://www.erlang-solutions.com/blog/from-elixir-mix-configuration-to-release-configuration-alchemy-101-part-2.html), [part 3](https://www.erlang-solutions.com/blog/fault-tolerance-doesn-t-come-out-of-the-box-alchemy-101-part-3.html)    
1. https://www.amberbit.com/blog/2016/5/10/creating-elixir-libraries-as-otp-applications/    
1. https://www.amberbit.com/blog/2017/9/22/elixir-applications-vs-extra_applications-guide/    
