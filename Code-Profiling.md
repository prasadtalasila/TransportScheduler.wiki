## Elixir Application Profiling using erlang profiling tools
Through Erlang bindings many of Erlang's profiling tools can be used in elixir applications to find bottlenecks.

| Tool | Results | Size of Result | Effects on Program Execution Time | Records Number of Calls | Records Execution Time | Records Called by | Records Garbage Collection |
|---|---|---|---|---|---|---|---|
|fprof | Per process to screen/file | Large | Significant slowdown | Yes | Total and own | Yes | Yes |
|eprof | Per process/function to screen/file | Medium | Small slowdown | Yes | Only total | No | No |
|cover | Per module to screen/file | Small | Moderate slowdown | Yes, per line | No | No | No |
|cprof | Per module to caller | Small | Small slowdown | Yes | No | No | No |

### 1.fprof  
fprof provides the most detailed information about where the program time is spent, but it significantly slows down the program it profiles. fprof measures the execution time for each function, both own time, that is, how much time a function has used for its own execution, and accumulated time, that is, including called functions. The values are displayed per process. You also get to know how many times each function has been called.

Usage:  
Via Elixir wrapper for fprof

To submit a script of a module function for profiling:
```shell
$ mix profile.fprof -e ModuleName.FunctionName\(parameters..\)  
$ mix profile.fprof ScriptName arg1 arg2 arg3
```

Via Elixir binding for fprof
```elixir
:fprof.apply(&function_to_be_profiled/number_of_function_parameters, [])
:fprof.profile()
:fprof.analyse(opts)
```

It is also possible to monitor only select processes.
```elixir
#If the procs option is not included all processes spawned by self() including  
#itself will be profiled till trace(:stop)
:fprof.trace([:start,{procs: [pidList]}])
#Insert Code to perform operations.
:fprof.trace(:stop)
:fprof.profile()
:fprof.analyse(opts)

```

For Example to profile the Process messaging benchmarks with fprof one can either use

```shell
mix profile.fprof -e SB.runner\(10,\"a\"\)
```

or  

```elixir
def run_profile do
    SB.runner(10,"a")
end

:fprof.apply(&run_profile/0, [])
:fprof.profile()
:fprof.analyse([totals: true, details: true ])
```

Note:Output of the Example has not been included due to high size (exceeds hundred lines).
Extra filtering (parser) will be needed to filter out erlang specific function calls from the generated profile.

### 2.eprof  
eprof provides time information of each function used in the program. No call graph is produced, but eprof has considerable less impact on the program it profiles.

Usage:  
On can use ExProf which is an Elixir wrapper around eprof.

Add the dependency to mix.exs
```elixir
{:exprof, "~> 0.2.0"},
```

Then define a mix task

```elixir
defmodule Mix.Tasks.Profile do
  @shortdoc "Profile using ExProf"
  use Mix.Task
  import ExProf.Macro

  def run(_) do
    profile do: SB.runner(10,"a")
  end

end
```

The benchmark can be obtained with mix profile.

Note: Again erlang specific functions are also included in the profile hence will need to parsed out to obtain a cleaner elixir specific output.

### 3.cprof and cover (Needs to be expanded upon)
If the program is too large to be profiled by fprof or eprof, the cover and cprof tools can be used to locate code parts that are to be more thoroughly profiled using fprof or eprof. 

cover provides execution counts per line per process, with less overhead than fprof. Execution counts can, with some caution, be used to locate potential performance bottlenecks.

cprof is the most lightweight tool, but it only provides execution counts on a function basis (for all processes, not per process)


### 4.FlameGraphs for profiling
Add the dependency to mix.exs in the project root

```elixir
{ :eflame, ~r/.*/, git: "https://github.com/proger/eflame.git", compile: "rebar compile"}
```

If rebar is not installed

```shell
sudo apt install rebar
```

Get the dependency with
```shell
mix deps.get
```

To use eflame to get the flame graph follow the steps given below.  
1. Generating stacks.out
```elixir
:eflame.apply(&function_to_be_profiled/number_of_function_parameters, [])
```

For example:

```elixir 
def run_profile do
    SB.runner(10,"a")
end

:eflame.apply(&run_profile/0,[])
```

2. Generating the Flame graph (FlameGraphProfile.svg)
```shell
cat stacks.out | sort | uniq -c | sort -n -k1 | sort -k2 | awk '{print $2, "", $1}' > stacks.out
perl -pi -e 's#eflame:apply/5;rebar_core:process_commands/2;##' stacks.out
perl -pi -e 's#rebar_core:execute/.;##g' stacks.out
perl -pi -e 's#rebar_core:process_dir.?/.;##g' stacks.out
perl -pi -e 's#rebar_core:process_each/.;##g' stacks.out
perl -pi -e 's#rebar_core:run_modules\w*/.;##g' stacks.out
perl -pi -e 's#lists:\w+/.;##g' stacks.out
perl -pi -e 's#/\d+;#;#g' stacks.out
perl -pi -e 's#io_lib_pretty:[^;]+;##g' stacks.out
cat stacks.out | sort -k1 | flamegraph.pl --width=1430 > FlameGraphProfile.svg
```

Note: flamegraph.pl is available at https://github.com/proger/eflame

To view the generated FlameGraph open FlameGraphProfile.svg  

### 5.observer_cli
observer_cli replicates the GUI interface of the erlang observer module in the command line interface of elixir's interactive shell (iex). It provides a command line display of system information, application supervisor trees, process information, ETS tables and Mnesia tables.

To use the tool First add it to the dependencies.

```elixir
# mix.exs
def deps do
     [{:observer_cli, "~> 1.1.0"}]
   end
   def application do
     [applications: [:observer_cli]]
  end
```

Open elixir interactive shell using ```iex -S mix``` and run ```:observer_cli.start()```.
For more information refer to [https://github.com/zhongwencool/observer_cli](https://github.com/zhongwencool/observer_cli).


## Pure elixir based profiling tools  

### Benchfella
Benchfella is a profiling tool that can be used to find the time taken for the code snippets to run. The submitted code snippet is run for a huge number of iterations ( default 500000 ) and the average time taken for the code snippet is given in the output. The syntax to use this tool is quite similar to the ExUnit test syntax as it can be seen below.

To use it first it must be added as a dependency

```elixir
# in your mix.exs

defp deps do
  [{:benchfella, "~> 0.3.0"}]
end
```

All the profile tests are all put into a directory named bench in the root level of the mix project. Their names should match the pattern *_bench.exs.

For example

```elixir
# bench/basic_bench.exs
defmodule BasicBench do
  use Benchfella

  @list Enum.to_list(1..1000)

  bench "hello list" do
    Enum.reverse @list
  end
end
```

The benchmarks are run using ```mix bench``` giving the below output.

```sh
$ mix bench
Settings:
  duration:      1.0 s

## BasicBench
[13:23:58] 0/1: hello list

Finished in 3.15 seconds

## BasicBench
hello list      500000   5.14 µs/op
```

Each time `mix bench` is invoked a snapshot of that run is stored by benchfella. `mix bench.cmp` can be used to compare the performance of the tests  between any two snapshots ( by default the last two snapshots are taken ).


```sh
# Run 'mix bench' one more time.
# Each run automatically saves a snapshot in bench/snapshots.
$ mix bench
...

# 'mix bench.cmp' will read the two latest snapshots by default.
# You could also pass the snapshot files to compare as arguments.
$ mix bench.cmp -d percent
bench/snapshots/2015-03-26_01-17-17.snapshot vs
bench/snapshots/2015-03-26_01-19-30.snapshot

## ListBench
reverse list              -10.32%

## StringBench
reverse string dynamic    +2.26%
reverse string            +3.33%
```

Benchfella also has the capability to generate graphs to compare the run times between multiple snapshots.

```sh
# run the benchmarks twice
$ mix bench
...
$ mix bench
...

# 'mix bench.graph' works similarly to 'mix bench.cmp' except it can display
# all given snapshots on one graph.
$ mix bench.graph
Wrote bench/graphs/index.html

$ open bench/graphs/index.html
```


It also offers functionality similar to the ExUnit `setup all/0` and `setup/0` for any operations to be run before the tests.
for more information on the usage refer [https://github.com/alco/benchfella](https://github.com/alco/benchfella)


#### References
1. [References from profiling issue](https://github.com/prasadtalasila/TransportScheduler/issues/28)
1. [Elixir and Erlang Performance Monitoring](https://www.cogini.com/files/elixir-performance.pdf)
