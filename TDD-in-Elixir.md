Test Driven Development in Elixir follows the general rule of TDD: RED -> GREEN -> REFACTOR. 
This means that the tests are written first and run, resulting in a failure. The module is written after this and the tests are run again. This time, the tests are supposed to pass. After this, the code is refactored to make it smaller, faster and more efficient.

In this tutorial, we will make an elixir project and follow the TDD rule. The project uses **Maru**, which is a RESTful API for Elixir. This will help in understanding Maru better.

Elixir provides **ExUnit**, which is a tool for unit testing on modules. For testing on Maru modules, we will use Maru.Test along with ExUnit. 

This project is a very basic music player which creates a playlist, and you can add and delete music from it.
```shell
    $ mix new mp --module MP
    $ cd mp
```
This will create the needed folders in the project directory. To add the Maru dependency, we go to `mix.exs` and change the `deps` and `application` functions:
```elixir
    defp deps do
       [ {:maru, "~> 0.11"} ]
    end

    def application do
       [ applications: [:maru] ]
    end
```
Also, in `config.exs`:
```elixir
    config :maru, API,
       http: [port: 8880]
```
Finally, in shell:
```shell
    $ mix deps.get
```
This will add the dependency.

We will first start with the test for the Maru router. When the app starts, we want it to display, "Music Player started!". So the corresponding test:
```elixir
    defmodule APITest do
	
	use ExUnit.Case, async: true
	use Maru.Test, for: API 

	test "Starting the API" do
		assert "Music Player started!\n" = get("/mp") |> text_response
	end
    end
```
Running this should give a failure at this stage:
```shell
    17:52:44.974 [info]  Maru router `Elixir.MyAPP.API` defined in config but not loaded, ignore...
```
We now make the music player API:
```elixir
    defmodule API do
	use Maru.Router

	namespace :mp do
		get do
			{:ok, pid} = Registry.start_link()
			conn |> put_status(200) |> text("Music Player started!\n")
		end
	end
    end
```
This will, again, give an error as the `Registry` module has not been made yet. 
```shell
    Generated mp app

    10:25:29.978 [info]  Starting Elixir.API with Cowboy on http://127.0.0.1:8880


    1) test Starting the API (APITest)
     test/mp/api_test.exs:6
     ** (UndefinedFunctionError) function Registry.start_link/0 is undefined or private
     stacktrace:
       (mp) Registry.start_link()
       (mp) lib/mp/api.ex:7: API.endpoint/2
       (mp) lib/mp/api.ex:1: API.call/2
       test/mp/api_test.exs:4: APITest.make_response/3
       test/mp/api_test.exs:7: (test)

.

    Finished in 0.06 seconds
    2 tests, 1 failure

    Randomized with seed 14499
```
Now, we make tests for `registry.ex`:
```elixir
    defmodule RegistryTest do
	use ExUnit.Case

	test "Add music to player" do
		Registry.start_link
		song1 = {"In The End", "Linkin Park", "Hybrid Theory", "2000"}

		assert Registry.put(song1) == :ok
	end

	test "Delete music from player" do
		Registry.start_link
		song1 = {"In The End", "Linkin Park", "Hybrid Theory", "2000"}

		Registry.put(song1)
		assert Registry.delete(song1) == :ok
	end
    end
```
And this should fail again. We now make the Registry:
```elixir
    defmodule Registry do
	use GenServer, async: true

	def start_link do
		GenServer.start_link(__MODULE__, :ok)
	end

	def put(song) do
		GenServer.cast(__MODULE__, {:put, song})
	end

	def lookup_song(song) do
		GenServer.call(__MODULE__, {:lookup_song, song})
	end

	def delete(song) do
		GenServer.cast(__MODULE__, {:del, song})
	end

	def init(:ok) do
		table = :ets.new(:playlist, [:named_table, read_concurrency: true])
		{:ok, table}
	end

	def handle_call({:lookup_song, song}, _from, table) do
		{:reply, :ets.lookup(table, elem(song, 0)), table}
	end

	def handle_cast({:del, song}, table) do
		:ets.delete(table, elem(song, 0))
		{:no_reply, song, table}
	end

	def handle_cast({:put, song}, table) do
		:ets.insert(table, song)
		{:no_reply, song, table}
	end

    end	
```
The Registry module has been implemented using GenServer. The records in this, i.e., the state of the GenServer are maintained by an ETS table. ETS tables are generally used to implement caches in GenServers. Now, the tests should run effectively.
```shell
    $ mix compile
    $ mix test

    18:10:18.658 [info]  Starting Elixir.API with Cowboy on http://127.0.0.1:8880
    ....

    Finished in 0.07 seconds
    4 tests, 0 failures

    Randomized with seed 707096
```
After this, the code can be refactored as needed.
One reason to refactor code is to improve modularity. So we can implement new features for the music player by defining functions in another module and importing them here. We make a new file, `functions.ex`:

```elixir
    defmodule Functions do
	def get_name(song) do
		elem(song, 0)
	end

	def get_artist(song) do
		elem(song, 1)
	end

	def get_genre(song) do
		elem(song, 2)
	end

	def get_year(song) do
		elem(song, 3)
	end
    end
```
And we import them in the Registry.

```elixir
    import Functions

    def handle_call({:lookup_song, song}, _from, table) do
		{:reply, :ets.lookup(get_artist(song)), table}
    end
```
One cycle of TDD has thus been completed. 


### References ###
1. [ExUnit cheatsheet](http://blog.lucidsimple.com/2016/01/31/exunit-cheat-sheet.html)    
