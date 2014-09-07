This page holds documentation relating to how to check out, build, develop and use the Epiphany SDK release 2014.08.

## Common requirements for all SDK versions

Before starting, some [[prior reading]] should ensure you are familiar with the core technologies in developing code for Parallella.

You should also make sure you meet the [[general requirements]] for any system you will be using to develop code for Parallella (and the Parallella itself is perfectly suitable as a code development system).

Downloading the SDK
-------------------

The SDK is held in several repositories for its various components, which need to be downloaded into various directories.  The main repository, containing all the build scripts is this one.  If you have [git](http://git-scm.com) installed you can clone this repository using:

```Shell
git clone https://github.com/adapteva/epiphany-sdk sdk
```

Alternatively you can download an unpack a zipped up version of the repository:

```Shell
wget https://github.com/adapteva/epiphany-sdk/archive/2014.08.rc.zip
unzip 2014.08.rc.zip
mv epiphany-sdk-2014.08.rc sdk
```

Then change to the sdk directory, and use the `download-toolchain.sh` script to download all the components of the tool chain.

```Shell
cd sdk
```

To use git to clone the various components use

```Shell
./download-toolchain.sh --clone
```

Or to use zipped up versions of each component use:

```Shell
./download-toolchain.sh
```

There are a large number of options to the `download-toolchain.sh` script. You can get a short summary with:

```Shell
./download-toolchain.sh --help
```

For fuller details see the [[download script]] page.

```
********************************************************
* Work in progress. More edits needed after this point *
* which is just a copy of the standard instructons.    *
********************************************************

Building the SDK
----------------

The toolchain and SDK are built in several steps, as described in [[Building the SDK]].

More detailed information regarding how to build on [[Linux|Building on Linux]], [[Mac|Building on Mac]] and [[Windows|Building on Windows]] can be found on their respective pages.

Troubleshooting, Bug Reporting and Development.
-----------------------------------------------

Issues building or using the SDK should be sent to the [Parallella
SDK Forum](http://forums.parallella.org/viewforum.php?f=13). Bugs relating
to the SDK should be reported to the
[Epiphany SDK Bug Tracker](https://github.com/adapteva/epiphany-sdk/issues).

Please refer to [[Submitting Bug Reports]] and [[Submitting Patches]] for advice and best practices on submitting bug reports.

Updating this Wiki
------------------

Feel free to update this wiki with information regarding building and using the SDK as you find information that may be of use to other SDK users.