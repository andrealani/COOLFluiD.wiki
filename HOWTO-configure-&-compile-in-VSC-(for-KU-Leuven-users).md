If you are going to use CoolFluid in the [VSC cluster](https://www.vscentrum.be/cluster-doc/account-request) with your KU Leuven account, you don't need to install all the dependencies since they are already installed. That means that you DO NOT need to follow all the steps explained [here](https://github.com/andrealani/COOLFluiD/wiki/HOWTO-install--dependencies/). Instead, you want to follow the steps below:

* **1.-** Make sure you have an VSC account and you can access it from your terminal. (Check this [link](https://www.vscentrum.be/cluster-doc/account-request) if you don't have an account yet)
* **2.-** If you haven't done it, download coolfluid as explained [here](https://github.com/andrealani/COOLFluiD/wiki/HOWTO-download-COOLFluiD).
* **3.-** Go to your directory: `cd YOUR_COOLFluiD/trunk`

For using OpenMPI, continue with the following steps:
* **4.-** Configure your bashrc as follows: 
* **4.1-** On your terminal type:  `vim ~/.bashrc`
* **4.2-** Type inside the following text:

` # VIC 3 modules and aliases` 

`   ulimit -c 0` 

`   module load bzip2/1.0.6-foss-2014a`

`   module load CMake/2.8.12.1-GCC-4.8.2` 

`   module load PETSc/3.4.2-foss-2014a` 

`   module load Boost/1.54.0-foss-2014a` 

`   module load cURL/7.34.0-foss-2014a` 

`   module load ParMETIS/4.0.3-foss-2014a` 

* **4.3-** Log out and log in again inside the cluster, so all your modules are loaded, if you do module list, it should look like:

`Currently Loaded Modulefiles:`

`  1) GCC/4.8.2`

`  2) OpenMPI/1.6.5-GCC-4.8.2`

`  3) gompi/2014a`

`  4) OpenBLAS/0.2.8-gompi-2014a-LAPACK-3.5.0`

`  5) FFTW/3.3.3-gompi-2014a`

`  6) ScaLAPACK/2.0.2-gompi-2014a-OpenBLAS-0.2.8-LAPACK-3.5.0`

`  7) foss/2014a`

`  8) bzip2/1.0.6-foss-2014a`

`  9) ncurses/5.9-GCC-4.8.2`

` 10) CMake/2.8.12.1-GCC-4.8.2`

` 11) LAPACK/3.5.0-gompi-2014a`

` 12) PETSc/3.4.2-foss-2014a`

` 13) Boost/1.54.0-foss-2014a`

` 14) cURL/7.34.0-foss-2014a`

` 15) ParMETIS/4.0.3-foss-2014a`

* **4.4-** Modify the in the `coolfluid.conf`, as explained [here](https://github.com/andrealani/COOLFluiD/wiki/HOWTO-configure-&-compile), with the following paths : 

` coolfluid_dir = YOUR_COOLFluiD/trunk` 

` basebuild_dir = YOUR_COOLFluiD/trunk/OPENMPI` 

`# compilers`

`cc = /apps/leuven/thinking/2014a/software/OpenMPI/1.6.5-GCC-4.8.2/bin/mpicc`

`cxx = /apps/leuven/thinking/2014a/software/OpenMPI/1.6.5-GCC-4.8.2/bin/mpicxx`

`fc = /apps/leuven/thinking/2014a/software/OpenMPI/1.6.5-GCC-4.8.2/bin/mpif90`

`nofortran = 1`

`#withcurl = 0`

`# library locations`

`mpi_dir = /apps/leuven/thinking/2014a/software/OpenMPI/1.6.5-GCC-4.8.2`

`curl_dir       = /apps/leuven/thinking/2014a/software/cURL/7.34.0-foss-2014a`

`boost_dir     = /apps/leuven/thinking/2014a/software/Boost/1.54.0-foss-2014a`

`petsc_dir     = /apps/leuven/thinking/2014a/software/PETSc/3.4.2-foss-2014a`

`parmetis_dir = /apps/leuven/thinking/2014a/software/ParMETIS/4.0.3-foss-2014a`

* **4.5-** Prepare the files for compilation, typing in your terminal:

`./prepare.pl --build=optim`

* **4.6-** Type on your terminal `cd YOUR_COOLFluiD/trunk/OPENMPI`
* **4.7-** Compile typing on your terminal: `make -j32`

