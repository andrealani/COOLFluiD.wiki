COOLFluiD also offers the possibility of downloading and compiling non-open source modules from private svn servers. This can be easily achieved by specifying comma-separated module names (e.g. `Module1,Module2`) and comma-separated corresponding URLs inside the `coolfluid.conf` file as in the following example:

`extra_mods_list = Module1,Module2`

`extra_mods_url  = https://path_to_Module1, https://path_to_Module2`

One example of such modules is represented by Mutation plugins (version 2.0.0 is recommended):

`extra_mods_list = Mutation,Mutation2.0.0`

`extra_mods_url  = https://minarossa.vki.ac.be/svn/coolfluid-plugins/Mutation,https://minarossa.vki.ac.be/svn/coolfluid-plugins/Mutation2.0.0`

In order to access Mutation, you have to register on [https://minarossa.vki.ac.be/](https://minarossa.vki.ac.be/) and then request authorization to andrea.lani@gmail.com

