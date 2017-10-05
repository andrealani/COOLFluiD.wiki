COOLFluiD already depends on a few packages, whose main ones are reviewed [here](https://github.com/andrealani/COOLFluiD/wiki/HOWTO-install--dependencies). If you need to interface a new package, there are a few necessary steps that you have to follow, requiring the following modifications: 

1) `prepare.pl`: you need to define a set of new variables to be configured in the `coolfluid.conf`;
2) cmake-based build system: the new variables have to be mapped to cmake environmental variables;
3) if a module (kernel or plugin) depends on the new package, the corresponding CMakeLists.txt must be modified; 
4) `coolfluid.conf`: you have to set the new variables to the corresponding values.

There are plenty of examples one can look at, but for illustrative purposes we will look at the **Mutation++** example.

## 1) `prepare.pl` modifications:

We add the new package to the list of dependency libraries:

`my @libraries = (..., "mutationpp", ...)`.

This will create the environmental variable `MUTATIONPP_HOME`. 

We create some new variables (e.g. flags, library and include paths) and set default values inside `my %default_options = (...)`:
* `'with_mutationpp' => 0,` : this flag controls whether the library is activated;
* `'mutationpp_dir'       => "",`: this string gives the root path of the library;
* `'mutationpp_librarydir' => "/usr/lib64",`: this string gives the library path;
* `'mutationpp_includedir' => "/usr/include",`: this tring gives the include path.

We map library and include paths to environmental variables (`MUTATIONPP_LIBRARYDIR`, `MUTATIONPP_INCLUDEDIR`)  by declaring them as: 

`my @dep_variables = ( ..., "mutationpp_librarydir", "mutationpp_includedir")`.

We directly map the activation flag to an environmental variable to be used later:

`setup_option('with_mutationpp', 'CF_ENABLE_MUTATIONPP');`

## 2) cmake-based build system modifications:

Inside the root `CMakeLists.txt`, we introduce some conditional behavior depending on the library activation flag:

`IF ( CF_ENABLE_MUTATIONPP )`
`FIND_PACKAGE(Mutationpp)`
`ADD_DEFINITIONS  ( -DCF_HAVE_MUTATIONPP )`
`ENDIF()`

In particular, we define an environmental variable `CF_HAVE_MUTATIONPP` that will be visible inside other cmake files and, if needed, inside the C++ code itself. A `cmake/FindMutationpp.cmake` needs to be implemented: this wil set the environmental variables `MUTATIONPP_INCLUDE_DIR`, `MUTATIONPP_LIBRARY` and `CF_HAVE_MUTATIONPP`, starting from the user-defined `MUTATIONPP_HOME`, `MUTATIONPP_LIBRARYDIR` and `MUTATIONPP_INCLUDEDIR`. 





