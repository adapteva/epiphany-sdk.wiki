This page acts as a short guide on how to build the SDK using the provided build scripts.

**Please note:** Your source directory, build and work directories must not have spaces in their names. This is due to a limitation of the GNU Autotools.

### Checking out source
Firstly, the source code of the SDK must be checked out from GitHub, as demonstrated in [[Downloading the SDK]]. Once complete, you should have a directory tree that looks like the following:

    /
    |- gcc
    |- sdk
    |- src

### Installing Prerequisites
Before building the SDK, please make sure you have the required prerequisites installed. These are listed separately for [Linux](https://github.com/parallella/epiphany-sdk/wiki/Building-on-Linux), [Windows](https://github.com/parallella/epiphany-sdk/wiki/Building-on-Windows) and [OS X](https://github.com/parallella/epiphany-sdk/wiki/Building-on-Mac).

### Building the SDK
In most cases building the SDK is a case of running the `build-toolchain.sh` script and waiting for it to complete. This will attempt to install the SDK into the `INSTALL` directory in the same directory where `sdk` can be found. This location can be overridden by specifying a custom installation directory via the `--install-dir` parameter as demonstrated below:

    ./build-toolchain.sh --install-dir /path/to/my/installation

Once begun, a successful build will end with the following message:

     **************************************************
     The build is complete.
     The tools have been installed at: /usr/local/bin
     Please ensure that this directory is in your PATH.
     **************************************************

If the directory exists in your `PATH` (`/usr/local` is included by default) then typing `epiphany-elf-gcc` will run Epiphany GCC. If it is not in the `PATH` then the directory should be added (usually by a line similar to `PATH=/path/to/sdk/bin:$PATH` added to a `.bashrc`/ `.zshrc`/ etc.)

If the build fails, instead the following message will be shown:

     **************************************************
     The SDK build has failed.
     The log for this build can be found at
     /home/user/epiphany/build-2013-01-03-1443.log
     For support, visit the forums or documentation at:
     * http://forums.parallella.org/viewforum.php?f=13
     * https://github.com/parallella/epiphany-sdk/wiki
     **************************************************

### Resolving issues building

If the build has failed, the build log should be checked to see what has caused the error. Usually this is due to a tool not being installed, so please re-check that you have all the prerequisites installed (please visit the relevant page for your Operating System, [Linux](https://github.com/parallella/epiphany-sdk/wiki/Building-on-Linux), [Windows](https://github.com/parallella/epiphany-sdk/wiki/Building-on-Windows) and [OS X](https://github.com/parallella/epiphany-sdk/wiki/Building-on-Mac), for more information). If needed, [the SDK forums](http://forums.parallella.org/viewforum.php?f=13) should be used for support and a bug submitted.