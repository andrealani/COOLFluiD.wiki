When the compilation is finished, the executable `coolfluid_solver` is created inside the folder:

`basebuild_dir/BUILD_MODE/src/Solver`

In order to run, you need also have the file:

`basebuild_dir/BUILD_MODE/src/Solver/coolfluid_solver.xml`

Before running a testcase from a generic `TESTDIR` folder, you can create soft links to both files `coolfluid_solver*`:

`cd TESTDIR `

`ln -sf basebuild_dir/BUILD_MODE/src/Solver/coolfluid_solver* .`

In order to run a testcase named `example.CFcase`, located in `TESTCASE_PATH` (full path or relative to 
`coolfluid_dir`), you must do:

`./coolfluid_solver --scase TESTCASE_PATH/example.CFcase`  (serial)

`mpirun -np NPROC ./coolfluid_solver --scase TESTCASE_PATH/example.CFcase` (parallel on `NPROC` CPU cores)

Note: `TESTCASE_PATH `must be `"./"` if the .CFcase file is in the current directory, for example:

`./coolfluid_solver --scase ./example.CFcase`  (serial).
