COOLFluiD offers the possibility of downloading and compiling plugins which are hosted in private svn servers. This can be easily achieved by specifying comma-separated module names (e.g. `Module1,Module2`) and comma-separated corresponding URLs inside the `coolfluid.conf` file, as in the following example:

`extra_mods_list = Module1,Module2`

`extra_mods_url  = https://path_to_Module1, https://path_to_Module2`

When running the configuration script, for example

`./prepare.pl --build=optim`

the above specified modules will be downloaded, copied into the `plugins` folder and compiled together with the rest of the code.

### Mutation library

One example of such modules is represented by the `Mutation` library (of which several F77 versions are available but only **version 2.0.0** is recommended). The latter computes thermodynamic, chemical, transport and energy transfer properties for arbitrary gas/plasma mixtures. 

In order to access Mutation, you have first to register on [https://minarossa.vki.ac.be](https://minarossa.vki.ac.be/) and then request authorization to andrea.lani@gmail.com.

In order to download and compile Mutation (and link it to the rest of COOLFluiD), you have to set 

`extra_mods_list = Mutation,Mutation2.0.0`

`extra_mods_url  = https://minarossa.vki.ac.be/svn/coolfluid-plugins/Mutation,https://minarossa.vki.ac.be/svn/coolfluid-plugins/Mutation2.0.0`

and follow the instructions above. 

