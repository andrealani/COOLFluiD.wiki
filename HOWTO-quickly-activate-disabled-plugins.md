Edit the `coolfluid.conf` and activate all plugins you want to compile, for example: 

`lib_Example = on`

Then edit the file `CMakeCache.txt` inside your BUILD folder (e.g. `YOUR_COOLFluiD/.../optim`) and activate the following corresponding variables (previously set to OFF):

`CF_BUILD_Example:BOOL=ON`

`CF_COMPILES_Example:UNINITIALIZED=ON`

After that, when you compile with `make`, the selected libraries will also be compiled. 

