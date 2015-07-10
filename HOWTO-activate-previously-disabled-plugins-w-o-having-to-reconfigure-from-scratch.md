Edit the `coolfluid.conf` and add all new libraries you want to compile, for example: 

`lib_Example = on`

Then edit the file `CMakeCache.txt` inside your BUILD folder (e.g. `YOUR_COOLFluiD/.../optim`) and set manually ON the following variables:

`CF_BUILD_Example:BOOL=ON`

`CF_COMPILES_Example:UNINITIALIZED=ON`

After that, if you just try to `make`, the selected libraries will also be compiled. 

