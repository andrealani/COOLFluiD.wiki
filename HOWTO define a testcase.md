COOLFluiD comes with a whole bunch of testcases which can be found inside plugins folders, typically inside physical models (e.g. LinearAdv,  Burgers, NavierStokes, MHD). Each testcase is defined by a few input files:

* **CFcase file**: conventionally have extension "`.CFcase`", provide all user-defined settings and parameters for configuring a simulation. 

* **Interactive file**: conventionally with extension "`.inter```", contain a few parameters (in the same format as in CFcase files) which can be modified on-the-fly by the end-users while the simulation is running.
The interactive file is optional. 

* **[CFmesh file](https://github.com/andrealani/COOLFluiD/wiki/CFmesh-format-for-parallel-I-O)**: conventionally with extension "`.CFmesh`", provide mesh with or w/o solution in a native COOLFluiD format which supports parallel I/O. Those files can be used to start a simulation from scratch or to restart from a previous solution.

***

When meshes are generated in formats different from CFmesh, COOLFluiD relies on converter plugins to translate them into the desired format. For the moment, converters from **Gmsh**, **TECPLOT** (only 3D), **ANSYS GAMBIT neutral** (.neu), **CGNS** formats, plus a few legacy ones (THOR, DPL, FAST) are available.
Implementing new converters while looking at existing examples is rather straightforward and other formats can therefore be easily supported.

***

Newcomers to the project can start by looking at and running some cases from the regression test-suite, for example the following ones taken from `plugins/NavierStokes/testcases`:

* `Jets2D/jets2DFluctSplit.CFcase (Euler 2D, RDS, explicit)`
* `Jets2D/jets2DFluctSplitImpl.CFcase (Euler 2D, RDS, implicit)`
* `Jets2D/jets2DFVMImpl.CFcase (Euler 2D, Finite Volume, implicit)`
* `Jets3D/jets3DFVMImpl.CFcase (Euler 3D, Finite Volume, implicit)`
* `Wedge/wedgeFluctSplitHOCRD_Bx_imp.CFcase (Euler 2D, third-order CRD, implicit)`
* `Wedge/wedgeFVM_MeFiAlgo.CFcase (Euler 2D, Finite Volume, shock-mesh fitting algorithm)`
* `Wedge/wedgeFS_SpaceTime.CFcase (Euler 2D, space-time RDS, implicit)`
   


	


