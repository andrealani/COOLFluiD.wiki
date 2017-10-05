COOLFluiD already depends on a few packages, whose main ones are reviewed [here](https://github.com/andrealani/COOLFluiD/wiki/HOWTO-install--dependencies). If you need to interface a new package, there are a few necessary steps that you have to follow, requiring the following modifications: 

1) `prepare.pl`: you need to define a set of new variables to be configured in the `coolfluid.conf`;
2) cmake-based build system: the new variables have to be mapped to cmake environmental variables;
3) if a module (kernel or plugin) depends on the new package, the corresponding CMakeLists.txt must be modified; 
4) `coolfluid.conf`: you have to set the new variables to the corresponding values.

There are plenty of examples one can look at, but for illustrative purposes we will look at the **Mutation++** example.

1) We create some new variables (e.g. flags, paths) inside `prepare.pl` and set default values if possible.
* `my @libraries = (..., "mutationpp", ...)`;
* `'with_mutationpp' => 0,` : this activation flag will control whether the library is activated or not
* `'mutationpp_dir'       => "",`: this gives the root path of the library
* `'mutationpp_librarydir' => "/usr/lib64",`: this gives the library path
* `'mutationpp_includedir' => "/usr/include",`: this gives the include path
* `my @dep_variables = ( ..., "mutationpp_librarydir", "mutationpp_includedir", ... )`.

We mapped the activation flag to an environmental variable to be used later inside the cmake system:
* `setup_option('with_mutationpp', 'CF_ENABLE_MUTATIONPP');`








