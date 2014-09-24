After having installed all dependencies as indicated [here](https://github.com/andrealani/COOLFluiD/wiki/HOWTO-install--dependencies), and after having dowloaded the source code, for instance using svn as explained [here](https://github.com/andrealani/COOLFluiD/wiki/HOWTO-download-COOLFluiD),
go into your COOLFluiD base directory. You will have one of the following two options:

* `basebuild_dir = YOUR_COOLFluiD/trunk`                (if you work in the trunk)
* `basebuild_dir = YOUR_COOLFluiD/branches/YOUR_BRANCH` (if you work in a branch)

Go to your directory:

`cd basebuild_dir`



Then create the Makefiles needed by the compilation by running: 

`./prepare.pl --config-file=CONF_FILE --build=optim`

Note that if `CONF_FILE` is `"coolfluid.conf"` (default) you can skip `"--config-file=CONF_FILE"`.

If you don't have errors, you should be ready to compile now:

`cd basebuild_dir/BUILD_MODE` (see what you specified in `CONF_FILE` for `"basebuild_dir"`)

`make -jN`

When the compilation is finished, your executable is:

`basebuild_dir/BUILD_MODE/src/Solver/coolfluid_solver`

In order to run, you need to have also the

`basebuild_dir/BUILD_MODE/src/Solver/coolfluid_solver.xml`

inside the same directory. It is convenient to just create soft links to `coolfluid_solver* `in the directory `TESTDIR` where COOLFluiD needs to be run :

`cd TESTDIR ln -sf basebuild_dir/BUILD_MODE/src/Solver/coolfluid_solver* .`

To run:

`mpirun -np NPROC ./coolfluid_solver --scase TESTCASE_PATH/testcase.CFcase`

`TESTCASE_PATH` must be `"./"` if the .CFcase file is in the current directory.