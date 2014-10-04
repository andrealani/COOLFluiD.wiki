COOLFluiD uses the `ctest` tool from `cmake` to enable regression testing. COOLFluiD users strongly encouraged to make maximum use of this capability to keep the code reliable and _bug-free_ (if this is ever possible ...) by defining appropriate testcases to verify specific features, especially is newly implemented. Each case file should also contain a **comprehensive description of what features are tested **by the testcase in question.

***

In order to add a testcase to the regression test-bed, one has to edit the file `CMakeLists.txt` inside the `testcases` folder in the plugin of choice (typically one implementing a physical model) and add lines in this format:

`cf_add_case( MPI ... CASEDIR ... PCASE ... UCASE ... CASEFILES ... )`

where each keyword is followed by: 

* `MPI`: list of number of processes (e.g. 1 2 4) separated by spaces or the `default` keyword;
* `CASEDIR`: folder where the input files are found (relative path assuming to be inside `testcases`); 
* `PCASE`: input file name (conventionally with extension .CFcase) for performance test;
* `UCASE`: input file name (conventionally with extension .CFcase) for unit test;
* `CASEFILES`: list of additional files to be copied to `CASEDIR` for performing the test.

***

You can look at the following example taken from [CMakeLists.txt](https://github.com/andrealani/COOLFluiD/blob/master/plugins/NavierStokes/testcases/CMakeLists.txt) inside `plugins/NavierStokes/testcases`:

`cf_add_case( MPI default CASEDIR Jets2D PCASE jets2DFluctSplit.CFcase CASEFILES jets2D.thor jets2D.SP )`

***

In order to apply regression testing on all cases declared inside the corresponding `CMakeLists.txt` files, `make test` must be executed from inside the `basebuild_dir/BUILD_MODE` directory (see [here]
(https://github.com/andrealani/COOLFluiD/wiki/HOWTO-compile)). 

When running the test, a output similar to the following will appear on the screen:

## Start  6: case-perf-plugins-NavierStokes-testcases-Jets2D-jets2DFluctSplit_dprocs
## 6/20 Test  #6: case-perf-plugins-NavierStokes-testcases-Jets2D-jets2DFluctSplit_dprocs .............   Passed   12.06 sec

The files `CTestCostData.txt`, `LastTest.log` and, if at least one testcase fails, `LastTestFailed.log` are created inside the `Testing/Temporary` directory for further inspection.

