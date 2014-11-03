This page provides details regarding building the SDK under Linux. It is intended to complement the [[Building the SDK]] guide.

The build script has been sucessfully tested under Debian 6.0, Fedora 17 and Ubuntu 12.10.

**Warning:** The builds are currently confirmed to be broken with very recent development tools(e.g. latest Arch Linux). In a worst case scenario, you can run Debian 6 in a virtual machine to perform the build, this is confirmed to work.

### Debian
With a standard Debian Desktop installation, the following packages need to be installed in order to build the SDK:

    bison flex libgmp3-dev libncurses-dev libmpc-dev libmpfr-dev texinfo xzip lzip

The ARM/Linux cross toolchain can be installed from the following packages:

     gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf

These packages can be installed via `apt-get install` or via the Synaptic Package Manager.

### Ubuntu
With a standard Ubuntu Desktop installation, the following packages need to be installed in order to build the SDK:

    bison flex libgmp-dev libncurses-dev libmpc-dev libmpfr-dev texinfo xzip lzip

The ARM/Linux cross toolchain can be installed from the following packages:

     gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf

These packages can be installed via `apt-get install` or via the Ubuntu Software Center.


### Fedora
With a standard Fedora Desktop install, these are instead named:

    bison flex gcc gmp-devel libmpc-devel ncurses-devel mpfr-devel texinfo xzip lzip

The default ARM/Linux cross toolchain that is available on Fedora uses the softfloat ABI. Therefore it **cannot** be used with the Parallella Linux distribution (Linaro Nano). If you want to compile binaries for Linaro Nano on Fedora we recommend that you download a stable toolchain from Linaro here:

[https://wiki.linaro.org/WorkingGroups/ToolChain](https://wiki.linaro.org/WorkingGroups/ToolChain)


The Fedora *softfloat* ARM/Linux cross toolchain can be installed from the following packages:

    gcc-arm-linux-gnu g++-arm-linux-gnu

These packages can be install via `yum install` or via Add/Remove Software which is found under Applications.


### Other distributions
Building the SDK should work with other Linux distributions, as long as similar dependencies have been installed. If you have successfully build and installed the SDK, feel free to add the distribution to the list of distributions above.

If you have not been able to build the SDK, check/post on the [Parallella SDK Forums](http://forums.parallella.org/viewforum.php?f=13) to see if someone else has been successful. Alternatively, feel free to submit a [[bug report|Submitting Bug Reports]] or [[patch|Submitting Patches]].

