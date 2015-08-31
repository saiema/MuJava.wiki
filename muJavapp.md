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

* **mutation.basic.class= <QUALIFIED CLASS NAME>** : this defines the class to be mutated. Only one class can be defined.

* **mutation.basic.methods= <METHOD( METHOD)\*>** : this defines the method/s that _muJava++_ will mutate.

* **mutation.basic.operators= <OPERATOR( OPERATOR)\*>** : this defines the mutation operators used by _muJava++_. To see which operators are supported and what each one do, you can call _mujava.app.Console_ with _**--args -h**_. Other option is to look at [this file](https://github.com/saiema/MuJava/blob/master/src/mujava/app/mutantsInfo.xml).

* **mutation.advanced.bannedMethods= [METHOD( METHOD)\*]** : optional argument to define which methods _PRVO_ mutation operators will not use. For example, when mutation an expression _**a.b.c**_ and _**b**_ can be changed with method _**m**_, this mutation will not be generated if _**m**_ was declared in this argument.

* **mutation.advanced.bannedFields= [FIELD( FIELD)\*]** : same as _**mutation.advanced.bannedMethods**_ but for fields.

* **mutation.advanced.ignoreMutGenLimit= [BOOLEAN]** : _muJava++_ uses _//mutGenLimit k_ comments to define which statements are allowed to be mutated. This optional argument allows to define if _muJava++_ will only mutate annotated lines or it will ignore all _mutGenLimit k_ comments making all statements mutable.

* **mutation.advanced.allowFieldMutations= [BOOLEAN]** : some mutation operators can be applied both inside methods and class fields. This optional argument allows to define if those operators will be applied on both methods and fields or just methods.

* **mutation.advanced.allowClassMutations= [BOOLEAN]** : some mutation operators can be applied both inside methods and the class declaration. This optional argument allows to define if those operators will be applied on both methods and class declaration or just methods.

* **mutation.advanced.allowNumericLiteralVariations= [BOOLEAN]** : when set to _true_ it will make _PRVO_ operators to replace numerical literals with variations between the type _short_, _long_, _double_, _float_, and _int_. For example can mutate _1 / 2_ to _1.0f / 2_.

* **mutation.advanced.disablePrimitiveToObjectAssignments= [BOOLEAN]** : optional argument that enable/disable mutations of the form _a = b_ where _a_ is of type Object and _b_ is a primitive type expression. Default value is _false_. This argument affects _PRVO_ operators.

* **mutation.advanced.wrapPrimitiveToObjectAssignments= [BOOLEAN]** : optional argument that, when set to _true_ wrap mutations of the form a = b to a = new T(b), where a is of type Object and b is a primitive type expression. This argument affects _PRVO_ operators.

* **mutation.advanced.applyRefinedPRVOInMethodCallStatements= [BOOLEAN]** : optional argument that, when set to _true_, apply refined versions of PRVO to arguments in statements containing only a method call. For example a statement _addNewNode(node, idx);_ will not be affected unless this argument is set to _true_. Default value is _false_. 

* **mutation.basic.mutationScore= [BOOLEAN]** : this defines if mutation score will be calculated after generating mutants.

* **mutation.advanced.quickDeath= [BOOLEAN]** : when set to _true_, this argument will make that while running mutation score, if a test fails with a given mutant, then all other tests will not be executed with that mutant. The default value is _false_.

* **mutation.basic.tests= <QUALIFIED CLASS NAMES>** : the test classes you want to run, using fully qualified names like _a.b.C_ and separated by a space when you want to run more than one _JUnit_ test class.

* **mutation.advanced.allowedPackagesToReload=[PACKAGES]** : this is an optional argument that is used to improve the performance, since only one VM is used, mutated classes must be reloaded during runtime. But to properly link the reloaded mutated class, all related classes must also be reloaded. This argument tells the reloader to only reload classes inside the given packages. For example, in the given example, all classes involved are inside the _utils_ and _mutationScore_, if you wanted to add a _myPackage.foo_ package with another example, the reloader will reload all classes inside the _test/_ folder each time tests are ran. To avoid this, you could put ** _utils_ _mutationScore_** in this argument and the reloader would only reload the classes in that package. The default value is to allow all packages by not defining any value.

* **mutation.advanced.fullVerbose= [BOOLEAN]** : this is an optional argument that is used to define how much verbosity _muJava++_ will use. The default value is _false_.

* **mutation.advanced.generations= [POSITIVE NUMBER]** : this is an optional argument that is used to define how many generations _muJava++_ will generate. If mutation score is enabled then it will be calculated using the last generation. The default value is _1_.

* **mutation.basic.showSurvivingMutants= [BOOLEAN]** : this is an optional argument that defines if (when set to true) surviving mutants, those who compile and pass all tests, will be listed at the end of the mutation score process. The default value is _false_.