### Variable Names
* All the variables will be named using snake case and will always start with a lower case alphabet.  
  
### Function Names
* All function names will follow snake case and will begin with a lower case alphabet.

#### Private Function Names
* No specific convention other than those that of Function names are follwed.

### Module Names
* The Naming of all the modules will be done in camel case while the ".ex" or ".exs" files in which the modules are defined will be named in snake case of the Module name.

* The name of the module will be prefixed by its package hierarchy.
eg: For module TeslaModelX in the package hierarchy Vehicle.Car would be defined as Vehicle.Car.TeslaModelX

#### Structure Names
* Presently there is no convention being followed regarding the names of Structures.

#### Sub Module Names 
* Elixir allows one to define sub modules within a module by this does not have any significance above semantics as the sub module will be defined as a top level module with the name of the parent module followed by a dot prefixed. This need not imply an relation between the parent and child module, hence in the project no module will be defined within another module as it does not provide any benefit at least in case of this project.

* Another reason sub modules will not be used as one can straight away define a module with the parent module name prefixed to imply any semantic relation.

#### Filenames
* The file name of a module will not be prefixed with the package hierarchy as it is already clear by the directory structure which it resides in.

#### Packaging
Since there is no standard implementation of packages in elixir to obtain a logical arrangement of the various application modules the following conventions will be followed.

* All modules that implement or are involved in the implementation of a particular feature or working aspect of the application will be maintained in a package (directory) named as the particular feature or working aspect.

* Any Behaviours defined for a particular module will be maintained in the same package as the module whose behaviour it defines.


