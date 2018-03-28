Useful references to the project.    

### Elixir Libraries ###
[hex](https://hex.pm/) package manager for Elixir and Erlang    
[Compilation on GitHub](https://github.com/h4cc/awesome-elixir)    
[workex](https://github.com/sasa1977/workex) - message load control for an Elixir process    
[flowex](https://github.com/antonmi/flowex) - module for flow-based programming and railway oriented programming    
[gen_stage](https://github.com/elixir-lang/gen_stage) - specification for exchanging events between producers and consumers. Also see [flow](https://github.com/elixir-lang/flow)    
[briefly](https://github.com/CargoSense/briefly) - temporary files for an Elixir process    
[porcelain](https://github.com/alco/porcelain) - process management in Elixir    
[dialyxir](https://github.com/jeremyjh/dialyxir) - static type analysis library in Elixir    
[statsd](https://github.com/etsy/statsd) - Metrics aggregation server    
statsd clients in Elixir - [statix](https://github.com/lexmag/statix), [ex_statsd](https://github.com/CargoSense/ex_statsd)    
[graphite](https://github.com/graphite-project/graphite-web) - stats visualization server    
[graphite-statsd](https://github.com/graphite-project/docker-graphite-statsd) - a combined statsd and graphite docker container    
[metrix](https://github.com/rwdaigle/metrix) - Elixir library to log custom application metrics    
[sentry](https://github.com/getsentry/sentry) - crash reporting and aggregation platform [docs](https://docs.sentry.io/)    
[exq](https://github.com/akira/exq) - job management library    
Rate limiters - [review](https://medium.com/learn-elixir/messages-overwhelming-b004fbdcaa2a), [ex_rated](https://github.com/grempe/ex_rated) and [hammer](https://github.com/ExHammer/hammer)    
Elixir registry - [docs](https://hexdocs.pm/elixir/master/Registry.html), [advantage of elixir registry](https://stackoverflow.com/questions/39012523/whats-the-benefit-of-registering-name-using-via-module-term-in-genserver-s), Restriction: Elixir registry is local to this computer, see [Jose Valim's answer](https://elixirforum.com/t/how-to-use-the-registry-for-global-process/3460)    
custom elixir registry using via module - [tutorial-1](https://m.alphasights.com/process-registry-in-elixir-a-practical-example-4500ee7c0dcc), [tutorial-2](https://medium.com/@StevenLeiva1/elixir-process-registries-a27f813d94e3)    
[swarm](https://github.com/bitwalker/swarm) - Distributed process registry with Erlang and Elixir API (recommended by Jose Valim)    
Erlang global process registry - Erlang global ([docs](http://erlang.org/doc/man/global.html), [stackoverflow](https://stackoverflow.com/questions/5319553/what-distributed-process-registries-are-available-for-erlang), [global vs gproc](http://erlang.org/pipermail/erlang-questions/2015-February/083175.html) ), [Elixir wrapper](https://github.com/mgwidmann/global), [global vs Registry](https://www.reddit.com/r/elixir/comments/6u2xdv/processregistry_vs_elixirregistry/)    
[Mnemonix](https://christhekeele.github.io/mnemonix/) - global key/value pair backed by DB    
[cachex](https://github.com/whitfin/cachex) - A powerful caching library for Elixir with support for transactions, fallbacks and expirations    
[pg2](http://erlang.org/doc/man/pg2.html) - distributed process groups in Erlang, [elixir port](https://github.com/antipax/repg2); prefer PG2 over global, see [tutorial](https://medium.com/@StevenLeiva1/elixir-process-registries-a27f813d94e3), [slides](https://speakerdeck.com/antipax/pg2-and-you-getting-distributed-with-elixir), [video](https://www.youtube.com/watch?v=_O-bLuVhcCA)    



### FSMs in Elixir/Erlang ###
[FSM](https://github.com/sasa1977/fsm) - an FSM inside Genserver    
Erlang - [gen_fsm](http://erlang.org/doc/man/gen_fsm.html), [gen_statem](http://erlang.org/doc/man/gen_statem.html)    
Elixir - [functional FSM](https://github.com/sasa1977/fsm), gen_state_machine[github](https://github.com/antipax/gen_state_machine), [ppt](https://github.com/antipax/gen_state_machine), [gen_fsm wrapper](https://github.com/pavlos/gen_fsm)     
Elixir Tutorial - [1](https://isotope11.com/blog/a-tour-of-finite-states-in-elixir-part-1), [2](https://isotope11.com/blog/a-tour-of-finite-state-machines-in-elixir-part-2)    
Data structures in Elixir -  [generic](https://github.com/meh/elixir-datastructures), [sorted set](https://github.com/SenecaSystems/sorted_set), [red black tree](https://github.com/SenecaSystems/red_black_tree)        


### RESTful API Implementation ###
[Atlassian Developers](https://docs.atlassian.com/confluence/REST/latest/)  
[JSON](http://www.json.org/)  
[Bocoup](https://bocoup.com/weblog/documenting-your-api)  
[Swagger](http://petstore.swagger.io/#/pet)  

### REST API Elixir ###
Maru - [repo](https://github.com/falood/maru), [overview](https://maru.readme.io/docs/overview)    

### Deployment in Elixir ###
Edeliver - [repo](https://github.com/boldpoker/edeliver)   
Environment variables - [how-to](http://blog.plataformatec.com.br/2016/05/how-to-config-environment-variables-with-elixir-and-exrm/)    
[DevOps in Elixir](https://www.erlang-solutions.com/blog/erlang-elixir-devops-from-the-trenches-why-we-felt-the-need-to-formalize-operational-experience-with-the-beam-virtual-machine.html)    

### Testing in Elixir ###
[Advice on mocks by Jose Valim](http://blog.plataformatec.com.br/2015/10/mocks-and-explicit-contracts/)    
ExUnit - built-in unit testing library [docs](https://hexdocs.pm/ex_unit/ExUnit.html)    
[mox](https://github.com/plataformatec/mox) - Mocks and explicit contracts in Elixir    
[double](https://github.com/sonerdy/double) - test double library in Elixir    
[bypass](https://github.com/pspdfkit-labs/bypass) - HTTP mock library    
[HTTP Performance Benchmark](https://github.com/denji/awesome-http-benchmark)    

### Elixir Tutorials ###
[Crash Course](http://elixir-lang.org/crash-course.html)    
Erlang in Elixir - [1](http://elixir-lang.org/getting-started/erlang-libraries.html), [2](https://elixirschool.com/lessons/advanced/erlang/)    
Concurrency in Elixir - [GenServer](http://elixir-lang.org/docs/stable/elixir/GenServer.html), [Agent](http://elixir-lang.org/docs/stable/elixir/Agent.html), [tutorial](http://www.akitaonrails.com/2015/11/22/observing-processes-in-elixir-the-little-elixir-otp-guidebook)    
Erlang Observer tool - [doc](http://erlang.org/doc/man/observer.html), [Guide](http://erlang.org/doc/apps/observer/observer.pdf), [illustration](http://www.akitaonrails.com/2015/11/22/observing-processes-in-elixir-the-little-elixir-otp-guidebook)    
Polymorphism in Elixir - [Protocols/Behaviors/Processes](https://www.djm.org.uk/posts/elixir-behaviours-vs-protocols-what-is-the-difference/)    
[Using Erlang Term Storage (ETS)](http://elixir-lang.org/getting-started/mix-otp/ets.html)    
ETS in-memory DB options - [docs](https://elixirschool.com/lessons/specifics/ets/), [mnesia docs](http://erlang.org/doc/man/mnesia.html), [review](https://blog.codeship.com/elixir-ets-vs-redis/)    
[Advice on using ETS](http://stackoverflow.com/questions/6918712/erlang-ets-tables-versus-message-passing-optimization-concerns)    
EEx - Embedded Elixir, to be used for obtaining station transit time functions from another module at run time [docs](https://hexdocs.pm/eex/EEx.html)    
Graceful GenServer shutdown in Elixir - [1](https://jbodah.github.io/blog/2017/05/18/implementing-graceful-exits-elixir/), [2](https://groups.google.com/forum/#!topic/elixir-lang-talk/vxOtIXdqiWw)    
[Elixir closures](https://www.amberbit.com/blog/2015/6/14/closures-elixir-vs-ruby-vs-javascript/)    
[Learn Erlang for Some Greater Good](http://learnyousomeerlang.com/content)    


### Elixir Process Model ###
[Concurrency in Erlang and Scala: The Actor Model](https://rocketeer.be/articles/concurrency-in-erlang-scala/)

### Profiling ###
observer - graphical tool for observing the characteristics of Erlang systems [doc](http://erlang.org/doc/apps/observer/users_guide.html), [tutorial](http://www.akitaonrails.com/2015/11/22/observing-processes-in-elixir-the-little-elixir-otp-guidebook),
 [observer_cli](https://github.com/zhongwencool/observer_cli), [remote access via SSH](https://mfeckie.github.io/Remote-Profiling-Elixir-Over-SSH/), 

[process_info](http://erlang.org/doc/man/erlang.html#process_info-2) for obtaining detailed information about each process    
Erlang application monitoring - [os_mon](http://erlang.org/doc/man/os_mon_app.html), [memory monitoring](http://erlang.org/doc/man/memsup.html)
[elixometer](https://github.com/pinterest/elixometer) - metrics generation library, see tutorials -[1](https://alexgaribay.com/2016/02/27/using-elixometer-with-phoenix/), [2](https://medium.com/@mschae/measuring-your-phoenix-app-d63a77b13bda)    
See the tools mentioned in this [travis issue](https://github.com/prasadtalasila/TransportScheduler/issues/28)    
useful libraries - [flame graphs](https://github.com/proger/eflame), [benchfella](https://github.com/alco/benchfella), [metrics](https://github.com/hahuang65/beaker), see [awesome-elixir debugging suggestions](https://github.com/h4cc/awesome-elixir#debugging)    
[Event Tracing in Erlang](http://jlouisramblings.blogspot.in/2011/10/using-event-tracer-tool-set-in-erlang.html)    
[Erlang design principles](http://erlang.org/doc/design_principles/des_princ.html)    
[Erlang efficiency guide](http://erlang.org/doc/efficiency_guide/introduction.html)    


### Transport Authorities / Datasets
[Massachusetts Bay Transportation Authority](https://github.com/mbta) - [concentrate](https://github.com/mbta/concentrate)    
GTFS parsers in Elixir - [serial](https://github.com/bhelx/gtfs), [Concurrent](https://github.com/propershark/concurrent_gtfs) 