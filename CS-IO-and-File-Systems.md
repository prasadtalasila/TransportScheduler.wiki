## IO module
The IO module is the main mechanism in Elixir for reading and writing to standard input/output (```:stdio```), standard error (```:stderr```), files, and other IO devices. 
```elixir
IO.puts("hello world") #hello world

IO.gets("yes or no? ")
yes or no? yes
"yes\n"

IO.puts(:stderr, "hello world") #hello world (In order to write to the standard error device)
```
## File module
The File module contains functions that allow us to open files as IO devices. By default, files are opened in binary mode.
```elixir
{:ok, file} = File.open("filename", [:write]) # {:ok, #PID<0.47.0>}
IO.binwrite(file, "Content of the file") #:ok
File.close(file) #:ok
File.read("filename") #{:ok, "Content of the file"} (returns the tuple)
File.read!("filename") #{"Content of the file"} (just returns the content present in the file)
```
Notice that the version with ```!``` returns the contents of the file instead of a tuple, and if anything goes wrong the function raises an error. The version without ```!``` is preferred when you want to handle different outcomes using pattern matching. However, if you expect the file to be there, the variation with ```!``` is more useful.

The ```File``` module also provides many functions to work with the file system which are named after their UNIX counterparts. Some of the functions are given below - 
```elixir
File.rm("filename") #:ok
File.mkdir("sample_dir") #:ok
File.cp_r("sample_dir", "sample2_dir") #{:ok, ["sample2_dir"]}(copies files and directories of sample_dir to sample2_dir recursively)
File.rm_rf("sample_dir") #{:ok, ["sample_dir"]}(removes files and directories recursively)
```
For further knowledge on using the File module, please visit [File module](https://hexdocs.pm/elixir/File.html#rm/1).
## Path module
The majority of the functions in the ```File``` module expect paths as arguments. The Path module provides facilities for working with such paths.
```elixir
Path.join("student", "notebooks") # student/notebooks
Path.expand("~/student") returns "/home/surya/student" 
```
The Path module also takes care of different operating systems. Elixir automatically converts slashes ```(/)``` into backslashes ```(\)``` on Windows when performing file operations. 
For more information on using the Path module, please refer [Path module](https://hexdocs.pm/elixir/Path.html).