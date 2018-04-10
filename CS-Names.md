### Variable Names
* All the variables will be named using snake case and will always start with a lower case alphabet.  
* All placeholder variables (whose values do not get used) have "_" prefix.
* All the variables that get used exclusively by the logger statements get `l_` prefix.
   
### Function Names
* All function names will follow snake case and will begin with a lower case alphabet.

#### Private Function Names
* All private function names will begin with an underscore, follow snake case and start with a lower case alphabet.

### Module Names
* The name of the module uses camel case conventions.
* The name of the module will be prefixed by its package hierarchy. Each step in the hierarchy is separated by a dot character.
eg: For module TeslaModelX in the package hierarchy Vehicle.Car would be defined as Vehicle.Car.TeslaModelX

#### Structure Names
* The name should follow the camel case conventions with Struct as a suffix.

#### Sub Module Names 
* No module will be defined within another module as it does not provide any benefit at least in case of this project.    
    (Elixir allows one to define sub modules within a module but this does not have any significance above semanticsOn this project, a sub module will be defined as a top level module with the name of the parent module followed by a dot prefixed. This need not imply an relation between the parent and child module). 
* Module hierarchy is indicated using package prefix in the module name.


#### Packaging
* Package hierarchy is same as the module hierarchy including the naming conventions.
* The packages are only for code organisation; all code reuse happens via module fully qualified module name.
* All modules that implement or are involved in the implementation of a particular feature or working aspect of the application will be maintained in a package (directory) named as the particular feature or working aspect.
* Any Behaviours defined for a particular module will be maintained in the same package as the module whose behaviour it defines.



#### Filenames
* The file name of a module will be the last part of the module name (i.e., we do not use the module prefix).
* The name of a modules (usually expressed in camel case) shall be converted to snake case and used as an ".ex" or ".exs" file name.
