### Installation of CUDA-enabled PETSc: 
Edit the file `$YOUR_COOLFluiD/tools/scripts/install-coolfluid-deps.pl`, uncomment the line

`"petsc"      => [ "3.6.3-dev",'on',  'off', $priority++,  \&install_petsc ],`

and comment the default one:

`"petsc"      => [ "3.6.3",'on',  'off', $priority++,  \&install_petsc ],`

If you want to try your luck with the latest development version of PETSc, you can download it from 
[PETSc](http://www.mcs.anl.gov/petsc/developers/index.html#nightly-tarball), rename it to `petsc-3.6.3-dev.tar.gz` and copy it inside `$YOUR_COOLFluiD/packages`. Otherwise (recommended solution!) you can just use the version which is already inside that folder. In order to install an optimized PETSc version with CUDA bindings,run the following command from inside `$YOUR_COOLFluiD/tools/scripts`:

`./install-coolfluid-deps.pl --install=petsc --install-petsc-dir=$PETSC_INSTALL_DIR --install-mpi-dir=$MPI_INSTAL_DIR --tmp-dir=$TEMPORARY_DIR --cuda-dir=$CUDA_DIR --install-dir=$PETSC_INSTALL_DIR --debug=0 CXXOPTFLAGS="-fPIC -O3" COPTFLAGS="-fPIC -O3" FOPTFLAGS="-fPIC -O3"`

***

**NOTE:** In order not to have problems with `boost` compilation, **please make sure to have the header `bzlib.h` in your system**:  this usually come together with the `libbz2-dev` library.

***

COOLFluiD can be compiled 
* on Linux using GNU or Intel compilers;
* on MAC OS X using GNU or Clang compilers.

It used to compile on Windows too, but needs to be verified ...

*** 

**NOTE:** if you don't want to install all or some of the dependencies, a script is available for automatically install them. 

The exact versions of the above mentioned dependency packages are already available in the repository itself and will be downloaded together with the code. COOLFluiD also provides a script to ease installation for users. To take profit of this, one can go into the folder `tools/scripts` and run:

`./install-coolfluid-deps.pl`

This will install all default dependencies (cmake, boost, openmpi, parmetis, petsc) in the default location `$HOME/local/coolfluid_deps/$ARCH` (inside `bin`, `lib`, `include` subfolders), after having compiled all packages inside `$HOME/coolfluid_tmp`.

***

If one prefers to choose some or all installation paths rather than sticking to the defaults, additional command line options can be used, as shown by: 

`./install-coolfluid-deps.pl --help`

In particular, 

`--install-dir=$opt_install_dir` specifies the installation path for packages not depending on MPI;

 `--install-mpi-dir=$opt_install_mpi_dir` specifies the installation path for packages depending on MPI (e.g. openmpi, parmetis, petsc);

`--tmp-dir=$opt_tmp_dir` gives the folder where the packages will be compiled before the installation;

`--install=pack1,pack2` installs comma-separated packages in the specified order; 

`--with-mpi-dir` specifies the path to an **existing** MPI installation; 

`--install-petsc-dir=$petsc_dir` specifies the installation path for PETSc;

`--install-petsc-dir=$parmetis_dir` specifies the installation path for ParMETIS.

***

**NOTE:** once all COOLFluiD dependencies have been installed, the user must set `PATH` and `LD_LIBRARY_PATH` (or `DYLD_LIBRARY_PATH` on MAC OS X) variables to point to the right locations.

***