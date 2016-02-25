### Installation of CUDA-enabled PETSc

Edit the file `$YOUR_COOLFluiD/tools/scripts/install-coolfluid-deps.pl`, uncomment the line

`"petsc"      => [ "3.6.3-dev",'on',  'off', $priority++,  \&install_petsc ],`

and comment the default one:

`"petsc"      => [ "3.6.3",'on',  'off', $priority++,  \&install_petsc ],`

If you want to try your luck with the latest development version of PETSc, you can download it from 
[PETSc](http://www.mcs.anl.gov/petsc/developers/index.html#nightly-tarball), rename it to `petsc-3.6.3-dev.tar.gz` and copy it inside `$YOUR_COOLFluiD/packages`. Otherwise (recommended solution!) you can just use the version which is already inside that folder. In order to install an optimized PETSc version with CUDA bindings,run the following command from inside `$YOUR_COOLFluiD/tools/scripts`:

`./install-coolfluid-deps.pl --install=petsc --install-petsc-dir=$PETSC_INSTALLDIR --install-mpi-dir=$MPI_INSTALLDIR --tmp-dir=$TMP_DIR --cuda-dir=$CUDA_DIR --install-dir=$PETSC_INSTALLDIR --debug=0 CXXOPTFLAGS="-fPIC -O3" COPTFLAGS="-fPIC -O3" FOPTFLAGS="-fPIC -O3"`

***

### Configuration for activating CUDA-bindings

The following three lines must appear in `$YOUR_COOLFluiD/coolfluid.conf`, where `$CUDA_DIR` is substituted with the actual full path to your CUDA installation:

`cudac      = $CUDA_DIR/bin/nvcc`

`cuda_dir   = $CUDA_DIR`

`withcuda   = 1`

When configuring COOLFluiD, `./prepare.pl --build=cuda` must be used (this automatically sets some tricky compilation flags). 

***

**NOTE:** For now, only the Finite Volume MHD solver has been fully ported to GPU with CUDA. The following regression testcases use this functionality and show suitable settings examples for the CFcase: 

[MHD 2D nozzle (explicit)](https://github.com/andrealani/COOLFluiD/blob/master/plugins/MHD/testcases/Nozzle/nozzleFVMMHDProjCUDA.CFcase)

[MHD 2D nozzle (implicit)](https://github.com/andrealani/COOLFluiD/blob/master/plugins/MHD/testcases/Nozzle/nozzleFVMMHDProjImplCUDA.CFcase)

However, any CFcase using `PETSC` and `FiniteVolume` can be easily converted to solve the linear system on GPUs instead of on CPUs, by setting the flag `UseGPU = true` as in the following example:   

`Simulator.SubSystem.LinearSystemSolver = PETSC`

`Simulator.SubSystem.LSSNames = BwdEulerLSS   # alias of PETSC needed for configuration`

`Simulator.SubSystem.BwdEulerLSS.Data.UseGPU = true`

`Simulator.SubSystem.CellCenterFVM.JacobianSparsity = FVMCellCenteredNoBlock  # this is mandatory for GPUs`




