If you are going to use CoolFluid in the [VSC cluster](https://www.vscentrum.be/cluster-doc/account-request) with your KU Leuven account, you don't need to install all the dependencies since they are already installed. That means that you DO NOT need to follow all the steps explained [here](https://github.com/andrealani/COOLFluiD/wiki/HOWTO-install--dependencies/). Instead, you want to follow the steps below:

* **1.-** Make sure you have an VSC account and you can access it from your terminal. (Check this [link](https://www.vscentrum.be/cluster-doc/account-request) if you don't have an account yet)
* **2.-** If you haven't done it, download coolfluid as explained [here](https://github.com/andrealani/COOLFluiD/wiki/HOWTO-download-COOLFluiD).
* **3.-** Go to your directory: `cd YOUR_COOLFluiD`.
* **4.-** Copy the configuration file for VSC: `cp tools/conf/VSC/COOLFluid_VSC.conf .` 
* **5.-** Edit the file `tools/conf/VSC/install_COOLFluiD.sh`and set the variables: 

`TOP_DIR`: your data directory where COOLFluiD is downloaded (default: `${VSD_DATA}/temp`);

`COOLFLUID_TOP_DIR`: your COOLFluiD folder where the github code has been downloaded (default: `${TOP_DIR}/YOUR_COOLFluiD`).

* **6.-** Make the installation script runnable: `chmod u+x tools/conf/VSC/install_COOLFluiD.sh`
* **7.-** Run `tools/conf/VSC/install_COOLFluiD.sh` in order to configure and compile COOLFluiD.

If you experience problems, before contacting VSC system support, please contact andrea.lani@gmail.com or  andrea.lani@kuleuven.be.


