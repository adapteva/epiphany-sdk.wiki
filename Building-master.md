# Ubuntu 14.04 instructions

## Prerequisites 
```
sudo apt-get install build-essential git bison flex texinfo guile-1.8 dejagnu
sudo apt-get install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf
```

## Optional (?)
Taken from wiki, likely outdated and unnecessary  
```
sudo apt-get libgmp3-dev libncurses-dev libmpc-dev libmpfr-dev xzip lzip zip
```

## Install ccache
This is highly recommended. Consecutive builds will be much faster.
Guide here:
https://askubuntu.com/questions/470545/how-do-i-set-up-ccache

## Downloading toolchain build scripts
```
mkdir -p path/to/buildroot
cd path/to/buildroot
git clone git@github.com:/adapteva/epiphany-sdk.git -b master sdk
```

## Building toolchain / SDK for the Parallella board
First time you do this the scripts will clone all repos. That's about 5GB.
Building the toolchain will take another 2GB
```
cd sdk && git pull && cd .. # optional
./sdk/build-epiphany-sdk.sh -c arm-linux-gnueabihf
```

add `-C` to do a clean build

`-h` will list available options.

## Setting up paths

```
export EPIPHANY_HOME=/path/to/buildroot/esdk
source $EPIPHANY_HOME/setup.sh
```
Add this to your .bashrc if you don't want to type this every time you open a terminal.


## Force regeneration of unified source tree
We use a unified source tree w/ symlinks to all components. If a file is added to one of the repos a corresponding symlink needs to be added to the unified tree. The easiest way to accomplish that is to just delete the directory. The next time the build script is invoked the tree will be regenerated (takes ~2 minutes extra).

```
rm -rf unisrc-master
./sdk/build-epiphany-sdk.sh
```