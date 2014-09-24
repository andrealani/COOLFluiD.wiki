When the compilation is finished, the executable `coolfluid_solver` is created inside:

`basebuild_dir/BUILD_MODE/src/Solver`

In order to run, you also need to have the file:

`basebuild_dir/BUILD_MODE/src/Solver/coolfluid_solver.xml`

Before running a testcase from a generic `TESTDIR` folder, you can create soft links to both files `coolfluid_solver*`:

`cd TESTDIR `

`ln -sf basebuild_dir/BUILD_MODE/src/Solver/coolfluid_solver* .`

In order to run a testcase named `file.CFcase`, located in `TESTPATH` (full path or relative to 
`coolfluid_dir`), you must do:

`./coolfluid_solver --scase TESTPATH/file.CFcase`  (serial)

`mpirun -np NP ./coolfluid_solver --scase TESTPATH/file.CFcase` (parallel on `NP` cores)

Note: `TESTPATH `must be `"./"` if the .CFcase file is in the current directory, for example:

`./coolfluid_solver --scase ./file.CFcase`  (serial).
