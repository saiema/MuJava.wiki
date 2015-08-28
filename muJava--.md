#muJava++ : An extension of [muJava](https://github.com/tradi/MuJava), A Mutation Testing Tool for Java

##What is _muJava++_?

**(IN CONSTRUCTION)**

##How to use it

In the [releases](https://github.com/saiema/MuJava/releases) section you can find the last release of _muJava++_. There will be three files, _mujava.jar_, _lib.zip_, and _default.properties.rar_. _muJava++_ works by taking all arguments from a _.properties_ file (you can call _muJava++_ with a path to such file or, if you don't, it will search for a _default.properties_ on its calling directory.

To run _muJava++_ you must execute it using the following command:

_java -cp <**MUJAVA++**>:<**LIB**>:<**CASE**>:<**TESTS**> mujava.app.Console [**PROPERTIES PATH**]_ where 

* **MUJAVA++** is the path to _muJava++_'s jar.
* **LIB** is the path to the lib folder.
* **CASE** is the path to where the classes of the program you want to use to generate mutants are. 
* **TESTS** is the path to where the classes of the _JUnit_ tests you want to use are. 
* **PROPERTIES PATH** is the path to a _.properties_ you want to use.

Any _.properties_ file you want to use must have the following lines (order is not important)

(**UNDER CONSTRUCTION**)

* **path.original.source= <PATH>** : the path to the source files of the program you want to use to generate mutants, for example _src/_

* **path.original.bin= <PATH>** : the path to the class files of the program you want to use to generate mutants, for example _bin/_

* **path.tests.bin= <PATH>** : the path to the class files of the _JUnit_ tests you want to use, for example _bin/_

* **path.mutants= <PATH>** : the path where the mutants will be saved, for example _mutants/_

* **mutation.basic.tests= <QUALIFIED CLASS NAMES>** : the test classes you want to run, using fully qualified names like _a.b.C_ and separated by a space when you want to run more than one _JUnit_ test class.

* **mutation.advanced.allowedPackagesToReload=[PACKAGES]** : this is an optional argument that is used to improve the performance, since only one VM is used, mutated classes must be reloaded during runtime. But to properly link the reloaded mutated class, all related classes must also be reloaded. This argument tells the reloader to only reload classes inside the given packages. (**_The following needs an update_**)_For example, in the given example, all classes involved are inside the _examples.foo_, if you wanted to add a _examples.foo2_ package with another example, the reloader will reload all classes inside the _test/_ folder each time tests are ran. To avoid this, you could put _examples.foo2_ in this argument and the reloader would only reload the classes in that package._

* **mutation.advanced.fullVerbose= [BOOLEAN]** : this is an optional argument that is used to define how much verbosity _muJava++_ will use.