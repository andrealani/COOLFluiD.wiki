The first step is to make sure to compile PETSc with the option `--with-64-bit-indices` enabled. In case you want to install it with the provided script `tools/scripts/install-coolfluid-deps.pl`, then you must run:

`./install-coolfluid-deps.pl --install=petsc --install-mpi-dir=$MPI_DIR --tmp-dir=$TMP_DIR --install-petsc-dir=$PETSC_DIR_LONG --int64=1`

after having chosen actual paths for `$MPI_DIR`, `$TMP_DIR`, `$PETSC_DIR_LONG`.

***

The second step consists in adding the following option inside your `coolfluid.conf`:

`with_longint = 1`

For the rest, you can check [here](https://github.com/andrealani/COOLFluiD/wiki/HOWTO-configure-&-compile) for standard configuration and compilation instructions. 
