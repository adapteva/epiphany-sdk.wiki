This page acts as a short guide on how to build the SDK using the provided build scripts.

**Please note:** Your source directory, build and work directories must not have spaces in their names. This is due to a limitation of the GNU Autotools.

### Checking out source
Firstly, the source code of the SDK must be checked out from GitHub, as demonstrated in [[Downloading the SDK]].

To simplify things(and because a later build script requires it), you should store the directory into which you downloaded the sources in a variable.

`export EPIPHANY_HOME=/path/to/download_directory`

### Installing Prerequisites
Before building the SDK, please make sure you have the required prerequisites installed. These are listed separately for [Linux](Building on Linux), [Windows](Building on Windows) and [OS X](Building on Mac).

### Building the toolchain
In most cases building the toolchain is a case of running the `build-toolchain.sh` script from the `${EPIPHANY_HOME}/sdk/` directory and waiting for it to complete. This will attempt to install the toolchain into the `${EPIPHANY_HOME}/INSTALL` directory. This location can be overridden by specifying a custom installation directory via the `--install-dir` parameter as demonstrated below:

    ./build-toolchain.sh --install-dir /path/to/my/installation

Once begun, a successful build will end with the following message:

     **************************************************
     The build is complete.
     The tools have been installed at: /usr/local/bin
     Please ensure that this directory is in your PATH.
     **************************************************

### Installing the toolchain
There should now be a `${EPIPHANY_HOME}/esdk.{x.y.z}/tools/e-gnu.armv{x}` directory. Move your compiled toolchain to this directory, e.g.
```
mv INSTALL/* esdk.5.13.07.10/tools/e-gnu.armv71/
```

### Building the SDK
As before, simply running `build-sdk.sh` from the `${EPIPHANY_HOME}/sdk/` directory should do the trick. Make sure to set the `EPIPHANY_HOME` environment variable as outlined before.

### Adding the SDK to your PATH

```
export PATH=${EPIPHANY_HOME}/tools/e-gnu/bin/:$PATH
```

After this, typing `epiphany-elf-gcc` should run Epiphany GCC.

### Resolving issues building

If the build has failed, the build log should be checked to see what has caused the error. Usually this is due to a tool not being installed, so please re-check that you have all the prerequisites installed (please visit the relevant page for your Operating System, [Linux](https://github.com/parallella/epiphany-sdk/wiki/Building-on-Linux), [Windows](https://github.com/parallella/epiphany-sdk/wiki/Building-on-Windows) and [OS X](https://github.com/parallella/epiphany-sdk/wiki/Building-on-Mac), for more information). If needed, [the SDK forums](http://forums.parallella.org/viewforum.php?f=13) should be used for support and a bug submitted.