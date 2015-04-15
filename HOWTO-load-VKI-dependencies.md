**NOTE: this is for VKI users only!**

If you are a student or researcher at the VKI, you can totally skip the installation of dependencies described [here] (https://github.com/andrealani/COOLFluiD/wiki/HOWTO-install--dependencies). You can just run: 

`module load cf2-2014.11/openmpi-optim`

before compiling COOLFluiD: this will load all required dependencies and set all needed environmental variables (`PATH` and `LD_LIBRARY_PATH`). It is advisable to place: 

`module load cf2-2014.11/openmpi-optim 2> /dev/null` 

directly into your `$HOME/.bashrc` or `$HOME/.profile` files, so that you can avoid to type it again everytime you login to a terminal.




