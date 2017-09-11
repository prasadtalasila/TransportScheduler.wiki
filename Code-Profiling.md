# Elixir Application Profiling
Through Erlang bindings many of Erlang's profiling tools can be used in elixir applications to find bottlenecks.

| Tool | Results | Size of Result | Effects on Program Execution Time | Records Number of Calls | Records Execution Time | Records Called by | Records Garbage Collection |
|---|---|---|---|---|---|---|---|
|fprof | Per process to screen/file | Large | Significant slowdown | Yes | Total and own | Yes | Yes |
|eprof | Per process/function to screen/file | Medium | Small slowdown | Yes | Only total | No | No |
|cover | Per module to screen/file | Small | Moderate slowdown | Yes, per line | No | No | No |
|cprof | Per module to caller | Small | Small slowdown | Yes | No | No | No |

### fprof  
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
mix profile.fprof --caller --details -e SB.runner\(10,\"a\"\)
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

### eprof  
eprof provides time information of each function used in the program. No call graph is produced, but eprof has considerable less impact on the program it profiles.

Usage:  
On can use ExProf which is an Elixir wrapper around eprof.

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

Preliminary Profiling with cover or cprof

If the program is too large to be profiled by fprof or eprof, the cover and cprof tools can be used to locate code parts that are to be more thoroughly profiled using fprof or eprof. cover provides execution counts per line per process, with less overhead than fprof. Execution counts can, with some caution, be used to locate potential performance bottlenecks.

cprof is the most lightweight tool, but it only provides execution counts on a function basis (for all processes, not per process).

Usage:
