#muJava++ : An extension of [muJava](https://github.com/tradi/MuJava), A Mutation Testing Tool for Java

##What is _muJava++_?

**(IN CONSTRUCTION)**

##Mutation operators

**(IN CONSTRUCTION)**

##How to use it

In the [releases](https://github.com/saiema/MuJava/releases) section you can find the last release of _muJava++_. There will be three files, _mujava.jar_, _lib.zip_, and _default.properties.rar_. _muJava++_ works by taking all arguments from a _.properties_ file (you can call _muJava++_ with a path to such file or, if you don't, it will search for a _default.properties_ on its calling directory.

To run _muJava++_ you must execute it using the following command:

_java -cp <**MUJAVA++**>:<**LIBS**>:<**CASE**>:<**TESTS**> mujava.app.Main [**ARGS**]_ where 

* **MUJAVA++** is the path to _muJava++_'s jar.
* **LIBS** paths for each _.jar_ inside the lib folder.
* **CASE** is the path to where the classes of the program you want to use to generate mutants are. 
* **TESTS** is the path to where the classes of the _JUnit_ tests you want to use are. 
* **ARGS** can be one of the following
  *   \-p[roperties] <PATH> : to give a specific .properties file to mujava++
  *   \-o[perators] : prints all mutation operators information
  *   \-h[elp] : prints mujava++ help

Calling _mujava.app.Main_ with no argument is equivalent as calling with _mujava.app.Main \-p default.properties_

##[Properties files](https://github.com/saiema/MuJava/wiki/Properties-files)